---
name: pdf
description: Procesar archivos PDF: leer o extraer texto/tablas, combinar o dividir PDFs, rotar páginas, añadir marcas de agua, crear nuevos PDFs, rellenar formularios, cifrar/descifrar, extraer imágenes y OCR en escaneados.
whenToUse: Activar cuando el usuario mencione un archivo .pdf o pida producir, leer, editar, combinar, dividir, rotar, firmar o rellenar un PDF.
---

# Objetivo

Procesar archivos PDF de extremo a extremo con librerías Python y herramientas CLI (pypdf, pdfplumber, pandas).

# Reglas

- **Para funciones avanzadas, librerías JavaScript y ejemplos detallados**, leer `REFERENCE.md`.
- **Para rellenar un formulario PDF**, leer `FORMS.md` y seguir sus instrucciones.
- **Verificar** la salida (contar páginas, revisar texto extraído, etc.).
- **Usar pypdf para operaciones básicas** (leer, fusionar, dividir, rotar, metadatos); pdfplumber para texto con layout y tablas.

# Paso a paso

1. **Leer el PDF:** `PdfReader("document.pdf")` para páginas y `extract_text()`; pdfplumber para tabla y layout.
2. **Operar:** fusionar, dividir, rotar, extraer metadatos, marcas de agua, formularios, cifrado, OCR.
3. **Guardar** el PDF resultante con `PdfWriter` y `write()`.
4. **Verificar** el resultado.

# Plantillas/Código

```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("document.pdf")
print(f"Pages: {len(reader.pages)}")
text = "".join(page.extract_text() for page in reader.pages)

# Fusionar
writer = PdfWriter()
for pdf_file in ["doc1.pdf", "doc2.pdf"]:
    for page in PdfReader(pdf_file).pages:
        writer.add_page(page)
with open("merged.pdf", "wb") as out:
    writer.write(out)

# Rotar
page = reader.pages[0]
page.rotate(90)
```

```python
import pdfplumber
with pdfplumber.open("document.pdf") as pdf:
    for i, page in enumerate(pdf.pages):
        print(page.extract_text())
        for j, table in enumerate(page.extract_tables()):
            print(f"Table {j+1} on page {i+1}:", table)
```
