# MiCRM para Android

Repositorio preparado para generar un APK de depuración mediante GitHub Actions.

1. Abre **Actions → Build MiCRM Android APK → Run workflow**.
2. Espera a que termine y descarga el artefacto `MiCRM-Android-APK`.
3. Extrae `app-debug.apk` e instálalo en tu teléfono Android.

Guía: [docs/GUIA_APK_ANDROID.md](docs/GUIA_APK_ANDROID.md).

El APK es para pruebas, no para publicar en Google Play. Los datos son locales al teléfono y no se sincronizan con la PC. La clave de IA aún se guarda en `localStorage` sin cifrado nativo; no introduzcas claves reales en Android todavía.
