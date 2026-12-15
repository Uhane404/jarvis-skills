---
name: orchestrating-agent-swarms
description: Orquestar un enjambre de agentes de IA especializados trabajando en paralelo para acelerar drásticamente el desarrollo. Usar en codebases grandes, sistemas multi-etapa o refactors complejos que requieran ejecución concurrente.
whenToUse: Activar cuando se enfrente un refactor multi-archivo masivo, se desarrolle una aplicación full-stack completa desde cero o se necesite mezclar modelos para optimizar coste y rendimiento.
---

# Objetivo

En lugar de que un agente haga todo secuencialmente, orquestar un enjambre de especialistas que trabajan en paralelo, se comunican en tiempo real y entregan 5-10x más rápido.

# Reglas

- **Scope correcto:** descomponer la misión en tareas bien dimensionadas (ni demasiado pequeñas que desperdicien overhead, ni demasiado grandes que abrumen).
- **Rol claro por agente** (Frontend Builder, Database Architect, Tester) y **límites estrictos de archivos** y criterios de éxito por agente.
- **Dependencias:** configurar dependencias para que los agentes esperen a sus prerrequisitos; usar contexto compartido o buzón (p. ej. `.tmp/sync/`) para coordinación en tiempo real.
- **Enrutar modelos:** que el modelo correcto haga el trabajo correcto — Team Leads para lógica compleja/arquitectura/merge final; Builders para implementación; Validators para checks rápidos, tests y lint.
- **Monitorizar:** vigilar agentes atascados, conflictos de archivos o agentes descontrolados; matar y reasignar si hay quema de tokens sin progreso real.
- **Mantener `progress.md`** con qué agente del enjambre maneja qué archivo o límite.
- **Como orquestador principal (System Pilot)**, usar sub-agentes (`browser_subagent` o tareas asíncronas) para delegar bloques de trabajo aislados.

# Paso a paso

1. **Scope:** desglose de la misión y roles.
2. **Wire:** dependencias entre agentes y buzón de coordinación.
3. **Assign:** enrutamiento de modelos por rol.
4. **Run:** lanzar los agentes y monitorizar ejecución.
5. **Merge:** el team lead compila resultados, validadores corren checks finales, los agentes se apagan secuencialmente; registrar costes de tokens y guardar prompts exitosos como plantillas reutilizables.

# Plantillas/Código

No aplica.
