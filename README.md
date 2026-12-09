# Reproductor de música local

App nativa de Android (Kotlin + Jetpack Compose + Media3) que reproduce la música y los videos guardados en el teléfono, sin internet y sin anuncios. El diseño sigue las capturas de referencia: inicio con pestañas, hoja de ordenar, reproductor completo y ajustes.

## Qué incluye

- **Inicio**: pestañas Videos · Canciones · Playlists · Carpetas · Artistas · Álbumes, con buscador, ordenar y mini reproductor con anillo de progreso.
- **Ordenar**: más recientes, más reproducido, A a Z, artista, duración más larga (tocar de nuevo la opción activa invierte el orden).
- **Reproductor completo**: carátula, favorita, progreso con seek, anterior/play/siguiente, letras (texto plano o sincronizadas en formato `.lrc`), cola, ecualizador de 5 bandas con presets.
- **Menú de canción** (pulsación larga): reproducir siguiente, agregar a la cola, playlists, favoritas, editar letra, ocultar, mover a eliminados.
- **Ajustes**: tiempo de reproducción, respaldo local en `.json`, tema (Clásico / AMOLED / Claro + color de acento), temporizador para dormir, archivos ocultos, eliminado recientemente (restaurar o borrar definitivamente), ajustes de reproducción (reanudar, velocidad, pantalla encendida), ahorro de batería, notificaciones, idioma (Español / English), opinión y versión.
- **Segundo plano**: servicio con notificación multimedia y controles en pantalla de bloqueo (Media3 `MediaSessionService`).

## Cómo obtener el APK

[GitHub Actions](https://github.com/JohanCarrion1/Reproductor-de-musica-local/actions) compila el APK de prueba en cada cambio de `main`. Descarga el ZIP **Reproductor-debug-apk** y abre el APK en Android. La edición de prueba tiene su propio identificador y se instala junto a la versión de uso diario.

## Firmar una versión

Crea una clave nueva una sola vez, guárdala fuera del repositorio y conserva una copia protegida:

```sh
keytool -genkeypair -storetype PKCS12 -keystore reproductor-release.p12 \
  -alias reproductor -keyalg RSA -keysize 3072 -validity 10000
```

Para firmar en GitHub Actions, configura estos secretos en **Settings → Secrets and variables → Actions**:

- `ANDROID_KEYSTORE_BASE64` con el contenido de `reproductor-release.p12` en Base64.
- `ANDROID_KEYSTORE_PASSWORD` con la contraseña del almacén.

Crea una etiqueta que coincida con `appVersionName` en `gradle.properties`. Para esta versión, usa `v1.1.8`. También puedes ejecutar manualmente **Publicar APK firmado** desde `main` para obtener el APK como artefacto antes de crear la etiqueta.

Para una compilación firmada local, exporta `KEYSTORE_PATH` y `KEYSTORE_PASSWORD` antes de ejecutar `./gradlew assembleRelease`. Usa la misma clave nueva para las próximas versiones. Si tienes una compilación firmada con la clave anterior, exporta primero el respaldo JSON desde Ajustes y luego desinstálala para instalar el APK con la nueva firma.

## Estructura

```
app/src/main/java/com/johancarrion/reproductor/
├── MainActivity.kt          navegación, permisos, respaldo y borrado
├── ReproductorApp.kt        arranque de la app
├── Graph.kt                 acceso compartido a ajustes, biblioteca y reproductor
├── data/                    MediaStore, Room (favoritas, ocultos, playlists), ajustes
├── playback/                servicio Media3, controlador, ecualizador
└── ui/                      pantallas y componentes en Compose
```

## Notas

- Permisos: audio y video (`READ_MEDIA_*` en Android 13+, `READ_EXTERNAL_STORAGE` antes) y notificaciones.
- Requiere Android 8.0 (API 26) o superior.
- "Eliminado recientemente" mueve las canciones a una papelera propia de la app; el archivo solo se borra del teléfono cuando eliges eliminar definitivamente (Android pide confirmación).
