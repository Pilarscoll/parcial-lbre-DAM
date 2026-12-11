# Mis Reservas: proyecto base del examen libre

Proyecto de Android Studio con todas las dependencias ya configuradas. Solo hay que programar los requerimientos del examen.

## Cómo abrirlo

1. En Android Studio: **File > Open** y elegir la carpeta `MisReservas`.
2. Esperar a que termine la sincronización de Gradle (la primera vez necesita internet para descargar las dependencias).
3. Ejecutar en un emulador con **API 33 o superior**. Tiene que aparecer el texto «Mis Reservas: el proyecto compila».

> Recomendación para el día del examen: abrir y ejecutar el proyecto una vez antes, con internet, para que las dependencias queden descargadas.

## Qué incluye

| Tema | Dependencia | Versión |
| --- | --- | --- |
| Jetpack Compose + Material 3 | `androidx.compose:compose-bom` | 2024.12.01 |
| Navigation | `androidx.navigation:navigation-compose` | 2.8.5 |
| MVVM | `lifecycle-viewmodel-compose`, `lifecycle-runtime-compose` | 2.8.7 |
| Room | `room-runtime`, `room-ktx`, `room-compiler` (con KSP) | 2.6.1 |
| Persistencia | `androidx.datastore:datastore-preferences` | 1.1.1 |
| Corrutinas | `kotlinx-coroutines-android` | 1.9.0 |
| Íconos | `material-icons-extended` | (BOM) |

Kotlin 2.1.0, Android Gradle Plugin 8.7.3, Gradle 8.11.1, compileSdk y targetSdk 35, minSdk 26. Las versiones están en `gradle/libs.versions.toml`; si Android Studio sugiere actualizarlas, no hace falta hacerlo para el examen.

## Qué ya está hecho

- `data/Plato.kt`: la clase `Plato` y la lista fija `platos`.
- `ui/theme/Theme.kt`: el tema `MisReservasTheme`.
- `MainActivity.kt`: una pantalla de prueba para comprobar que el proyecto compila.
- Los paquetes `data`, `ui` y `viewmodel` ya creados.

## Qué tienen que programar

Todo lo pedido en los requerimientos 1 a 5 del examen: navegación, ViewModel y repositorio, entidad/DAO/base de Room, el permiso de notificaciones (incluida su declaración en el `AndroidManifest.xml`) y DataStore.
"# parcial-lbre-DAM" 
"# parcial-lbre-DAM" 
