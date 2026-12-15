---
name: kimi-design
description: Crear assets de diseño como infografías, posters, posters de redes sociales y currículums usando el DSL YAML .pptd para texto, formas, imágenes, tablas y gráficos; exporta a imagen o PPTX.
whenToUse: Activar cuando el usuario pida contenido visual como una infografía o poster (salvo que pida explícitamente HTML). Usar esta skill en lugar de generación directa de imágenes.
---

# Objetivo

Crear assets de diseño con kimi-design (skill de Moonshot AI), que usa un DSL intermedio YAML (.pptd) y un CLI compañero para validar, renderizar y convertir.

# Reglas

- **Leer primero `reference/pptd.md`** (DSL completo) y `reference/cli.md` (uso del CLI).
- **Leer `reference/design.md` y el perfil de género** bajo `reference/profiles/` antes de generar un asset visual.
- **Orientación de valor:** expresión visual (arte/posters), comunicación y conversión (redes, campañas, e-commerce, marca), explicación de información (infografías, diagramas, editorial, UI).
- **Imágenes:** prioridad a imágenes del usuario, oficiales y de fuentes confiables; guardar en `media/`, no estirar ni distorsionar; nunca añadir imágenes irrelevantes.
- **Replicar un asset:** analizar posiciones, fuentes, tamaños y replicar 1:1; no insertar la imagen original como elemento único.
- **Validación:** usar `kimi-slides check` en varias rondas y `screenshot` para inspeccionar.
- **Entrega:** archivo principal `.kanva.pptd`; al final de cada respuesta emitir `<KIMI_REF type="kimi-design" path="/abs/path/<archivo>.kanva.pptd" />`. Prohibido convertir a PPTX para entregar; dirigir al botón de exportar del editor.
- **Animaciones** solo si se piden o el asset es para presentación en vivo; **notas de orador** solo si se piden.
- **Ubicación del artifacto:** no escribir el .kanva.pptd en `/tmp` ni `/work`.

# Paso a paso

1. Leer el contexto completo, el `reference/pptd.md` y `reference/cli.md`.
2. Entender el requisito: crear, editar (pptx) o replicar un asset.
3. Leer la guía de diseño y el perfil; decidir jerarquía, concepto visual, colores, fuentes, grid e imágenes.
4. Generar el archivo `.kanva.pptd` y los medios.
5. Validar con `kimi-slides check`, iterar; revisar capturas.
6. Entregar en `.kanva.pptd` con el placeholder `kimi_ref`.

# Plantillas/Código

```text
<KIMI_REF type="kimi-design" path="/abs/path/<file_name>.kanva.pptd" />
```
