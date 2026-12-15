---
name: antigravity-guide
description: Guía completa, referencia rápida y sitemap de Google Antigravity (AGY), incluyendo el CLI (agy), Antigravity 2.0, Antigravity IDE, Python SDK, slash commands, keybindings y personalizaciones (skills, rules, MCP, sidecars).
whenToUse: Activar cuando el usuario pregunte cómo usar, configurar o personalizar Antigravity, AGY, el CLI agy, el Antigravity IDE o Antigravity 2.0.
---

# Objetivo

Proporcionar una guía y sitemap de Google Antigravity y dirigir al subdocumento correcto según la superficie sobre la que pregunte el usuario.

# Reglas

- **Leer el subdocumento correspondiente** en `references/` según la superficie:
  - CLI (`agy`): `references/cli.md`
  - IDE: `references/ide.md`
  - Antigravity 2.0: `references/app.md`
  - SDK de Python: `references/sdk.md`
- **Recuperación híbrida:** si el usuario pide actualizaciones recientes, integraciones avanzadas de Vertex AI o setups complejos no cubiertos, obtener la página en vivo del sitemap oficial.
- **Sitemap oficial:** docs en `https://antigravity.google/docs` (skills, rules, hooks, plugins, sidecars, mcp, browser, permissions, changelog, support).

# Paso a paso

1. Identificar la superficie de Antigravity a la que se refiere la pregunta.
2. Leer el subdocumento offline correspondiente.
3. Si la pregunta excede lo offline, hacer fetch de la página oficial del sitemap.
4. Responder con la referencia y el siguiente paso concreto.

# Plantillas/Código

No aplica.
