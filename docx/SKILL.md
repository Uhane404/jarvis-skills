---
name: docx
description: Crear, leer, editar y manipular documentos de Word (.docx) y plantillas (.dotx): crear, extraer o reorganizar contenido, insertar imágenes, buscar y reemplazar, cambios rastreados y comentarios, conversión a Word.
whenToUse: Activar cuando el usuario quiera crear, leer, editar o manipular documentos .docx/.dotx, extraer o reorganizar su contenido, insertar o reemplazar imágenes, cambios rastreados o comentarios, o convertir contenido en un documento Word pulido.
---

# Objetivo

Crear, leer, editar y manipular documentos de Word (.docx/.dotx) manteniendo formato, seguimiento de cambios y comentarios.

# Reglas

- **Si el usuario no nombró Word/.docx ni pidió tracked changes ni dio un .docx para cambiar**, y la sesión ofrece el sistema docs propio, crear el documento ahí en lugar de Word.
- **Crear con docx-js** (npm, preinstalado); editar un documento existente con `unzip` → editar `word/document.xml` → `zip`; leer con `pandoc -t markdown file.docx`.
- **Verificar la salida:** renderizar el .docx y mirarlo (`soffice.py --headless --convert-to pdf` + `pdftoppm -jpeg`).
- **Editar documentos existentes:** convertir `.doc` primero; strip symlinks; `merge_runs.py`; no reformatear ni pretty-print el XML; validar con `validate.py`.
- **Tracked changes:** validar con `--author`; envolver runs en `<w:ins>`/`<w:del>`; dentro de `<w:del>` usar `<w:delText>`.
- **Comentarios:** usar el helper `comment.py` (escribe los archivos cruzados y luego los marcadores en document.xml).
- **Dependencias:** `docx` (npm), `pandoc`, LibreOffice (`soffice`), `pdftoppm`.

# Paso a paso

1. **Crear un documento nuevo** con un script docx-js; aplicar los gotchas.
2. **Editar** un existente: unzip → merge_runs → editar document.xml → zip → validate.
3. **Verificar** renderizando a PDF e inspeccionando imágenes.
4. **Aceptar cambios** con `python scripts/accept_changes.py in.docx out.docx`.
5. **Comentarios** con `python scripts/comment.py unpacked/ "texto"`.

# Plantillas/Código

```bash
unzip -q doc.docx -d unpacked/
find unpacked -type l -delete
python scripts/merge_runs.py unpacked/
(cd unpacked && rm -f ../out.docx && zip -Xr ../out.docx .)
python scripts/office/validate.py out.docx --original doc.docx
python scripts/office/soffice.py --headless --convert-to pdf output.docx
pdftoppm -jpeg -r 100 output.pdf page
python scripts/comment.py unpacked/ "Comentario" --parent 0
python scripts/accept_changes.py in.docx out.docx
```
