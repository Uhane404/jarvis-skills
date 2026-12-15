---
name: canvas
description: Crear, leer, actualizar o borrar Daimon Blueprint Canvases; colocar, mover, redimensionar, ordenar, quitar o inspeccionar placements de Widget y estado de vista local al placement; emitir un preview conversacional clicable que abre un Canvas existente.
whenToUse: Activar cuando se cree o modifique un Canvas, se coloque o mueva un Widget en un Canvas o se dirija al usuario a un Canvas existente.
---

# Objetivo

Operar el Canvas de Blueprint, la superficie de colocación de Widgets: metadatos del Canvas y estado de placement (`mountId`, `widgetId`, layout, z-order, viewState local).

# Reglas

- **Widget, data, input, Binding y Automation** siguen siendo propiedad de sus assets.
- **Usar ids generados por las herramientas**; nunca inventarlos.
- **Flujo estándar:** `Canvas.list/create` → `Widget.create/list/read` → escribir/validar `index.html` → `Canvas.placeWidget` → `Canvas.read`.
- **Para mostrar solo en Canvas**, colocar directamente; `Widget.show` solo cuando también se quiere conversación o dock.
- **Antes de mover un Widget de conversación al Canvas**, leer `widgetdesign/SKILL.md` y `widgetdesign/references/layout-and-sizing.md`.
- **Layout:** exactamente `{ mode, x, y, w, h }` con mode `"grid"` o `"free"`; z-order como campo top-level `zOrder`.
- **Grid defaults:** 12 columnas, col width 80px, row height 32px, gap 12px; mín 2x2, por defecto 5x8, máx 12x33. Free-layout mín 240x160, default 420x320, máx 960x1440.
- **`viewState.main`** es local al placement (tabs, filtros); `viewState.__daimonCanvasLayouts` lo mantiene el renderer.
- **Remover/borrar:** `removePlacement` quita un placement; `delete` quita el Canvas y todos sus placements, sin borrar Widgets/Bindings/Automations.
- **Preview conversacional:** bloque `daimon-canvas` con `canvasId` real y `title`.

# Paso a paso

1. Resolver o crear el Canvas y el Widget.
2. Escribir y validar `index.html` si es nuevo o adaptado.
3. Colocar con `placeWidget` y verificar con `Canvas.read`.
4. Actualizar layout/z-order/viewState con `updatePlacement`.
5. Emitir el preview `daimon-canvas` cuando se haya creado/colocado un Canvas al que dirigir al usuario.

# Plantillas/Código

```json
{
  "action": "placeWidget",
  "canvasId": "canvas_generated",
  "widgetId": "widget_generated",
  "layout": { "mode": "grid", "x": 0, "y": 0, "w": 5, "h": 8 }
}
```

```text
daimon-canvas
canvasId: canvas_generated
title: Dashboard title
```
