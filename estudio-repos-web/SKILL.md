---
name: estudio-repos-web
description: Analiza estructuras HTML/CSS y animaciones de webs clonadas sin romper sus estilos, documentando componentes, selectores y comportamiento visual.
whenToUse: Activar cuando haya que examinar una web clonada, comprender su HTML, CSS o animaciones, documentar su estructura visual o preparar cambios sin alterar el diseño original.
---

# Objetivo

Examinar y comprender la estructura visual y los estilos de una web clonada, manteniendo intactos su diseño, sus componentes y sus animaciones.

# Reglas

- Trabajar primero en modo lectura: no modificar HTML, CSS, JavaScript ni recursos durante el análisis.
- No cambiar estilos globales, selectores, cascada, especificidad, orden de capas ni rutas de recursos.
- Distinguir los hallazgos observados de las inferencias; no inventar propiedades o comportamientos.
- Respetar los estados responsivos y documentar los breakpoints que se puedan comprobar.
- Si el usuario pide cambios después del análisis, hacer una copia de seguridad y limitar las ediciones al alcance solicitado.

# Paso a paso

1. Localizar los puntos de entrada HTML, las hojas de estilo, los scripts y los recursos de la web.
2. Examinar la estructura HTML e identificar contenedores, componentes, elementos reutilizados y puntos de anclaje.
3. Analizar los estilos asociados: selectores, propiedades, cascada, especificidad, layout, tipografía, colores y breakpoints.
4. Revisar las animaciones CSS y JavaScript: keyframes, duraciones, timing functions, delays, triggers y estados afectados.
5. Comprobar que el análisis no ha modificado los archivos ni el comportamiento original.
6. Entregar un resumen estructurado con componentes, estilos, animaciones, dependencias y riesgos de romper el diseño.

# Plantillas/Código

## Formato del informe

```markdown
## Estructura
- Componentes y jerarquía principal.

## Estilos
- Selectores, layout y propiedades relevantes.

## Animaciones
- Keyframes, duración, easing y activadores.

## Dependencias
- CSS, JavaScript, fuentes, imágenes y otros recursos.

## Riesgos
- Cambios que podrían alterar el diseño y cómo evitarlos.
```
