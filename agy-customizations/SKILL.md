---
name: agy-customizations
description: Guía y referencia completa del sistema de personalización de Antigravity: cómo funcionan las personalizaciones, su prioridad de carga, mecanismos de descubrimiento y la creación de skills, reglas, plugins, hooks y servidores MCP.
whenToUse: Activar cuando el usuario pregunte cómo funcionan las personalizaciones de Antigravity o pida crear/ajustar skills, reglas, plugins, hooks o servidores MCP.
---

# Objetivo

Explicar y guiar el sistema de personalización de Antigravity (rules, skills, plugins, hooks, MCP servers) y cómo se descubren, priorizan y aplican.

# Reglas

- **Tipos de personalización:** Rules (`GEMINI.md`, `AGENTS.md`), Skills (`skills/<name>/SKILL.md`), Plugins (`plugins/<name>/plugin.json`), Hooks (`hooks.json`), MCP Servers (`mcp_config.json`).
- **Ubicaciones de descubrimiento:**
  - Workspace: `.agents/` (o `.agent/`, `_agents/`, `_agent/`) en la raíz del proyecto.
  - Reglas por directorio: `GEMINI.md`, `AGENTS.md`, `.agents/rules/*.md`.
  - Global: `~/.gemini/config/`.
- **Prioridad de carga (mayor a menor):** Workspace Project → Configuraciones declaradas (`skills.json`/`plugins.json`) → Global Discovery (`~/.gemini/config/`) → Built-in → Global declaradas.
- **Divulgación progresiva:** las skills no se cargan por defecto; solo nombre y descripción. El contenido completo solo al activarse.
- **Deduplicación:** las personalizaciones se deduplican por ruta resuelta.
- **Configs JSON:** `skills.json` y `plugins.json` registran personalizaciones en ubicaciones no estándar.

# Paso a paso

1. Determinar el tipo de personalización necesario.
2. Elegir la ubicación y precedencia correctas.
3. Seguir la guía específica: `docs/rules.md`, `docs/skills.md`, `docs/plugins.md`, `docs/hooks.md`, `docs/mcp_servers.md`, `docs/json_configs.md`.
4. Crear la personalización y verificar que se descubre y carga con la prioridad esperada.

# Plantillas/Código

No aplica.
