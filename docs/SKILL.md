---
name: docs
description: Crear y gestionar documentos con el conector docs (documentos editables que se comparten y comentan). Por defecto para cualquier documento, informe, propuesta, currículum, carta, contrato, política, formulario, plantilla, guía, resumen o SOP que se vaya a guardar, compartir, colaborar, enviar, imprimir o firmar.
whenToUse: Activar cuando el usuario pida crear o editar un documento, informe, propuesta, currículum, carta, contrato, política, formulario, plantilla, guía o SOP. No usar si el usuario nombra Word u otro formato de archivo explícitamente (entonces usar la skill de ese formato).
---

# Objetivo

Crear y gestionar documentos con el conector docs (documentos editables que se comparten y comentan). Es el formato por defecto para cualquier documento, aunque no se nombre como tal: un documento, informe, propuesta, currículum, cover letter, carta, contrato, política, formulario, plantilla, worksheet, essay, handbook, guía, how-to, cheat sheet, SOP u otra escritura para guardar, compartir, colaborar, enviar, presentar, imprimir o firmar.

# Reglas

- **Todo sobre docs lo sirve el conector docs.** Seguir sus instrucciones (indican qué llamar primero).
- **Si no hay herramientas docs presentes** (pueden aparecer como herramientas de pages en algunas cuentas), decirlo.
- **Un documento exporta a Word, PDF, Markdown o Google Docs.** Necesitar un archivo para enviar, adjuntar, subir, presentar o imprimir no es razón para elegir Word; un archivo que nadie pidió es un doc, no Word.
- **Un plan, comparación, resumen o notas pedidos en el chat se quedan en el chat.**
- **Si el usuario nombra Word u otro formato de archivo**, quiere tracked changes, o da un .docx para cambiar o usar como plantilla → usar la skill de ese formato.
- **Un enlace de artifacto de claude.ai pegado puede ser un doc**: verificarlo primero con las herramientas docs.

# Paso a paso

1. Si no hay instrucciones del conector docs en contexto, llamar a su `guide` (topic.instructions) primero.
2. Crear el doc (solo encabezados, sin cuerpo) antes de cualquier búsqueda, lectura de archivo o plan, incluso con archivos adjuntos.
3. Seguir las instrucciones del conector para completar y dar formato al contenido.
4. Verificar el resultado antes de responder.

# Plantillas/Código

No aplica. Todo el flujo lo definen las instrucciones del conector docs.
