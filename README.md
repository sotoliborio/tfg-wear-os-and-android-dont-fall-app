![Don't Fall: detección experimental de caídas para Android y Wear OS. TFG de Daniel Soto Liborio, 2019.](docs/portada.svg)

# Don't Fall

**¿Puede un reloj distinguir una posible caída de un movimiento cotidiano?** Esa es la pregunta con la que arranca este Trabajo de Fin de Grado de **Daniel Soto Liborio**. Don't Fall explora qué señales puede aportar un reloj Wear OS y cómo comunicar lo que ocurre a una aplicación Android.

La idea se tradujo en dos aplicaciones Java. En la muñeca, el reloj lee sensores y muestra el estado de la detección. En el móvil, la aplicación permite configurar un contacto y sirve de contraparte para probar el intercambio de mensajes. El [código original del TFG](https://github.com/sotoliborio/tfg-wear-os-and-android-dont-fall-app/commit/117dc95060d26fb16965311f46b9cdb89de8b21a) se publicó en 2019.

## Del movimiento al aviso

1. **Medir.** El reloj recoge lecturas del acelerómetro y del campo magnético.
2. **Interpretar.** El prototipo usa umbrales de movimiento y una estimación de la orientación para distinguir el movimiento habitual de un patrón compatible con una caída. El estado se muestra en el reloj.
3. **Comunicar.** Ambos dispositivos incluyen un canal de mensajes con **Wear OS Data Layer**. La parte de detección y el intercambio de mensajes se pueden estudiar por separado: no se da por validado de extremo a extremo el envío de un aviso tras una caída.

```mermaid
flowchart LR
    S["Acelerómetro y campo magnético"] --> W["Reloj Wear OS"]
    W --> E["Estado en pantalla"]
    W <-->|"Data Layer: mensajes de prueba"| M["Aplicación Android"]
    M --> C["Configuración del contacto"]
```

> [!IMPORTANT]
> Don't Fall es un prototipo académico, no un sistema de teleasistencia. La versión de recuperación no solicita permiso de llamada ni realiza llamadas. El botón **Simular aviso** muestra un mensaje en el móvil, sin contactar con nadie.

## Dentro del repositorio

| Módulo | Qué encontrarás |
| :--- | :--- |
| [**Android**](mobile/) | Pantalla de seguimiento, selección del contacto y recepción de mensajes de Wear OS. |
| [**Wear OS**](wear/) | Lectura de sensores, estimación de la orientación y estados de detección. |
| [**Compilación**](.github/workflows/android.yml) | Preparación de los dos APK de depuración y ejecución de las pruebas unitarias en GitHub Actions. |

## Compilación y demo

La rama de recuperación conserva el proyecto Java y migra la configuración a **AndroidX**, con **Gradle 8.13**, **JDK 17** y **Android SDK 35**. Ambos módulos se instalan por separado.

```bash
./gradlew :mobile:assembleDebug :wear:assembleDebug :mobile:testDebugUnitTest
```

Para una demo, usa emuladores Android y Wear OS emparejados, con ambos APK firmados con la misma clave. Empieza por el aviso simulado del móvil y la pantalla de sensores del reloj. Comprueba después el canal de mensajes. No hacen falta contactos reales ni simular físicamente una caída.

**Estado:** GitHub Actions ha compilado los APK de depuración de Android y Wear OS y ha ejecutado las pruebas unitarias. La instalación y la comunicación entre dispositivos aún no se han probado. No se presentan cifras de precisión ni se distribuyen APK de producción.

## Créditos

**Autor del TFG:** Daniel Soto Liborio ([sotoliborio](https://github.com/sotoliborio)). Se conserva el historial original y el identificador de paquete heredado en ambos módulos. Las referencias académicas y las licencias de recursos heredados deben revisarse antes de distribuir la aplicación.
