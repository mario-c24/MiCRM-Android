# Crear y descargar MiCRM para Android

Esta guía compila el proyecto Android en GitHub Actions y deja un APK descargable. El APK que genera el flujo es de depuración (`app-debug.apk`); sirve para instalar y probar en un teléfono, pero no es un paquete firmado para publicar en Google Play.

## 1. Subir el proyecto a GitHub

1. Crea un repositorio en GitHub. Puedes marcarlo privado.
2. Sube el contenido completo de la carpeta del proyecto `micrm`, incluida la carpeta `.github/workflows`.
3. No subas claves de Gemini o NVIDIA, bases de datos personales, copias de seguridad ni archivos `.env`.
4. En GitHub abre **Actions** y habilita las acciones del repositorio si GitHub lo solicita.

El flujo está en `.github/workflows/build-android.yml`. Se puede iniciar desde **Actions → Build MiCRM Android APK → Run workflow**, o al publicar una etiqueta cuyo nombre empiece con `v`.

## 2. Descargar el APK

1. Abre la ejecución más reciente del flujo **Build MiCRM Android APK**.
2. Espera a que el trabajo Android termine en verde.
3. En **Artifacts**, descarga `MiCRM-Android-APK`.
4. Extrae el ZIP y localiza `app-debug.apk`.

Si el flujo falla, abre el paso rojo para ver el error. Un APK solo se publica cuando pasan `npm ci`, `npm test`, la sincronización de Capacitor y la compilación Gradle.

## 3. Instalar en el teléfono

1. Pasa `app-debug.apk` al teléfono Android.
2. Abre el archivo. Android puede pedir permiso para instalar aplicaciones desde esa aplicación (por ejemplo, Archivos); permite ese origen solo si reconoces el archivo que acabas de compilar.
3. Confirma la instalación y abre MiCRM.

## Datos y límites

- La versión Android guarda sus datos en el propio teléfono; no se sincroniza con MiCRM de PC.
- El flujo genera un APK de depuración. Para distribución pública hace falta preparar firma de lanzamiento y revisar la política de publicación.
- La compatibilidad real de micrófono, archivos, rendimiento y persistencia debe comprobarse en el teléfono objetivo.
- No guardes claves privadas ni datos reales dentro del repositorio GitHub.
