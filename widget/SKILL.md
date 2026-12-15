---
name: widget
description: Crear, mostrar, actualizar, validar, borrar, renderizar o solucionar Daimon Blueprint Widgets, su index.html, data slots, eventos submit, input state, archivos y recursos de workspace.
whenToUse: Activar cuando la tarea implique crear o gestionar un Daimon Blueprint Widget, su UI index.html, slots de datos o eventos submit. Leer widgetdesign antes de crear cualquier widget.
---

# Objetivo

Gestionar un Daimon Blueprint Widget: un `index.html`, datos de pantalla, input state, eventos, archivos y recursos de workspace.

# Reglas

- **Crear primero la definición del Widget** (`type` por defecto `"html"`); luego escribir `workspaceRoot/index.html`, `Widget.validate`, y mostrar con `Widget.show` o `Canvas.placeWidget`.
- **Leer `widgetdesign/SKILL.md` antes de escribir HTML/CSS**; es la autoridad de diseño del Widget.
- **Inspeccionar y modificar existentes:** resolver con `Widget.list`/`widgetId`, leer `Widget.read`, leer el `index.html` antes de editar, preservar comportamiento; si cambian metadatos/slots/events llamar `Widget.update` y revisar `revalidatedBindings`.
- **Tras cambios de página/recurso con Binding activo**, llamar `Widget.validate` y `Binding.validate`.
- **Slots y eventos:** `slots.main` solo para entrega de artifacts de Automation; `events.submit` para input del Widget hacia la Automation; `slots` y `events` son campos hermanos.
- **API común:** `window.DaimonWidget` (`widgetId`, `title`, `data`, `status`, `inputState`, `theme`, `tokens`, `onDataChange`, `onStatusChange`, `onThemeChange`, `files`, `saveInput`, `emit`). Leer `references/runtime-api.md` antes de usarla.
- **Archivos:** usar `window.DaimonWidget.files` (`pick`, `readText`, `readBytes`, `write`, `writeText`, `url`, `download`); pasar solo `FileResourceRef` a la Automation.
- **Validación antes de reportar listo:** `Widget.validate` con `status: "valid"`, `index.html` completo y renderizando al tamaño elegido, datos de muestra schema-valid para dinámicos, evidencia de run+delivery para Automation-backed.
- **Estados:** `idle`/`running`, `needs_input`, `error`, `degraded`, `cancelled`. No reemplazar el documento completo al renderizar estado.
- **`Widget.delete` es force cascade:** elimina el Widget, sus placements, Automations relacionadas y Bindings.

# Paso a paso

1. Crear definición del Widget (y cargar `widgetdesign`).
2. Escribir `workspaceRoot/index.html`.
3. `Widget.validate` → `Widget.show` o `Canvas.placeWidget`.
4. Para dinámicos, definir slots/events y conectar Binding; ejecutar y verificar.
5. Modificar preservando lo que funciona; revalidar.

# Plantillas/Código

```json
{ "action": "create", "title": "Status card", "description": "Shows the latest pipeline status." }
```

```js
const [inputFile] = await window.DaimonWidget.files.pick({ accept: ".csv,text/csv", multiple: false });
if (!inputFile) return;
window.DaimonWidget.emit("submit", { inputFile });
```
