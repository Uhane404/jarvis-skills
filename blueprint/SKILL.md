---
name: blueprint
description: Elegir entre las herramientas Daimon Blueprint Automation, Widget, Binding y Canvas o enrutar una petición a la skill de dominio Blueprint correcta.
whenToUse: Activar cuando la tarea involucre los assets Blueprint (Automation, Widget, Binding, Canvas) o haya que decidir qué herramienta/skill de dominio usar.
---

# Objetivo

Enrutar las tareas entre los cuatro assets de Blueprint: Automation (ejecuta trabajo), Widget (renderiza UI y estado), Binding (conecta Automation con Widget) y Canvas (coloca Widgets).

# Reglas

- **Cada salida es JSON estructurado:** éxito `{ "ok": true, ... }`, fallo `{ "ok": false, "error": { "code", "message", ... } }`. Ramificar por `ok`.
- **Usar ids devueltos; nunca inventar** `automationId`, `widgetId`, `bindingId`, `canvasId`, `mountId`, `viewId`.
- **Resolver assets por nombre con `list`; leer con `read`.** Paginar con `offset` hasta que desaparezca `page.nextOffset`.
- **Errores de argumento** devuelven `invalid_argument` con `error.path`; errores de dominio `validation_failed`; cuota/onboarding nunca retryable.
- **Usar la cadena de assets más corta** que satisfaga la petición.
- **No reportar completado hasta que la verificación correspondiente pase.**
- **Enrutamiento:** Automation → `automation/SKILL.md`; Widget → `widget/SKILL.md` (+ `widget/references/runtime-api.md`); Binding → `binding/SKILL.md`; Canvas → `canvas/SKILL.md`.

# Paso a paso

1. Determinar el asset o dominio que resuelve la petición.
2. Leer la skill de dominio correspondiente.
3. Seguir las cadenas estándar: Widget estático (create → index.html → validate → show/place), Automation (create → entry → run → readRun), Automation-backed Widget (schemas → crear ambos → validate html → binding → run → verificar entrega), File Widget.
4. Verificar antes de reportar.

# Plantillas/Código

No aplica.
