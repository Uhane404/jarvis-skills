---
name: widgetdesign
description: Sistema de diseño de widgets Kimi. Leer antes de renderizar cualquier widget inline; cubre el contrato de runtime, layout de conversación y guía visual (design-system.md).
whenToUse: Activar antes de crear o estilizar un Widget Kimi, elegir su superficie (inline, Canvas, pinned, fullscreen) o decidir tamaños y layout.
---

# Objetivo

Diseñar respuestas visuales o interactivas compactas usando el sistema de diseño Kimi, eligiendo layout, gráfico, densidad e interacción que sirvan al contenido.

# Reglas

- **Superficie por defecto:** visualización inline de conversación salvo que la tarea apunte a otra superficie.
- **Leer la guía visual** `references/design-system.md` antes de escribir código, salvo estilos precisos ya dados por el usuario; leer `references/icon-system.md` si se usan iconos.
- **Runtime:** iframe sandbox con CSS del sistema Kimi ya cargado; usar variables y clases de host, no redefinirlas ni hardcodear colores/fuentes/radios.
- **Sin recursos externos:** nada de scripts externos, modules, stylesheets, imágenes, fonts, CDN, npm, fetch ni WebSocket. Gráficos y diagramas con SVG/Canvas/CSS/DOM.
- **Prosa explicativa fuera del widget**; el widget es solo la visualización.
- **Un contenedor raíz** con `padding-block-start: var(--kimi-space-4)` y `padding-inline: var(--kimi-space-4)`.
- **Tamaño en conversación:** que el wrapper ocupe `width: 100%`; mantener html, body y wrapper en flujo normal, altura según contenido; evitar `100vh`/`height: 100%`; mantener dentro de ~720px de alto.
- **Canvas/pinned/fullscreen:** leer `references/layout-and-sizing.md` para tamaños disponibles; adaptar solo lo necesario.

# Paso a paso

1. Elegir la superficie y el tamaño objetivo.
2. Leer las referencias visuales correspondientes.
3. Diseñar con variables y clases del sistema.
4. Verificar en el tamaño elegido.

# Plantillas/Código

No aplica.
