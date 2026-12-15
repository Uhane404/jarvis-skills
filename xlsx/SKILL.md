---
name: xlsx
description: Crear, editar y analizar hojas de cálculo (.xlsx, .xlsm, .xltx, .csv, .tsv) con openpyxl y pandas. Usar cuando un archivo de hoja de cálculo sea la entrada o salida principal.
whenToUse: Activar cuando el usuario quiera abrir, leer, editar o arreglar un .xlsx/.xlsm/.xltx/.csv/.tsv, crear una hoja desde cero o desde otras fuentes, convertir formatos tabulares o limpiar datos tabulares sucios en una hoja de cálculo.
---

# Objetivo

Crear, editar y analizar hojas de cálculo con fórmulas, formato y recálculo correctos, siguiendo las convenciones del archivo existente.

# Reglas

- **Fuente profesional** (Arial, Times New Roman) en toda la salida, salvo que el usuario diga otra cosa.
- **Cero errores de fórmula.** Nunca entregar mientras `recalc.py` informe `errors_found`.
- **Usar fórmulas, nunca resultados hardcodeados.** Escribir `=SUM(B2:B9)`, no el total calculado en Python.
- **Seguir literalmente la especificación del usuario.** Nombres exactos de pestañas, encabezados exactos, fórmulas indicadas.
- **Documentar cada suposición y número hardcodeado** donde el lector lo vea (comentario de celda o celda adyacente al final de una tabla).
- **Al editar un archivo existente: coincidir exactamente con sus convenciones.** Encontrar primero las celdas de entrada designadas y escribir solo ahí.
- **Recalcular siempre que haya fórmulas.** openpyxl escribe fórmulas sin valores en caché.
- **Una recalculación verde prueba que las fórmulas evalúan, no que son correctas.**
- **Workbook con enlaces externos:** re-guardar con openpyxl y recalcular pierde esos enlaces; copiar sus valores antes de guardar.

# Paso a paso

1. **Elegir enfoque:** openpyxl para crear/editar con fórmulas y formato; pandas para carga masiva; markitdown para vista rápida; dos pasadas de `load_workbook` para leer fórmulas y valores.
2. **Escribir el script** importando openpyxl/pandas directamente (preinstalados; no ejecutar pip install salvo fallo).
3. **Recalcular** con `python scripts/recalc.py output.xlsx [timeout]` si hay fórmulas.
4. **Verificar** el resultado: corregir errores de fórmula, comprobar valores esperados.

# Plantillas/Código

```bash
python scripts/recalc.py output.xlsx 30
```

Gotchas de openpyxl:
- Leer un modelo requiere dos `load_workbook`: `data_only=True` (valores) y por defecto (fórmulas).
- `data_only=True` es destructivo si se guarda (elimina fórmulas).
- Celdas combinadas: escribir solo en el ancla superior izquierda.
- `.xlsm` pierde macros salvo `keep_vba=True`.
- Nombres de hoja con espacio se citan en referencias cruzadas: `='Assumptions Inputs'!$B$5`.
- Preferir funciones de la era Excel-2007 (`SUMIFS`, `INDEX`, `MATCH`, `IFERROR`, `SUMPRODUCT`); post-2007 requieren prefijo `_xlfn.` (`TEXTJOIN`, `CONCAT`, `IFS`, `SWITCH`, `MAXIFS`, `MINIFS`); nunca `XLOOKUP`, `XMATCH`, `SORT`, `FILTER`, `UNIQUE`, `SEQUENCE`.
