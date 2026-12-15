---
name: web-artifacts-builder
description: Suite de herramientas para crear artifactos HTML multi-componente elaborados con tecnologías web modernas (React, Tailwind CSS, shadcn/ui). Para artifactos complejos con manejo de estado, routing o componentes shadcn/ui.
whenToUse: Activar cuando el usuario pida un artifacto HTML complejo o multi-componente que requiera React, Tailwind CSS, shadcn/ui, manejo de estado o routing (no para HTML/JSX simple de un archivo).
---

# Objetivo

Construir artifactos HTML potentes empaquetados en un solo archivo usando React 18 + TypeScript + Vite + Parcel + Tailwind CSS + shadcn/ui.

# Reglas

- **Evitar el "AI slop":** evitar layouts centrados en exceso, gradientes morados, esquinas redondeadas uniformes y la fuente Inter.
- **Stack:** React 18 + TypeScript + Vite + Parcel (bundling) + Tailwind CSS + shadcn/ui.
- **Seguir los pasos:** inicializar → desarrollar → empaquetar en un solo HTML → mostrar al usuario → (opcional) probar.

# Paso a paso

1. **Inicializar el proyecto:** `bash scripts/init-artifact.sh <project-name>` y `cd <project-name>`.
   - Crea proyecto React + TypeScript (Vite), Tailwind CSS 3.4.1 con tema shadcn/ui, alias `@/`, 40+ componentes shadcn/ui, Radix UI, Parcel y compatibilidad Node 18+.
2. **Desarrollar el artifacto** editando los archivos generados.
3. **Empaquetar en un archivo HTML:**
   ```bash
   bash scripts/bundle-artifact.sh
   ```
   Produce `bundle.html` autocontenido con todo JS, CSS y dependencias inline. Requiere `index.html` en la raíz del proyecto.
4. **Compartir el artifacto** con el usuario.
5. **(Opcional) Probar/visualizar** con Playwright/Puppeteer solo si se pide o si surgen problemas.

# Plantillas/Código

```bash
bash scripts/init-artifact.sh <project-name>
cd <project-name>
bash scripts/bundle-artifact.sh
```

Referencia: https://ui.shadcn.com/docs/components
