---
name: kimi-slides
description: Crear y editar presentaciones en formato PPTX usando el DSL intermedio .pptd; también leer pptx subidos y convertirlos a imágenes.
whenToUse: Activar cuando la tarea implique generar o editar archivos PPTX, crear presentaciones o convertir/leer documentos PPTX.
---

# Objetivo

Crear y editar presentaciones con kimi-slides, que define un DSL YAML (.pptd) y un CLI compañero para conversión bidireccional, validación y renderizado.

# Reglas

- **Leer `reference/pptd.md` y `reference/cli.md`** antes de generar.
- **Determinar requisito:** crear PPT, editar PPT existente (pptx) o replicar desde imágenes/PDF.
- **Determinar método de diseño:** autodirigido, sistema de diseño del usuario (no mezclar estilos), plantilla o transferencia de estilo.
- **Determinar entrada:** solo tema, documento completo, outline; ampliar con búsqueda salvo que se pida no hacerlo.
- **Determinar número de páginas:** prioridad a lo pedido; outline→páginas del outline; documento/tema→decidir según contenido.
- **Imágenes:** priorizar reales (productos, personas, lugares, casos); guardar en `media/`, sin distorsión; no añadir irrelevantes.
- **Validación:** usar `kimi-slides check` y `kimi-slides screenshot`; ignorar avisos heurísticos si el diseño es intencional.
- **Entrega:** en `.pptd` al final de cada respuesta con `<KIMI_REF type="kimi-slides" path="/abs/path/<file>.pptd" />`. No exportar PPTX por CLI; dirigir al editor.
- **Animaciones** y **notas (`note`)** solo si se piden.
- **Paralelizar** llamadas de escritura para acelerar la producción.
- **El `.pptd` no se escribe en `/tmp` ni `/work`.**

# Paso a paso

1. Leer contexto, `reference/pptd.md` y `reference/cli.md`.
2. Determinar tipo de solicitud, método de diseño, tipo de entrada y número de páginas.
3. Según el método: leer `reference/slides_categories.md` y el escenario; usar plantilla o transferir estilo.
4. Generar el .pptd, validar en varias rondas y revisar capturas.
5. Entregar con `kimi_ref`.

# Plantillas/Código

```text
<KIMI_REF type="kimi-slides" path="/abs/path/<file_name>.pptd" />
```
