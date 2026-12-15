---
name: skill-creator
description: Crea, estructura y guarda nuevas skills reutilizables en el repositorio privado jarvis-skills de GitHub.
whenToUse: Activa esta skill siempre que el usuario pida guardar un flujo de trabajo, estructura de diseño, patrón de código, reglas de Elementor o conocimiento como una nueva skill, o cuando detectes un proceso técnico repetitivo que convenga almacenar.
---

# Reglas para crear y guardar una nueva Skill en GitHub

Cuando el usuario te pida guardar una skill (o acepte tu propuesta de hacerlo), sigue estos pasos:

1. **Nombre de carpeta (`slug`):** Elige un nombre corto en minúsculas con guiones (ej. `animaciones-scroll-gsap`, `estructura-elementor-json`, `auditoria-web-ui`).
2. **Formato del archivo `SKILL.md`:**
   - Empieza siempre con el encabezado YAML (`name`, `description`, `whenToUse`).
   - Redacta en Markdown claro y directo: **Objetivo**, **Reglas de estructura/diseño**, **Paso a paso** y **Plantillas/Código** (si aplica).
3. **Subida directa a GitHub:**
   - Usa la herramienta de escritura del conector de GitHub en el repositorio `jarvis-skills`.
   - Guarda el archivo en la ruta `<nombre-de-la-skill>/SKILL.md` con el mensaje `Add skill: <nombre-de-la-skill>`.
4. **Confirmación:** Confirma al usuario que la skill ya está guardada en su repositorio `jarvis-skills` y explícale brevemente cuándo se activará.
