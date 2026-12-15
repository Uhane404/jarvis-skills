---
name: reverse-engineer-anything
description: Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets with REA. Use shipped-artifact or requested runtime evidence to explain features, compare versions, decompile code, or guide a reconstruction. Skip REA for ordinary source-repository architecture analysis.
whenToUse: Activar cuando el usuario necesite analizar binarios, paquetes, aplicaciones Electron/JavaScript, firmware o navegadores usando evidencia de runtime o descompilación, y no sea un análisis de repositorio de código fuente ordinario.
---

# Objetivo

Dominar el reverse engineering de objetivos nativos, gestionados, Electron/JavaScript, empaquetados, firmware y de navegador con REA. Usar evidencia del artifacto enviado o de runtime solicitado para explicar características, comparar versiones, descompilar código o guiar una reconstrucción.

# Reglas

- **Saltar REA para análisis ordinarios de repositorio de código fuente.** Usar herramientas normales de repositorio y no ejecutar comandos de readiness o proveedor de REA.
- **Conectar solo cuando sea necesario.** Instalar esta skill provee instrucciones; no registra el servidor MCP REA, instala motores de análisis ni agrega herramientas a un agente ya en ejecución.
- **Diagnosticar sin cambiar configuración de REA o cliente.** Si las herramientas están ausentes, leer `references/connection-and-recovery.md`. Diagnosticar el bloqueador observado, continuar con trabajo soportado útil y reanudar la tarea original tras la reparación.
- **Rutear el objetivo primero.** Elegir la primera herramienta según el tipo de objetivo (ASAR, APK, PE/ELF, firmware, .NET NativeAOT, navegador, Electron, captura de paquetes, WASM, EVM, Go, Rust, SQLite, ELF, core dump, recursos PE, binario nativo).
- **Resumir primero.** Comenzar con el resultado por defecto y usar su Evidence inline y contexto del grafo. Para aplicaciones JavaScript o layouts ELF grandes, llamar con `"detail": "summary"`.
- **Distinguir observaciones, inferencias e incógnitas.** Citar IDs de Evidence, preservar limitaciones y cobertura incompleta, nunca implicar que el análisis estático observó ejecución.
- **Cerrar sesión nativa al terminar.** Usar `close_binary` cuando la investigación esté completa.

# Paso a paso

1. **Diagnosticar sin cambiar configuración.** `npx` puede descargar el paquete y escribir en el caché de npm. Para Codex: `npx -y rea-agents@6.7.0 doctor --client codex --json`. Sustituir el cliente actual: `claude_code`, `claude_desktop`, `codex`, `cursor`, `gemini_cli`, `windsurf`, `devin`, `opencode`, `antigravity`, `copilot_cli`, `commandcode`, `vscode`, `grok_build`, `omp`, `grok_bot`.
2. **Distinguir la razón.** Registro faltante, malformado u obsoleto necesita reparación de configuración con alcance. Registro alineado sin herramientas en la sesión activa necesita reinicio/reconexión. Proveedor faltante afecta solo tareas que requieren ese proveedor.
3. **Para reparación de configuración, preparar plan de solo lectura:** `npx -y rea-agents@6.7.0 setup --client codex --dry-run --json`. Mostrar rutas propuestas exactas, backups y cambios; obtener aprobación antes de que setup escriba configuración o instale Hopper.
4. **Reiniciar/reconectar el agente afectado.** Verificar que las herramientas REA aparecen en la sesión y reanudar la investigación original.
5. **Elegir la herramienta según el objetivo:** `open_binary` para nativo/archivo activo; `analyze_javascript_application` para ASAR/JavaScript/Electron; `inspect_android_package` para APK; `inspect_managed_artifact` para .NET; `inspect_firmware_regions` para firmware; `list_browser_targets` para navegador; `capture_browser_scenario` para acciones de navegador; `inspect_evm_interface` para bytecode EVM; `inspect_wasm_artifact` para WebAssembly; `inspect_sqlite_database` para SQLite; `inspect_binary_layout` para ELF; `inspect_pe_resources` para recursos PE; `inspect_packet_capture` para capturas de paquetes; `list_electron_targets` para Electron.

# Plantillas/Código

```bash
npx -y rea-agents@6.7.0 analyze-javascript-application /ruta/absoluta/al/app --json
npx -y rea-agents@6.7.0 doctor --client codex --json
npx -y rea-agents@6.7.0 setup --client codex --dry-run --json
```
