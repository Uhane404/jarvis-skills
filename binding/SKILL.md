---
name: binding
description: Crear, leer, validar, reparar, borrar o solucionar problemas de los Bindings automation_widget de Daimon Blueprint entre resultados de Automation y slots de Widget.
whenToUse: Activar cuando se conecte una Automation con un Widget (slots.main, events.submit), se valide o repare un Binding, o se diagnostiquen problemas de entrega automatización→widget.
---

# Objetivo

Gestionar el Binding: la conexión durable entre una Automation y un Widget (artefacto → `Widget.slots.main`, `Widget.events.submit` → entrada de la Automation).

# Reglas

- **Antes de crear:** la Automation usa `result.kind: "artifact"` con schema de objeto; el Widget declara `slots.main` compatible y, si declara `events.submit`, su schema es compatible con la entrada de la Automation; `index.html` existe y valida.
- **`Binding.create`** valida y conecta; no ejecuta la Automation ni muestra el Widget. Devuelve `bindingId` y el estado inicial.
- **Un Widget tiene un Binding principal activo** en `Widget.bindings.main`. Crear otro hace activo al nuevo y el anterior queda `invalid` con `superseded`.
- **Estados:** `pending_run`, `valid`, `invalid`.
- **Revalidación automática:** `AutomationUpdate` y `Widget.update` revalidan Bindings; tras cambios de página/recurso, llamar `Widget.validate` y luego `Binding.validate`.
- **Listo para reportar:** `Binding.validate` ok con `valid` o `pending_run`; run terminal `succeeded`; fila de `deliveryResults` con `status: "succeeded"`, `widgetId` y `slot: "main"` esperados; `Widget.read` con `latestData.main` correcto y `lastRun`.
- **Reparar según el issue:** `result_not_bindable`, `schema_mismatch`, `event_input_mismatch`, `render_smoke_failed`, `superseded`, `binding_not_active`, `binding_not_deliverable`, `not_found`, `validation_failed`.
- **List y delete:** `Binding.list` con filtros `automationId`/`widgetId`; `Binding.delete` elimina el edge sin borrar endpoints ni placements.

# Paso a paso

1. Verificar contratos de Automation y Widget.
2. Crear con `Binding.create` (`automationId`, `widgetId`).
3. Validar y leer estado; ejecutar la Automation y comprobar la entrega.
4. Reparar el contrato del dueño inválido y revalidar.

# Plantillas/Código

```json
{
  "action": "create",
  "automationId": "automation_generated",
  "widgetId": "widget_generated"
}
```
