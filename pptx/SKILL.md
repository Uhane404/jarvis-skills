---
name: pptx
description: Crear, leer, editar y analizar presentaciones PowerPoint (.pptx/.potx): crear slide decks, extraer texto, editar presentaciones existentes, plantillas, layouts, notas del orador y comentarios.
whenToUse: Activar cuando el usuario pida un archivo PowerPoint/.pptx o referencie un .pptx/.potx, independientemente del uso posterior del contenido. Si pide un deck sin nombrar formato y la sesión ofrece una skill de slides, preferir esa.
---

# Objetivo

Crear, editar y analizar archivos .pptx/.potx con pptxgenjs y los scripts de la skill.

# Reglas

- **Crear** un deck: script `pptxgenjs` (preinstalado); **Editar**: unzip → editar `ppt/slides/slideN.xml` → zip; **Leer**: `python scripts/slide_text.py deck.pptx` y `python scripts/thumbnail.py deck.pptx`.
- **Gotchas pptxgenjs:** fijar `pres.layout` antes de añadir slides; colores hex sin `#` ni 8 dígitos; los objetos de opciones se mutan; shadow offset ≥ 0; `charSpacing` (no letterSpacing); listas con `bullet: true`; un `new pptxgen()` por archivo; `isTextBox: true` en addText; `margin: 0` si alinea; notas con `slide.addNotes()`; gráficos nativos con `addChart()`; validar tras `writeFile()`.
- **Nunca reordenar hijos de `<p:presentation>`.**
- **Validar:** `python scripts/office/validate.py deck.pptx [--original src.pptx]`.
- **Renderizar:** `python scripts/office/soffice.py --headless --convert-to pdf deck.pptx`.

# Paso a paso

1. Determinar tarea: crear, editar/plantilla o leer.
2. Crear un deck estructurado con pptxgenjs; aplicar gotchas.
3. Editar un existente: unzip → editar slide XML → zip.
4. Leer con `slide_text.py` / `thumbnail.py`.
5. Validar y renderizar para verificar.

# Plantillas/Código

Scripts: `slide_text.py`, `thumbnail.py`, `add_slide.py`, `clean.py`, `apply_theme.js`, `office/validate.py`, `office/soffice.py`.
