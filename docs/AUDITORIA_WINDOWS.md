# Auditoría MiCRM Android
**Fecha:** 2026-12-25  
**Fuente revisada:** `main` en `fc6e58483521a784294dc2a0f10ef912dc3d91f7` (rama de trabajo `codex/fase-1-auditoria`).  
**Alcance:** árbol remoto, configuración, código de interfaz/servicios, documentación y ejecución CI. No se modificó `main`. La carpeta local disponible no es un clon Git y no se usó como fuente de verdad.

## Resultado ejecutivo
Es una app móvil basada en React/TypeScript, Vite y Capacitor. La interfaz y la lógica CRM están implementadas; los datos Android se guardan en `localStorage`. CI compiló y publicó un APK de depuración, y sus pruebas automatizadas pasaron. No hay evidencia de instalación en un Android físico, publicación firmada ni restauración probada en dispositivo.

## Arquitectura y datos
- React 19, TypeScript, Vite y Capacitor Android 9; el flujo de Actions usa Node y Android SDK para generar el proyecto nativo y compilarlo. El repositorio no incluye una carpeta nativa `android/` con personalizaciones.
- La app móvil usa `src/renderer/localApi.ts`: clientes, interacciones, proyectos, notas, documentos y conversación se guardan en `localStorage`. No hay SQLite en la ruta móvil, versión de esquema ni migraciones equivalentes a Windows.
- Los espacios personales/empresa aíslan los registros mediante claves por proyecto dentro del mismo almacenamiento local. No existe inicio de sesión ni control de roles; la selección de proyecto no autentica al usuario.
- No hay sincronización Android–Windows ni formato común de copia/restauración implementado.

## Funciones y límites comprobados
- **CRM:** altas, consulta, edición, búsqueda, estados, seguimientos, interacciones y eliminación lógica. No se encontró una función equivalente de papelera/restauración disponible en la interfaz móvil.
- **Proyectos y notas:** persistencia local con contexto del proyecto enviado al asistente cuando se usa IA.
- **Asistente:** Gemini y NVIDIA compatibles con la interfaz configurada; puede consultar clientes/seguimientos y preparar altas/cambios que requieren confirmación. No tiene herramienta de borrar. El proveedor externo recibe la información enviada por la consulta.
- **Documentos:** TXT, Markdown, CSV y JSON hasta 200 KB. La pregunta/análisis envía el texto al proveedor configurado después de confirmación. PDF, DOCX, XLSX, PPTX y OCR no se procesan.
- **Adjuntos/fotos en el chat:** el selector admite archivos de texto compatibles e imágenes. La captura depende del selector/cámara ofrecido por Android WebView y no fue probada en dispositivo.
- **Voz:** captura corta con MediaRecorder, transcripción mediante Gemini y respuesta hablada con la voz del dispositivo. NVIDIA no transcribe en este flujo. No equivale a control general del sistema operativo; no se verificó el recorrido de permisos en teléfono físico.
- **Informes:** CSV para empresa y análisis/descarga individual de cliente. No se encontró PDF/XLSX.
- **Telegram, ventas, inventario, finanzas/contabilidad transaccional y copia/restauración:** no disponibles en la implementación móvil actual.

## Seguridad y privacidad
- **Riesgo alto:** claves de Gemini/NVIDIA se escriben en `localStorage` en texto legible (`canEncrypt: false`). El propio estado del proyecto advierte que no se deben guardar claves reales aquí hasta implementar almacenamiento seguro Android. Resolver con Keystore antes de recomendar credenciales reales.
- Datos CRM, adjuntos persistidos como texto y conversaciones permanecen en el almacenamiento de la app; no hay exportación/restauración Android documentada en el código revisado.
- Las consultas de IA y transcripciones requieren internet y comparten contenido con el proveedor seleccionado, con confirmación en los flujos inspeccionados. No hay sincronización automática entre dispositivos.
- El prompt de cada documento se trata como dato no confiable. La validación de extensiones y tamaño está presente para los formatos admitidos; faltan extractores para los demás tipos.
- No se halló política de privacidad ni certificación legal dentro del alcance revisado.

## Pruebas y distribución
- Actions run [51855095476](https://github.com/mario-c24/MiCRM-Android/actions/runs/51855095476), commit `fc6e58483521a784294dc2a0f10ef912dc3d91f7`: pruebas automatizadas, build web/sync Capacitor, APK de depuración y publicación del artefacto terminaron en éxito.
- No acredita instalación, cámara, micrófono, persistencia tras actualización ni compatibilidad de todos los modelos de teléfono.
- Intento local de pruebas/build no ejecutable: la copia del workspace no tiene Vite/Vitest instalado y falla con “no se reconoce como un comando”. No se cuentan esas ejecuciones como aprobadas.
- El APK es de depuración. Firma de lanzamiento, Play Store y actualizaciones al usuario no están configuradas en esta fase.
