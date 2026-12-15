---
name: deep-research
description: Suite de herramientas para investigación exhaustiva basada en evidencia y redacción de informes largos: búsqueda iterativa, reflexión recursiva, visualización cuantitativa y salidas estructuradas (Markdown, docx, pdf, xlsx, pptx, webapp).
whenToUse: Activar cuando el usuario pida una investigación profunda, exhaustiva o basada en evidencia sobre un tema complejo, o un informe largo con fuentes verificadas.
---

# Objetivo

Conducir investigación exhaustiva y multidimensional sobre preguntas complejas, con verificación de evidencia y un informe estructurado rigurosamente fundamentado.

# Reglas

- **Fase de descubrimiento (bucle 10+ pasos):** leer adjuntos, aclarar intención con `ask_user`, realizar al menos 10 pasos de búsqueda, priorizar fuentes autoritativas, nunca fabricar datos, reflexionar tras cada ronda (Thinking Process + Summary concisos), análisis cuantitativo con Python, planificar visualizaciones.
- **Citas:** formato `[^index^]`, máx. dos por frase; los IDs son inmutables (no renumerar); sin sección de References al final.
- **Estructura:** TL;DR corto solo si la pregunta se responde en pocas frases; formato académico por defecto; párrafos de al menos 100 palabras; cada subsección con más de un párrafo; tablas como herramienta estructural principal; no incluir columna "Source" (poner citas dentro de las celdas).
- **Visualizaciones:** ECharts por defecto; para salida estática exportar a imagen e incrustar; nunca pegar opciones crudas/`<script>` en el informe.
- **Formato de salida:** si el usuario nombra docx/pdf/xlsx/pptx/webapp, generarlo así; si no, Markdown por defecto en el workspace.
- **Leer la skill del formato antes de generar salida no-Markdown**; para docx/pdf, primero generar el Markdown completo y luego convertir.
- **Aviso de alta sensibilidad:** en temas médicos, legales o financieros, incluir disclaimer al final.

# Paso a paso

1. Leer adjuntos y aclarar la intención.
2. Búsqueda iterativa e verificable (10+ pasos), con Thinking + Summary tras cada ronda.
3. Análisis cuantitativo y planificación de visualizaciones.
4. Redacción del informe con estructura, tablas y citas inmutables.
5. Revisión y mejora integrada de secciones débiles.
6. Entrega en el formato pedido (o Markdown por defecto).

# Plantillas/Código

Cita: `[^1^][^2^]` (nunca `[^1,2^]`). Salida por defecto: `./report.md` en el workspace.
