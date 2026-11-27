# Comandos — Cephalon Mate

---

## ⌨️ Comandos TUI

| Comando | Sintaxis | Descripción |
|---------|----------|-------------|
| **Personalidad** | `/personality <ordis\|suda\|simaris>` | Cambia Cephalon activo (crea modelo si no existe) |
| **Modelo** | `/model <nombre>` | Cambia modelo base Ollama (ej. `qwen2.5:1.5b`) |
| **Estado** | `/status` | Muestra: personalidad, modelo activo, Ollama host, worldstate age, msg count, tools |
| **Worldstate** | `/worldstate` | Fuerza actualización inmediata (background) |
| **Sync** | `/sync` | Re-sincroniza BD items con WFCD (26 categorías) |
| **Créditos** | `/credits` | Muestra atribución completa (Digital Extremes, WFCD, warframe.market, etc.) |
| **Limpiar** | `/clear` | Limpia historial de chat |
| **Ayuda** | `/help` o `/?` | Lista de comandos y atajos |
| **Salir** | `/quit` o `/exit` | Salida limpia (restaura terminal + audio) |

---

## 🎯 Atajos de Teclado

| Tecla | Acción |
|-------|--------|
| `Tab` | Autocompleta comandos (cicla coincidencias) |
| `↑` / `↓` | Historial de mensajes (navega con Enter para reenviar) |
| `Ctrl+C` | Salida inmediata (restaura terminal) |
| `Esc` | (GUI) Cierra app |

---

## 🏷️ Autocompletado (Tab)

```powershell
# Escribe "/" + Tab → cicla: /personality /model /status /worldstate /sync /clear /quit /help
# Escribe "/per" + Tab → /personality
# Escribe "/m" + Tab → /model (luego /model qwen2.5:3b)
```

---

## 🚩 Flags CLI

| Flag | Descripción |
|------|-------------|
| `--version` / `-V` | Muestra versión y sale |
| `--help` / `-h` | Muestra ayuda y sale |
| `--smoke` | Chequeo arranque sin TUI (para CI) |
| `--qa` | Ejecuta suite QA datos WFCD (27 checks) |
| `--qa --sync` | Sincroniza WFCD + ejecuta QA |
| `--tool <nombre> [json]` | Ejecuta tool cruda y muestra salida |
| `--ask "<pregunta>"` | Pregunta headless (sin TUI), usa prefetch + tools |
| `--model <nombre>` | Sobrescribe modelo para `--ask` |

---

## 💡 Ejemplos de Uso

### Preguntas Headless (sin TUI)

```powershell
# Pregunta simple
cargo run --release -- --ask "¿Dónde dropea Serration?"

# Con modelo específico
cargo run --release -- --ask "¿Cuánto vale Soma Prime?" --model qwen2.5:1.5b

# Con personalidad específica
cargo run --release -- --ask "¿Qué mods van en Nova?" --model cehalon-suda:latest
```

### Ejecutar Tools Directas

```powershell
# Buscar item
cargo run --release -- --tool buscar_item '{"nombre":"Rhino"}'

# Dónde dropea (con tipo opcional)
cargo run --release -- --tool donde_encontrar '{"nombre":"Serration"}'
cargo run --release -- --tool donde_encontrar '{"nombre":"Nova","tipo":"warframe"}'

# Precio warframe.market
cargo run --release -- --tool consultar_precio '{"item":"rhino_prime_set"}'

# Worldstate (fissuras, alertas, etc.)
cargo run --release -- --tool worldstate '{"tipo":"fissure"}'
cargo run --release -- --tool worldstate '{"tipo":"all"}'
```

### QA de Datos

```powershell
# Suite completa (27 checks)
cargo run --release -- --qa

# Con sync previo (descarga WFCD + QA)
cargo run --release -- --qa --sync
```

### QA End-to-End (con Ollama real)

```powershell
# Por defecto usa modelo de config (cehalon-ordis)
pwsh scripts/qa_ollama.ps1

# Con modelo específico
pwsh scripts/qa_ollama.ps1 -Modelo cehalon-suda:latest
pwsh scripts/qa_ollama.ps1 -Modelo qwen2.5:3b
```

---

## 🎮 Flujo Típico

```powershell
# 1. Arrancar TUI
cargo run --release

# 2. En TUI:
> ¿Dónde dropea Serration?
# → Prefetch detecta "Serration" → ejecuta donde_encontrar → inyecta datos → Ordis responde con fuentes + %

> /personality suda
# → Cambia a Suda (crea cehalon-suda si no existe)

> /status
# → Muestra estado completo

> /sync
# → Re-sincroniza BD con WFCD (26 categorías)

> /credits
# → Muestra atribución completa

> /quit
# → Salida limpia
```

---

## 🔧 Variables de Entorno

| Variable | Default | Descripción |
|----------|---------|-------------|
| `CEPHALON_FANSITE_KIT` | Auto-detect | Ruta absoluta al Warframe Fansite Kit (Audio/) |

---

## 📋 Resumen Rápido

| Acción | Comando |
|--------|---------|
| Arrancar TUI | `cargo run --release` |
| Arrancar GUI | `cargo run --release --features gui -- --gui` |
| Pregunta rápida | `cargo run --release -- --ask "..."` |
| QA datos | `cargo run --release -- --qa` |
| QA + sync | `cargo run --release -- --qa --sync` |
| QA E2E Ollama | `pwsh scripts/qa_ollama.ps1` |
| Ver ayuda | `cargo run --release -- --help` |

---

> Ver también: [Personalidades](Personalidades), [QA y Testing](QA-y-Testing), [Arquitectura](Arquitectura)