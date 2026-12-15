---
name: google-workspace
description: Leer antes de la primera llamada a conectores de Google Drive, Docs, Sheets o Slides cuando la tarea cree o cambie un archivo Google. Guía de Docs, Sheets y Slides, edición en el mismo archivo y scripts de ayuda.
whenToUse: Activar cuando el usuario quiera crear o cambiar un archivo Google Docs, Sheet o Slides en su Google Drive; incluye enlaces docs.google.com con petición de cambio o edición y cambios de seguimiento a un archivo Google.
---

# Objetivo

Guiar el trabajo con Google Docs, Sheets y Slides: qué conector hace qué, las reglas que mantienen las ediciones en el archivo del usuario, y cómo se comporta realmente cada API.

# Reglas

- **Leer la referencia antes de tocar el archivo:** `references/docs.md` para Google Doc, `references/sheets.md` para Google Sheet, `references/slides.md` para Google Slides. Leer la de cada app que toque la tarea antes de la primera edición.
- **Un cambio va en el mismo archivo.** "Cambiar", "actualizar", "arreglar", "añadir" significan el mismo archivo y enlace. No recrear el archivo para saltar una edición.
- **Un conector editor faltante es una elección del usuario, no un workaround tuyo.** Si falta el editor, responder con una pregunta corta nombrando el conector.
- **Nunca borrar a la papelera un archivo que el usuario no pidió borrar.**
- **Leer antes de editar y guardar la escritura.** En Docs/Slides usar `writeControl.requiredRevisionId` del `revisionId` de una lectura posterior a la última escritura.
- **Poner todo un paso en un batch.** Los requests corren en orden y atómicamente.
- **Verificar el resultado.** Leer el archivo de nuevo tras cada edición.
- **Renombrar con Drive `update_file`**, conserva el mismo enlace.
- **Enlazar cada archivo que nombres.** Hacer del título un enlace dentro de la frase que dice qué hiciste.

# Paso a paso

1. **Comprobar conectores:** Drive (crear, subir, renombrar, leer, exportar, buscar), Docs (leer y editar en el sitio), Sheets (valores y fórmulas, formato, pestañas, gráficos), Slides (leer, añadir/editar diapositivas).
2. Si faltan herramientas editoras, decirlo; con el editor apagado se puede crear un archivo nuevo con Drive, pero un cambio a un archivo existente se detiene y se pregunta.
3. **Drive:** buscar con Drive search si el usuario nombra un archivo sin enlace; crear con `create_file` y `contentMimeType` (document, spreadsheet, presentation); leer como texto con `read_file_content`; exportar con `download_file_content`.
4. **Docs/Sheets/Slides:** leer la referencia de la app, luego editar en el mismo archivo con el conector editor.
5. **Verificar** releyendo el archivo después de cada edición.

# Plantillas/Código

Scripts de ayuda en `scripts/`:
- `docs_index.py` — `outline`, `find`, `new-table`, `fill-table`
- `sheets_helper.py` — `range`, `format`, `cells`
- `slides_helper.py` — `outline`, `build`
- `render_export.py` — decodificar un PDF exportado en imágenes de página
