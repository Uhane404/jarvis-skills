---
name: morning
description: Render the user's morning brief as a styled HTML artifact, or set it up as a recurring weekday task. Use only when the user explicitly asks to run, see, or set up their morning brief.
whenToUse: Activar cuando el usuario pida ejecutar, ver o configurar su brief matutino como tarea recurrente diaria.
---

# Objetivo

Renderizar el brief matutino del usuario como un artifacto HTML estilizado, o configurarlo como tarea recurrente de días laborables. Una vista de 30 segundos de la forma del día y las pocas cosas que vale la pena saber.

# Reglas

- **Solo activar cuando el usuario lo pida explícitamente.** Una pregunta sobre su día, agenda o calendario no es por sí misma una solicitud del brief; responderla directamente en su lugar.
- **El brief es HTML de un solo archivo.** La mitad superior es un ancla visual: el día dibujado como terreno con unas pocas palabras debajo. La mitad inferior son cosas importantes: lo que lo necesita, lo que ya está resuelto, y cualquier sección extra que haya pedido.
- **Configuración como tarea recurrente.** Inferir el idioma del brief: durante la sesión interactiva, el idioma en que escribió; de lo contrario, el idioma de su solicitud de configuración. Escribir el idioma inferido en el prompt de la tarea programada para que las ejecuciones no asistidas no tengan que adivinar.
- **Recopilar conexiones y ordenar herramientas disponibles en roles:** calendario · email · chat · otros (trackers de tareas, docs). Un rol faltante se salta; la página se adapta.
- **Si un rol principal (calendario, email, chat) no tiene herramienta conectada y la sesión es interactiva, mostrar la corrección como tarjetas de sugerencia de conector, no como prosa.**
- **Saltar todo esto en una ejecución programada no asistida.** Simplemente renderizar el brief.

# Paso a paso

1. **Gather:** Informar al usuario que esta skill tomará unos minutos. Verificar conexiones y ordenar herramientas en roles.
2. **Calendario:** una fetch, hoy 00:00 → mañana 24:00 en la zona horaria local. Solo los eventos de hoy se dibujan y clasifican. Los eventos de mañana son para contexto.
3. **Email (prioridad 1):** hilos donde fue preguntado y no ha respondido. Fallback: no leídos de las últimas 2d.
4. **Chat (prioridad 2):** menciones/DMs de ~2d terminando en una pregunta que no ha respondido o reaccionado con emoji.
5. **Preparación de mañana (prioridad 3):** para cada proyecto del paso anterior, una búsqueda de chat — {keyword} after:{7d ago} — y leer el documento vinculado si el evento tiene uno.
6. **Spare (prioridad 4):** emails enviados o chats con preguntas sin respuesta, u otra fuente (tareas asignadas a él y vencidas, docs pendientes de revisión).
7. **Sort:** Cada candidato va en una de dos listas o se descarta silenciosamente: Needs attention primero, luego Resolved debajo (una sola columna, ancho completo).
8. **Write:** Escribir el brief en el idioma del usuario. Ancla visual, luego Important things con dos listas (Needs attention y Resolved).

# Plantillas/Código

```bash
node -e "const{chromium}=require('playwright');(async()=>{const b=await chromium.launch({executablePath:'/opt/pw-browsers/chromium'});const p=await b.newPage({viewport:{width:960,height:1400}});await p.goto('file://<abs path>');await p.waitForTimeout(600);await p.screenshot({path:'brief.png',fullPage:true});await b.close();})();"
```
