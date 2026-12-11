# Preguntas de Reflexión

### 1. Sensor dedicado vs. acelerómetro
**¿Qué ventajas tiene `TYPE_STEP_COUNTER` frente a detectar pasos uno mismo con el acelerómetro?**
- **Ahorro de batería:** `TYPE_STEP_COUNTER` opera en un coprocesador de bajo consumo (sensor hub) que sigue contando pasos incluso cuando el procesador principal (CPU) está en reposo profundo, mientras que leer el acelerómetro continuamente requiere mantener la CPU activa o despertarla con frecuencia.
- **Precisión y filtrado:** El algoritmo del fabricante ya viene calibrado para distinguir pasos reales de otros movimientos cotidianos (como agitar el teléfono en la mano o ir en transporte), evitando falsos positivos y ahorrando tiempo de desarrollo.
- **Agrupamiento (batching):** El sensor acumula eventos en memoria y los entrega por lotes, reduciendo las interrupciones al sistema.

**¿Qué harías si un celular no tiene ese sensor?**
Implementaría un mecanismo de respaldo (*fallback*): verificaría si `getDefaultSensor(Sensor.TYPE_STEP_COUNTER)` devuelve `null` y, en ese caso, usaría `Sensor.TYPE_ACCELEROMETER` combinado con un filtro paso bajo (para aislar la gravedad) y detección de picos en la magnitud del vector de aceleración ($\sqrt{x^2 + y^2 + z^2}$). Si tampoco hubiera acelerómetro, mostraría un mensaje claro indicando que el hardware no es compatible.

---

### 2. Permiso en tiempo de ejecución
**¿Por qué Android trata `ACTIVITY_RECOGNITION` como un permiso sensible?**
Porque los patrones de movimiento permiten inferir hábitos personales, rutinas diarias, estado de salud, nivel de sedentarismo e incluso comportamientos del usuario sin que este lo note, por lo que entra en la categoría de privacidad física y de salud.

**¿Cómo diseñarías la pantalla para que la persona entienda por qué se pide y qué pasa si lo rechaza?**
- **Pantalla previa explicativa (Rationale):** Antes de lanzar el diálogo del sistema, mostraría una tarjeta amigable con un ícono claro explicando: *"Necesitamos acceso a tu actividad física únicamente para leer el contador de pasos de tu teléfono y mostrar tu progreso diario. Tus datos nunca salen de este dispositivo"*, junto con un botón de "Continuar".
- **Manejo del rechazo:** Si el usuario rechaza el permiso, no bloquearía la app; en su lugar, mostraría un estado visual claro explicando que el conteo está pausado por falta de permiso e incluiría un botón directo ("Activar permiso") que vuelva a solicitarlo o redirija a los ajustes de la aplicación (`Settings.ACTION_APPLICATION_DETAILS_SETTINGS`) si lo denegó permanentemente.

---

### 3. Un contador acumulado
**¿Cómo resuelve esto `StepStore` y qué casos no cubre bien?**
`StepStore` guarda en `SharedPreferences` la fecha actual (`yyyy-MM-dd`) y un punto de partida (`baseline`) con el valor acumulado del sensor al iniciar el día. Para obtener los pasos de hoy, resta `totalSinceBoot - baseline`.

**Casos que no cubre bien:**
- **Reinicios a mitad del día:** Si el usuario llevaba 3,000 pasos hoy y reinicia el teléfono, `totalSinceBoot` vuelve a `0`. En el código actual, `totalSinceBoot < baseline` reinicia el `baseline` a `0`, perdiendo los 3,000 pasos que ya había dado ese mismo día antes de apagar el celular.
- **App cerrada durante horas o cambio de día sin abrirla:** Si el usuario no abre la app en todo el día o la abre a las 8:00 p.m., todos los pasos acumulados desde el encendido o desde el último `baseline` se asignan al momento en que se abre la app, perdiendo la distribución real por día.
- **Cambio de huso horario o ajuste manual de hora:** Si el usuario viaja o cambia la fecha del reloj del sistema, `SimpleDateFormat` con la zona local podría detectar un cambio de día falso o sobrescribir el registro del día actual.

**¿Qué usarías para guardar un historial confiable?**
Utilizaría una base de datos local con **Room (SQLite)** para almacenar registros históricos por fecha (`fecha`, `pasos_acumulados_dia`, `ultimo_valor_sensor`), complementado con **WorkManager** ejecutando una tarea periódica en segundo plano (por ejemplo, cada hora y cerca de la medianoche) para capturar deltas de pasos continuamente, sumar los pasos previos si ocurre un reinicio (`ACTION_BOOT_COMPLETED`) y consolidar el cierre de cada día.

---

### 4. Privacidad y batería
**¿Qué ventajas tiene guardarlos solo en el dispositivo?**
- **Privacidad total:** El usuario conserva el control absoluto de sus datos biométricos y de actividad sin riesgo de filtraciones en servidores externos ni rastreo comercial.
- **Menor consumo de batería y datos:** Se eliminan las conexiones de red constantes (Wi-Fi/datos móviles) y la serialización de peticiones HTTP.
- **Disponibilidad offline:** La aplicación funciona de manera instantánea sin depender de conexión a internet ni de la disponibilidad de un backend.

**¿Qué decisiones tomarías si quisieras sincronizarlos con un servidor?**
- **Seguridad y privacidad:** Usaría transmisión cifrada mediante **HTTPS/TLS**, autenticación segura (OAuth 2.0 / JWT), consentimiento explícito del usuario (*opt-in*) y minimización de datos (enviar solo el conteo diario agregado, sin ubicación ni metadatos innecesarios).
- **Eficiencia de batería:** Implementaría sincronización diferida y por lotes mediante **WorkManager** con restricciones (`Constraints`), ejecutándola únicamente cuando haya conexión Wi-Fi y el dispositivo no tenga batería baja, evitando sincronizar en cada paso detectado.

---

### 5. Mejoras y a quién ayuda
**¿Qué función agregarías?**
Agregaría una **meta diaria configurable con barra de progreso circular**, **estimación de distancia recorrida (en km) y calorías aproximadas**, un **historial semanal en gráfica de barras** y **recordatorios suaves de movimiento** tras periodos largos de inactividad.

**¿A qué personas podría ayudar más una app así y cómo cambiaría el diseño para ellas?**
Podría ayudar especialmente a **adultos mayores** o **personas en rehabilitación física** que necesitan mantener una rutina de caminata diaria supervisada sin complicaciones tecnológicas.
Para este público, el diseño cambiaría hacia una **interfaz de alta accesibilidad**: tipografías mucho más grandes y de alto contraste, botones amplios con etiquetas descriptivas claras (evitando íconos ambiguos), retroalimentación auditiva o por vibración al alcanzar la meta diaria, y una pantalla principal minimalista libre de menús complejos o gráficas saturadas.