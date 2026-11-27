# Estructura del Repo — Cephalon Mate

---

## 📁 Árbol Completo

```
Cephalon_Mate/
├── Cargo.toml / Cargo.lock
├── README.md
├── CHANGELOG.md
├── LICENSE
├── THIRD_PARTY_NOTICES
├── .gitignore
├── .github/
│   └── workflows/ci.yml
├── docs/
│   ├── ARQUITECTURA.md
│   ├── DATOS_Y_REPOS.md
│   ├── ESTRUCTURA.md
│   ├── PERSONALIDADES.md
│   ├── MODELOS.md
│   └── FANSITE_KIT_AUDIO.md
├── src/
│   ├── main.rs
│   ├── ui.rs
│   ├── audio.rs
│   ├── logo.rs
│   ├── config.rs
│   ├── qa.rs
│   └── brain/
│       ├── mod.rs
│       ├── client.rs
│       ├── chat.rs
│       ├── tools.rs
│       ├── intent.rs
│       ├── items.rs
│       └── worldstate.rs
├── modelfiles/
│   ├── ordis.Modelfile
│   ├── suda.Modelfile
│   └── simaris.Modelfile
├── scripts/
│   └── qa_ollama.ps1
├── Warframe Fansite Kit/        # (gitignored, ~1.7 GB)
│   ├── Audio/
│   ├── Logos/
│   ├── Images/
│   ├── Key Art/
│   ├── Concept Art/
│   ├── Content Creation/
│   └── Languages/
└── data/                        # (gitignored)
    └── cehalon_items.db
```

---

## 📋 Descripción por Directorio

| Path | Descripción |
|------|-------------|
| `src/` | Código Rust principal |
| `src/brain/` | Capa "cerebro": cliente Ollama, chat, tools, intención, items, worldstate |
| `modelfiles/` | Modelfiles de personalidad (texto, se commitean) |
| `docs/` | Documentación técnica (fuente de esta wiki) |
| `scripts/` | Scripts auxiliares (QA end-to-end) |
| `Warframe Fansite Kit/` | Assets oficiales DE (gitignored, ~1.7 GB) |
| `data/` | SQLite runtime (gitignored) |
| `.github/workflows/` | CI/CD (build, tests, smoke, QA, GUI build) |

---

## 📄 Archivos Raíz

| Archivo | Propósito |
|---------|-----------|
| `Cargo.toml` | Dependencias, features (`gui`), metadata |
| `README.md` | Visión general, instalación, comandos, flags |
| `CHANGELOG.md` | Historial de versiones (Keep a Changelog) |
| `LICENSE` | MIT License |
| `THIRD_PARTY_NOTICES` | Atribución formal a terceros |
| `.gitignore` | `target/`, `data/`, `Warframe Fansite Kit*` |

---

## 🧠 Módulos `src/brain/`

| Archivo | Responsabilidad |
|---------|-----------------|
| `mod.rs` | Re-exports públicos |
| `client.rs` | `OllamaClient`: health, list_models, chat_stream, create_model |
| `chat.rs` | `ChatMessage`, `ChatRequest`, `ChatResponse`, `StreamMsg`, `ToolCall` |
| `tools.rs` | 5 `ToolDef` + `execute()` + formateadores (`buscar_item`, `donde_encontrar`, `consultar_precio`, `worldstate`, `buscar_guia`) |
| `intent.rs` | Prefetch: `detect_all`, `unknown_items`, `asks_game_data`, `prefetch_intents`, `prefetch_unknowns` |
| `items.rs` | WFCD sync (26 categorías), SQLite schema, warframe.market prices (TTL) |
| `worldstate.rs` | Background fetcher (`spawn_fetcher`), `fetch_now()`, formatters |

---

## 🎨 Assets y Modelfiles

| Path | Contenido |
|------|-----------|
| `modelfiles/ordis.Modelfile` | System prompt Ordis + parámetros |
| `modelfiles/suda.Modelfile` | System prompt Suda + parámetros |
| `modelfiles/simaris.Modelfile` | System prompt Simaris + parámetros |
| `Warframe Fansite Kit/Audio/` | 482 archivos (voces Ordis, Lotus, etc.) |
| `Warframe Fansite Kit/Logos/` | 29 archivos (logo TUI/GUI) |
| `Warframe Fansite Kit/Images/` | 1,588 sprites, íconos |
| `Warframe Fansite Kit/Key Art/` | 141 arte promocional |

---

## ⚙️ Configuración (`config.toml`)

```toml
personality = "ordis"          # ordis | suda | simaris
model = "qwen2.5:3b"           # modelo base Ollama
user_address = "Tenno"         # Tenno | Viajero | Operador
ollama_host = "http://127.0.0.1:12434"
worldstate_refresh_secs = 60
audio_enabled = true
```

---

## 🧪 Tests y CI

| Comando | Qué hace |
|---------|----------|
| `cargo test` | 57 unit/integration tests |
| `cargo run --release -- --smoke` | Smoke test (CI) |
| `cargo run --release -- --qa` | 27 checks QA datos |
| `cargo run --release -- --qa --sync` | QA + sync WFCD |
| `pwsh scripts/qa_ollama.ps1` | QA end-to-end con Ollama real (5 preguntas) |

**CI (`.github/workflows/ci.yml`)**:
- Build debug + release
- Tests
- Smoke test
- QA datos (informativo, `continue-on-error: true`)
- Scheduled diario 03:00 UTC: QA gate duro

---

## 📦 Features Cargo

```toml
[features]
default = []           # TUI only
gui = ["eframe", "egui", "egui_extras", "image"]
```

- **Default**: TUI only (ratatui + crossterm) — sin deps GUI
- `--features gui`: Incluye egui/eframe, compila con `--gui` flag

---

> Ver también: [Arquitectura](Arquitectura), [Datos y Repositorios](Datos-y-Repositorios), [Desarrollo](Desarrollo)