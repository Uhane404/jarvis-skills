---
name: setup-cowork
description: Configuración guiada de Claude Cowork — instalar plugins según el rol, conectar herramientas y probar una skill.
whenToUse: Activar cuando el usuario inicie la configuración guiada de Claude Cowork (rol, plugins, conectores, probar skill).
---

# Objetivo

Guiar al usuario en la configuración de Claude para su trabajo con el flujo guiado de setup de Cowork.

# Reglas

- **Crear una lista TODO visible** antes del primer mensaje; marcar cada ítem al terminar.
- **Un paso a la vez**; saltos permitidos; mensajes cortos (2-3 frases + widget).
- **Nunca presumir el resultado de una herramienta antes de ejecutarla.**
- **Rol:** usar el del contexto o llamar al selector; no preguntar en texto.
- **Plugins:** listar instalados primero, recomendar solo los no instalados; organización primero.
- **Conectores:** recolectar `mcpServerNames` de todos los plugins en juego, deduplicar y sugerir todos los no conectados.
- **Probar skill:** `list_skills` con tarjetas "Try it".
- **Voz de escritura:** solo si `setup-writing-style` aparece en las skills; si ya tiene `my-writing-style`, no ofrecer; respetar consentimiento.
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
