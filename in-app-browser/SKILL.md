---
name: in-app-browser
description: Abrir, ver, leer o interactuar con una página web usando InAppBrowser, el navegador integrado en el panel derecho; es la vía por defecto cuando la tarea requiere mostrar, leer o interactuar con una web.
whenToUse: Activar cuando la tarea involucre abrir, ver, leer o interactuar con una página web y InAppBrowser esté disponible en el agente actual.
---

# Objetivo

Controlar el navegador integrado de la app en el panel derecho mediante la herramienta `InAppBrowser`, usando acciones con `action` y `params`.

# Reglas

- **Usar la herramienta nativa `InAppBrowser`** sobre la conexión de control existente. Si falta o no está seleccionable, avisar al usuario que el control de navegador no está disponible y pedirle que lo active en Settings → Permissions & control → Browser.
- **Superficie por defecto:** navegar aquí sin esperar a que el usuario nombre el navegador integrado. Excepciones: el usuario pide su propio navegador (Chrome, Edge) o la página depende de su sesión externa; o no necesita ver la página (usar fetch/search).
- **`tabId` es la única identidad de página visible al agente.** Llamar `list_tabs` antes de actuar sobre páginas existentes y reutilizar el `tabId` en `params.tabId`. Nunca pasar session/owner/conversation ID.
- **Los tabs abiertos manualmente por el usuario también son objetivos válidos.**
- **URLs handoff/embedded:** navegar EXACTAMENTE a la variante devuelta; obtener una URL fresca por apertura; nunca mostrar URLs con tokens.
- **Acciones reales (`mouse_click`, `hover`, `send_keys`, `key_type`, `drag`)** solo llegan a una pestaña visible y fallan con `IN_APP_BROWSER_TAB_NOT_VISIBLE` si el panel está oculto.
- **Acciones de interacción aceptan `snapshot: true`** para observar tras actuar; el snapshot reconstruye la tabla `@e`.
- **Usar `wait` para cambios async** en lugar de delays fijos.

# Paso a paso

1. Llamar `list_tabs`; si la página existe, `find_tab` con su URL exacta y guardar `tabId`; si no, `navigate` con `newTab: true`.
2. `snapshot` para leer la página y obtener referencias `@e`.
3. `click`/`fill` (opcionalmente con `snapshot: true`), luego verificar.
4. `evaluate` o `cdp` solo cuando las acciones normales no basten.
5. `close_tab` con el `tabId` exacto cuando la página temporal ya no sirva.

# Plantillas/Código

```json
{ "action": "navigate", "params": { "url": "https://example.com", "newTab": true } }
```

```json
{ "action": "click", "params": { "tabId": "id-from-list-tabs", "selector": "@e1" } }
```

Acciones: `navigate`, `list_tabs`, `find_tab`, `snapshot`, `read_page`, `find`, `click`, `mouse_click`, `fill`, `key_type`, `send_keys`, `select_option`, `hover`, `scroll`, `drag`, `wait`, `upload`, `dialog`, `network`, `save_as_pdf`, `evaluate`, `cdp`, `screenshot`, `close_tab`, `close_session`.
