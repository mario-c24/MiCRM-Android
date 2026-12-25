# Auditoría MiCRM Windows
**Fecha:** 2026-12-25  
**Commit remoto revisado:** `24f96af30b166d33090734475aa0b99ce6be3ec0` (`main`).  
**Rama de documentación:** `codex/fase-1-auditoria`. La auditoría se basa en el árbol de GitHub; la copia local no es un clon y no tiene estado Git verificable.

## Estado real
Electron, React, TypeScript, Vite y SQLite. La interfaz usa preload/IPC con lista de canales y validación Zod; el proceso principal implementa persistencia y llamadas a proveedores. SQLite tiene migraciones versionadas hasta la 5, datos por proyecto y respaldos con SHA-256, verificación y respaldo previo a restauración.

## Funcionalidad comprobada en código
- CRM, búsquedas, estados, seguimiento, interacciones y borrado lógico.
- Proyectos personales/empresa, notas y recordatorios con persistencia SQLite.
- Gemini y NVIDIA compatibles con el contrato actual; asistente consulta clientes/seguimientos y prepara altas/cambios sujetos a confirmación. Sin borrado por IA.
- Documentos TXT, MD, CSV y JSON hasta 200 KB; análisis con consentimiento. Sin PDF, DOCX, XLSX, PPTX ni OCR.
- Adjuntos de texto e imágenes en chat; cámara física no probada.
- Voz corta transcrita por Gemini; el flujo no usa NVIDIA para ASR y no controla el sistema operativo.
- Reportes CSV de empresa/análisis individual.
- Telegram permite guardar configuración y enviar mediante Bot API; conexión real no validada.
- Ventas, inventario, finanzas transaccionales y roles/autenticación no están implementados.

## Seguridad / privacidad
El código cifra claves IA y token Telegram mediante Electron `safeStorage`; DPAPI real requiere prueba en Windows. La información de documentos, audio y clientes puede salir al proveedor elegido tras consentir. No se encontró política de privacidad ni revisión legal certificada. Antes de una migración nueva, crear y verificar respaldo; esta auditoría no ejecutó migraciones ni tocó datos.

## Pruebas y distribución
El workflow [51854915449](https://github.com/mario-c24/MiCRM-Windows/actions/runs/51854915449) en el commit revisado reporta éxito en pruebas automatizadas, instalador y publicación del artefacto. No acredita instalación/actualización en PC real ni DPAPI en Windows. La prueba/build local no se pudo correr: faltan ejecutables Vite/Vitest en la copia del workspace. No se encontró autoactualizador configurado.