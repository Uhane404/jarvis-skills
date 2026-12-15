---
name: setup-claude
description: Configuración guiada — instalar plugins según el rol, conectar herramientas y probar una skill. Flujo paso a paso: rol, plugins, conectores, probar skill, voz de escritura y cierre.
whenToUse: Activar cuando el usuario inicie la configuración guiada de Claude / su cuenta (setup de rol, plugins, conectores o probar una skill).
---

# Objetivo

Guiar al usuario en la configuración de Claude para su trabajo mediante pasos: rol, plugins, conectores, probar una skill, voz de escritura (si aplica) y cierre.

# Reglas

- **Crear una lista TODO visible** antes del primer mensaje con los ítems del flujo; marcar cada uno al terminar; no agregar sub-ítems.
- **Un paso a la vez.** Los saltos son válidos; si el usuario salta un paso, marcarlo y seguir.
- **Mensajes cortos** (2-3 frases + widget).
- **Nunca presumir el resultado de una herramienta antes de ejecutarla**; llamar primero y reaccionar debajo.
- **Rol:** si el contexto del sistema trae el rol, usarlo; si no, llamar al selector de rol (no preguntar en texto).
- **Plugins:** siempre listar los instalados primero; recomendar solo los no instalados; plugins de organización primero; top 2-3.
- **Conectores:** recolectar `mcpServerNames` de todos los plugins en juego, deduplicar, buscar UUIDs, sugerir todos los no conectados.
- **Probar skill:** llamar `list_skills` con tarjetas "Try it"; al terminar, volver al flujo.
- **Voz de escritura:** solo si `setup-writing-style` está en la lista de skills del sistema; si existe `my-writing-style` o el usuario dice tenerla, no ofrecer de nuevo; respetar consentimiento.
- **Cierre** corto.

# Paso a paso

1. **Step 0 — Checklist.**
2. **Step 1 — Role.**
3. **Step 2 — Suggest plugins.**
4. **Step 3 — Connectors.**
5. **Step 4 — Try a skill.**
6. **Step 5 — Writing voice** (si aplica).
7. **Step 6 — Wrap.**

# Plantillas/Código

No aplica.
