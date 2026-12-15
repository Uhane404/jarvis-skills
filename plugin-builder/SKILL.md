---
name: plugin-builder
description: Escanear, migrar, convertir, crear, actualizar y registrar plugins de Kimi desde una idea, web, repo de GitHub o paquete local; conversión por lotes de repos y migración de codex/claude/cursor/workbuddy.
whenToUse: Activar cuando se convierta una idea, repo, web o paquete local en plugin de Kimi, se editen metadatos/versiones de plugins, se conviertan repos por lotes o se migren plugins instalados de otras plataformas de agentes.
---

# Objetivo

Convertir ideas, archivos, repos de GitHub, sitios web o paquetes locales en plugins de Kimi: scaffold + validación local y registro en el mercado personal.

# Reglas

- **Este skill = SKILL.md + scripts incluidos** (`scripts/*.py`); el flujo local no depende de ningún CLI de catálogo externo.
- **Invocar scripts por su intérprete:** `python3 scripts/xxx.py …` o `bash scripts/xxx.sh …`.
- **Cinco puntos de entrada:** descripción, archivo subido, repo GitHub, URL web (Web-to-Skill), plugins instalados en otras plataformas.
- **Idioma del request:** seguir el idioma del último mensaje del usuario; pasar `--locale`/`--lang` explícitamente a los scripts.
- **No escribir a mano el manifiesto ni el esqueleto de SKILL.md nuevo**; usar `create_plugin.py`.
- **Actualizar plugins existentes:** metadatos con `update_plugin.py`; cuerpo/scripts con edición directa + `cachebuster.py`. Nunca `create_plugin.py --force` para cambiar campos.
- **Solo se puede modificar el directorio fuente del plugin**, nunca el directorio instalado.
- **Frontmatter de SKILL.md:** `name` + `description` con escenarios de disparo.
- **Sin registro con fallos de validación sin resolver:** ejecutar `validate_plugin.py` y obtener 0 errores.
- **Web-to-Skill:** usar `InAppBrowser`, nunca exportar/almacenar credenciales, nunca inventar APIs; acciones del navegador serializadas.
- **Confirmar con el usuario antes de escribir archivos o publicar.**

# Paso a paso

1. Identificar la entrada (descripción/archivo/repo/URL/migración).
2. Scaffold: `python3 scripts/create_plugin.py "<nombre>" --type skill-only --locale <lang> --description "..."`; o convertir con `convert_plugin_repo.py`.
3. Editar los campos reales y limpiar TODOs; traducir los locales.
4. Validar con `python3 scripts/validate_plugin.py <plugin-dir>` (0 errores).
5. Registrar: `bash scripts/register_personal.sh <plugin-dir>`; verificar con read-back.
6. Para migraciones: inventariar (sólo lectura) con `scan_installed.py`, presentar candidatos al usuario, convertir y registrar; no borrar nada en la plataforma original.

# Plantillas/Código

```bash
python3 scripts/create_plugin.py "<product-name>" --type skill-only \
  --display-name "<display>" --description "<description>" --locale <lang>
python3 scripts/validate_plugin.py <plugin-dir>
bash scripts/register_personal.sh <plugin-dir>
python3 scripts/convert_plugin_repo.py https://github.com/<owner>/<repo> --lang <lang>
python3 scripts/scan_installed.py --platform codex
python3 scripts/update_plugin.py <plugin-dir> --display-name "<nuevo>"
python3 scripts/cachebuster.py <plugin-dir>
```
