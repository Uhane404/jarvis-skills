---
name: permissioned-github
description: Guías para interactuar con GitHub y solicitar permisos al usuario cuando los comandos fallan por restricciones del entorno del agente. Autoritativa para el uso del CLI gh y del comando git.
whenToUse: Activar cuando el usuario pida interactuar con GitHub (issues, PRs, branches, búsquedas) y los comandos fallen por restricciones de permisos del entorno.
---

# Objetivo

Interactuar con GitHub de forma correcta usando `gh` y `git`, y solicitar permisos mínimos al usuario solo cuando un comando falle por restricciones.

# Reglas

- **Usar el CLI `gh`** para acciones en GitHub; siempre con `-R ORG/REPO`.
- **No usar otros comandos** como curl ni escribir scripts contra la API de GitHub directamente.
- **Operaciones de rama (push, etc.)** con el comando `git`.
- **Pedir permisos solo si el comando falla.** Cada solicitud muestra un prompt al usuario; solo pedir cuando la falla es conocida.
- **Formato de permiso:** `<command-binary>.<action>(<resource_json>)`.
  - resource_json: `org` (obligatorio, `*` = todas), `repo` (obligatorio, `*` = todos), `pr` opcional (read/create/update/approve/merge), `issue` opcional (read/create/update), `branch` obligatorio (read/create/update/delete; para read siempre `*`).
- **Al pedir permiso:** construir la cadena de permiso, llamar a `ask_permission` con Action="custom", Target=<permission-string>, sin BypassSandbox; luego ejecutar el comando denegado original.
- **Nunca redirigir o pipear la salida de `gh`** (no funciona en este entorno).
- **Operaciones no soportadas:** detenerse e informar al usuario que no se puede proceder y por qué.

# Paso a paso

1. Ejecutar el comando `gh`/`git` apropiado con `-R ORG/REPO`.
2. Si falla por restricción de permisos, construir el string de permiso mínimo (no poblar campos vacíos).
3. Llamar a `ask_permission` con Action="custom" y Target=<permission-string>.
4. Ejecutar de nuevo el comando original.

# Plantillas/Código

```shell
gh issue create --title "Bug report" --body "Description" -R myorg/myrepo
# Permission: gh.create({"org": "myorg", "repo": "myrepo", "issue": "*"})

gh pr comment 123 --body "Looks good" -R myorg/myrepo
# Permission: gh.update({"org": "myorg", "repo": "myrepo", "pr": "123"})

git push origin feature/my-feature
# Permission: git.create({"org": "myorg", "repo": "myrepo", "branch": "feature/my-feature"})
```
