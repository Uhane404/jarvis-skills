---
name: doc-coauthoring
description: Guiar al usuario por un flujo estructurado de coautoría de documentación: recogida de contexto, refinamiento y estructura, y prueba con lector. Para escribir documentación, propuestas, especificaciones técnicas, documentos de decisión, RFCs o contenido estructurado similar.
whenToUse: Activar cuando el usuario mencione escribir docs, redactar propuestas, borradores de especificaciones, PRD, design doc, decision doc, RFC o una tarea de escritura sustancial.
---

# Objetivo

Guiar la creación colaborativa de documentos en tres etapas: Context Gathering, Refinement & Structure, y Reader Testing.

# Reglas

- **Ofrecer el flujo estructurado** explicando las tres etapas; si el usuario lo rechaza, trabajar de forma libre.
- **Actuar como guía activo**, directo y procedimental; no "vender" el enfoque, ejecutarlo.
- **Contexto:** hacer preguntas iniciales sobre tipo de documento, audiencia, impacto deseado, plantilla y restricciones; animar a volcar todo el contexto; luego 5-10 preguntas aclaratorias.
- **Refinamiento sección por sección:** preguntas aclaratorias, brainstorming (5-20 opciones), curación por el usuario, comprobación de lagunas, redacción, edición iterativa.
- **Usar `str_replace` para editar secciones**, nunca reimprimir el documento entero.
- **Probar con Reader Testing:** predecir preguntas de lector y probar con un Claude fresco o pedir al usuario que lo pruebe.
- **Dar autonomía al usuario** para ajustar/saltar etapas; no dejar lagunas acumularse.
- **Calidad sobre velocidad.**

# Paso a paso

1. **Stage 1 — Context Gathering:** preguntas meta, volcado de contexto, preguntas aclaratorias (5-10), confirmar transición.
2. **Stage 2 — Refinement & Structure:** crear scaffold con portada y placeholders; por cada sección: preguntas → brainstorming → curación → gap check → draft con `str_replace` → refinement iterativo.
3. **Stage 3 — Reader Testing:** generar 5-10 preguntas de lector, probar con sub-agente o instruir al usuario para que pruebe en conversación fresca; corregir lagunas.
4. **Final Review:** recomendar relectura final y verificación de hechos/enlaces; cerrar.

# Plantillas/Código

No aplica.
