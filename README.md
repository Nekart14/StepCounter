# Step Counter (Android + Kotlin)

Aplicación móvil nativa para Android desarrollada en Kotlin que contabiliza los pasos diarios del usuario utilizando el sensor de hardware integrado en el dispositivo (`Sensor.TYPE_STEP_COUNTER`).

## Características
- Lectura en tiempo real del sensor de pasos por hardware.
- Persistencia local mediante `SharedPreferences` (`StepStore`) para calcular únicamente los pasos del día actual a partir del conteo acumulado desde el encendido del teléfono.
- Gestión de permisos en tiempo de ejecución (`ACTIVITY_RECOGNITION`) para Android 10 (API 29) o superior.
- Opción para reiniciar manualmente el contador diario.

## Requisitos
- Android Studio (Koala o superior recomendado)
- JDK 17
- Dispositivo físico Android con API 24 (Android 7.0) o superior y sensor de pasos integrado.

## Cómo ejecutar el proyecto
1. Clona este repositorio o descárgalo en tu computadora:
   ```bash
   git clone [https://github.com/tu-usuario/StepCounter.git](https://github.com/tu-usuario/StepCounter.git)