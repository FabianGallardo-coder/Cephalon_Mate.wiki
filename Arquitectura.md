# Arquitectura — Cephalon Mate

> Diseño por capas, decisiones técnicas, flujo de datos

---

## 🏗️ Visión General por Capas

```
┌─────────────────────────────────────────────────────────────┐
│  CAPA UI — ratatui (TUI) / egui (GUI, feature-gated)       │
│    · Header: logo, personalidad, modelo, estado Ollama      │
│    · Panel izq: Worldstate (fissuras, alertas, sortie, inv) │
│    · Panel der: Chat streaming + input + historial          │
│    · HUD bottom: tools usadas, worldstate age, msg count    │
├─────────────────────────────────────────────────────────────┤
│  CAPA CEREBRO — Ollama (localhost:12434)                    │
│    · Modelfile según personalidad (ver Personalidades)      │
│    · System prompt + parámetros (temperature, num_ctx)      │
│    · Tool calling: el modelo elige qué tool usar            │
│    · Streaming de tokens hacia la UI                        │
├─────────────────────────────────────────────────────────────┤
│  CAPA TOOLS (funciones Rust expuestas al modelo)            │
│    · buscar_item(nombre)        → SQLite items WFCD         │
│    · donde_encontrar(nombre)    → drops/polaridades/recetas │
│    · consultar_precio(item)     → warframe.market (+caché)  │
│    · worldstate()               → alertas/fissuras/sortie   │
│    · buscar_guia(query)         → RAG (embeddings, stub)    │
├─────────────────────────────────────────────────────────────┤
│  CAPA DATOS — SQLite (data/cehalon_items.db)                │
│    · items, crafting, drops, polaridades  (sync WFCD)       │
│    · precios warframe.market             (TTL ~5 min)       │
│    · worldstate en memoria               (refresh ~60 s,    │
│      no se persiste)                                        │
│    · embeddings (nomic-embed-text)   (índice RAG, Fase 2)   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔄 Flujo de una Consulta

```
Usuario escribe en TUI/GUI
        │
        ▼
┌─────────────────────────────────────┐
│  PREFETCH POR INTENCIÓN             │
│  (src/brain/intent.rs)              │
│  • Detecta items mencionados        │
│  • Ejecuta tools ANTES de preguntar │
│  • Inyecta datos verificados        │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│  ARMADO REQUEST OLLAMA              │
│  • System prompt (personalidad)     │
│  • Historial + tools list           │
│  • Bloque [DATOS VERIFICADOS]       │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│  LOOP DE TOOLS (máx 4 rondas)       │
│  • Ollama responde / llama tool     │
│  • Tool ejecuta (SQLite/API)        │
│  • Resultado → segundo pase         │
└─────────────────────────────────────┘
        │
        ▼
Respuesta final en streaming → UI
```

---

## 🛡️ Decisiones Técnicas Clave

| Decisión | Justificación |
|----------|---------------|
| **Rust + ratatui/egui** | Performance, safety, single binary, cross-platform |
| **Ollama local (sin nube)** | Privacidad, latencia 0, offline, control total |
| **ureq (no reqwest/tokio)** | Sin async runtime, binario pequeño, bloqueante simple |
| **SQLite embebido** | Zero-config, portable, ACID, 20k+ items instantáneos |
| **Prefetch por intención** | Anti-alucinación: datos reales antes de que el modelo hable |
| **Feature-gated GUI** | `cargo run --features gui` — TUI por default, GUI opcional |
| **Audio en thread aparte** | rodio + mpsc channel — no bloquea UI, mapeo NPC/evento |
| **Prefetch por intención** | Anti-alucinación: datos reales antes de que el modelo hable |

---

## 🧵 Threads y Concurrencia

| Thread | Responsabilidad | Canal |
|--------|-----------------|-------|
| Main | Event loop TUI/GUI, input, render | — |
| Worldstate fetcher | Poll `api.warframestat.us` cada ~60s | `mpsc::Receiver<WorldState>` |
| WFCD sync | Descarga 26 categorías WFCD + upsert SQLite | `mpsc::Sender<WfcdMsg>` |
| Audio player | rodio sink + precarga sonidos Fansite Kit | `mpsc::Sender<AudioEvent>` |
| Streaming Ollama | `chat_stream` + loop de tools | `crossbeam_channel` |

---

## 🔒 Seguridad y Límites

- **Sin SQL injection**: todas las queries usan parámetros (`params![]`)
- **Mutex poison guard**: `lock().unwrap_or_else(|e| e.into_inner())`
- **Instant panic guard**: `Instant::now().checked_sub().unwrap_or_else(Instant::now)`
- **SQL wildcards escapados**: `%` y `_` removidos en `search_items`
- **URL encoding**: `urlencoding::encode()` en `fetch_and_cache_price`
- **Tool rounds limit**: máx 4 iteraciones por mensaje
- **Stream EOF handling**: error si Ollama cierra sin `done: true`

---

## 📦 Estructura de Datos (SQLite)

```sql
-- Tabla principal: items (23 columnas)
CREATE TABLE items (
    unique_name TEXT PRIMARY KEY,  -- "/Lotus/Powersuits/Rhino"
    name TEXT NOT NULL,            -- "Rhino"
    description TEXT,
    type TEXT,                     -- "Warframe"
    category TEXT,                 -- "Warframes"
    subcategory TEXT,
    rarity TEXT,                   -- "Rare"
    polarity TEXT,                 -- "vazarin,vazarin" (CSV)
    mastery_req INTEGER,
    tradable INTEGER,
    image_name TEXT,
    build_price INTEGER,
    build_quantity INTEGER,
    build_time INTEGER,
    ingredients TEXT,              -- JSON array
    components TEXT,               -- JSON array (sets)
    wikia_url TEXT,
    drops TEXT,                    -- JSON array
    polarities TEXT,               -- JSON array
    stats TEXT,                    -- JSON object
    abilities TEXT,                -- JSON array
    passive TEXT,
    market_cost TEXT,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Precios warframe.market (TTL 5 min)
CREATE TABLE prices (
    item_slug TEXT PRIMARY KEY,
    item_name TEXT,
    sell_min INTEGER, sell_max INTEGER, sell_avg INTEGER,
    buy_max INTEGER, buy_min INTEGER, buy_avg INTEGER,
    volume_24h INTEGER,
    updated_at TEXT, expires_at TEXT
);
```

---

## 🌐 APIs Externas

| API | Endpoint | Uso | Frecuencia |
|-----|----------|-----|------------|
| **WFCD** | `https://raw.githubusercontent.com/WFCD/warframe-items/master/data/json/<CAT>.json` | 26 categorías (Warframes, Mods, Weapons, etc.) | Sync manual (`/sync`) o arranque |
| **warframe.market** | `https://api.warframe.market/v2/orders/item/{slug}` | Precios (órdenes online/ingame) | TTL 5 min por item |
| **warframestat.us** | `https://api.warframestat.us/pc/{fissures,alerts,sortie,invasions}` | Worldstate live | ~60s background |

---

## 📁 Estructura del Repo

```
Cephalon_Mate/
├── Cargo.toml / Cargo.lock
├── README.md, CHANGELOG.md, LICENSE
├── THIRD_PARTY_NOTICES
├── src/
│   ├── main.rs           # Entry point, CLI flags, event loop
│   ├── ui.rs             # TUI ratatui (header, worldstate, chat, input)
│   ├── audio.rs          # rodio thread + mapeo NPC/evento
│   ├── logo.rs           # ASCII logo + HUD sprites
│   ├── config.rs         # config.toml load/save
│   ├── qa.rs             # 27 checks (--qa / --qa --sync)
│   └── brain/
│       ├── client.rs     # Ollama client (ureq, streaming, tools)
│       ├── chat.rs       # ChatMessage, ChatRequest, StreamMsg
│       ├── tools.rs      # 5 tools + execute() + formatters
│       ├── intent.rs     # Prefetch por intención (detect_all, unknown_items)
│       ├── items.rs      # WFCD sync + SQLite + warframe.market
│       └── worldstate.rs # Background fetcher + formatters
├── modelfiles/           # Modelfiles personalidad (Ordis/Suda/Simaris)
├── docs/                 # Documentación técnica (wiki source)
├── scripts/qa_ollama.ps1 # QA end-to-end con Ollama real
└── .github/workflows/ci.yml
```

---

> Ver también: [Estructura del Repo](Estructura-del-Repo), [Datos y Repositorios](Datos-y-Repositorios), [Desarrollo](Desarrollo)