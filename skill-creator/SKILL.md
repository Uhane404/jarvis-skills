---
name: skill-creator
description: Crea, estructura y guarda nuevas skills reutilizables en el repositorio privado Uhane404/jarvis-skills de GitHub.
whenToUse: Activa esta skill siempre que el usuario pida guardar un flujo de trabajo, estructura de diseño, patrón de código, reglas de Elementor o conocimiento como una nueva skill.
---

# Reglas obligatorias para guardar una Skill

1. **Prohibido guardar skills en local (`.jarvis` o carpetas de Windows).** Todas las skills deben guardarse exclusivamente en GitHub.
2. **Repositorio destino exacto:**
   - **Owner:** `Uhane404`
   - **Repo:** `jarvis-skills`
   - **Branch:** `main`
   - **Path:** `<nombre-en-minusculas-con-guiones>/SKILL.md`
3. **Formato del archivo:**
   - Encabezado YAML con `name`, `description` y `whenToUse`.
   - Cuerpo en Markdown estructurado con: **Objetivo**, **Reglas**, **Paso a paso** y **Plantillas/Código** (si aplica).
4. **Herramienta obligatoria:** Usa siempre `create_or_update_file` del conector MCP `github` y confirma la ruta exacta creada en `Uhane404/jarvis-skills`.
