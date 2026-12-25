# MiCRM para Android

Repositorio preparado para generar el APK de MiCRM mediante GitHub Actions.

1. Sube todo el contenido de este repositorio a GitHub.
2. Abre **Actions → Build MiCRM Android APK → Run workflow**.
3. Descarga el artefacto `MiCRM-Android-APK` al terminar el flujo.
4. Extrae `app-debug.apk` e instálalo en tu teléfono Android.

Guía completa: [docs/GUIA_APK_ANDROID.md](docs/GUIA_APK_ANDROID.md).

El APK es de depuración y todavía se debe instalar y probar en el teléfono objetivo. Los datos se guardan localmente y no se sincronizan con la PC. No introduzcas una clave real de IA en Android: la clave aún se guarda sin cifrado nativo.
