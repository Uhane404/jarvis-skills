---
name: automation
description: Crear, leer, actualizar, borrar, ejecutar, cancelar, programar, disparar por condición o inspeccionar Daimon Blueprint Automations y sus registros de ejecución.
whenToUse: Activar cuando la tarea implique una Automation de Daimon Blueprint: crear/actualizar/ejecutar/cancelar/inspeccionar automatizaciones, sus triggers, entradas, ejecución, resultados, archivos o entregas.
---

# Objetivo

Gestionar el ciclo de vida de Daimon Blueprint Automations: trigger, contrato de entrada, ejecución, contrato de resultado, archivos, entrega y workspace.

# Reglas

- **Tres herramientas:** `AutomationCreate` (sin `action`), `AutomationUpdate` (sin `action`), `AutomationControl` (requiere `action` explícita).
- **Confirmar uso de cuota** antes de crear o actualizar materialmente una Automation Agent o una que llame plugins; esperar confirmación explícita.
- **Contrato de creación:** `title`, `description`, `trigger`, `input`, `execution`, `result`; `delivery` opcional; `input` solo el contrato.
- **`AutomationUpdate`**: siempre con `description` no vacía y actualizada.
- **Elegir trigger:** manual, schedule (cron+timezone), interval (mínimo 1h salvo petición explícita), once, condition.
- **Elegir Python o Agent:** Python (código) para trabajo determinista; Agent para investigación, síntesis o juicio semántico.
- **Resultado:** `artifact` para salida estructurada/Widget; `conversation` para agentes sin Widget.
- **Ejecutar y verificar:** un run tiene éxito solo cuando `AutomationControl` `action: "run"`/`"readRun"` alcanza terminal `status: "succeeded"`; revisar `deliveryResults` por separado.
- **Leer contenido de run** con acciones `readRunInput`, `readRunLogs`, `readRunArtifact`, `readRunTranscript`; paginar con `nextByteOffset`.
- **Antes de borrar**, decidir si los Widgets vinculados deben permanecer; `cascadeWidgetIds` elimina solo los seleccionados explícitamente.
- **Antes de cambiar trigger/ejecución/entrada/resultado**, preferir deshabilitar la Automation.

# Paso a paso

1. Crear Automation deshabilitada con trigger manual cuando sea posible.
2. Escribir y verificar la entrada Python (o configuración del agente).
3. Ajustar el trigger (once/schedule/interval/condition).
4. Ejecutar con `AutomationControl` `action: "run"`; verificar con `readRun`/`readRunArtifact`.
5. Habilitar solo tras verificar.

# Plantillas/Código

```json
{ "action": "run", "automationId": "automation_generated" }
```

```py
def run(ctx):
    return {"artifact": {"summary": "ready"}}
```
