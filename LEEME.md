# NEON PULSE — proyecto Android (APK)

Proyecto mínimo de Android Studio que empaqueta el juego (`app/src/main/assets/index.html`)
en un WebView a pantalla completa inmersiva, bloqueado en vertical.

- Sin barra de estado ni de navegación; dibuja también bajo el recorte de la cámara.
- El HUD respeta la zona segura del recorte (variables CSS `--safe-top` / `--safe-bottom`).
- Pantalla siempre encendida mientras se juega.
- Botón Atrás: pausa la partida; fuera de partida, manda la app a segundo plano.
- Sin dependencias externas (solo el WebView del sistema). Android 8.0 o superior.

## Generar el APK

### Con Android Studio
1. `File > Open` y elige la carpeta `NeonPulse-Android`.
2. Espera a que termine la sincronización de Gradle (la primera vez descarga el plugin de Android).
3. `Build > Build App Bundle(s) / APK(s) > Build APK(s)`.
4. El APK queda en `app/build/outputs/apk/debug/app-debug.apk`. Cópialo al móvil e instálalo.

### Por línea de comandos
Con el SDK de Android instalado y `ANDROID_HOME` definido (o un `local.properties` con `sdk.dir=...`):

    gradlew assembleDebug        (Windows)
    ./gradlew assembleDebug      (macOS / Linux)

## Actualizar el juego
Sustituye `app/src/main/assets/index.html` por la nueva versión de `neon_pulse.html`
(renombrada a `index.html`) y vuelve a generar el APK.

## Notas
- El APK `debug` va firmado con la clave de depuración: sirve para instalarlo directamente,
  no para publicarlo en Google Play. Para publicar: `Build > Generate Signed App Bundle / APK`.
- El permiso `INTERNET` solo sirve para descargar la tipografía Orbitron cuando hay conexión.
  Sin conexión el juego funciona igual con la fuente del sistema. Se puede quitar del manifiesto.
- Si Android Studio propone actualizar el plugin de Gradle (AGP) o el SDK, puedes aceptarlo.
- Este proyecto no se ha compilado en el entorno donde se generó (no había SDK de Android):
  si la compilación diera algún error, suele ser de versiones de AGP/SDK y Android Studio lo corrige
  con su asistente de actualización.
