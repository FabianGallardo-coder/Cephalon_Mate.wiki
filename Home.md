# Cephalon Mate — Wiki

> Asistente de Warframe con IA local (Ollama) en Rust — TUI + GUI opcional

---

## 📖 Índice

| Página | Descripción |
|--------|-------------|
| [Arquitectura](Arquitectura) | Diseño por capas, decisiones técnicas, flujo de datos |
| [Estructura del Repo](Estructura-del-Repo) | Árbol de directorios, convenciones |
| [Datos y Repositorios](Datos-y-Repositorios) | APIs, fuentes, frecuencias, atribución |
| [Personalidades](Personalidades) | Ordis, Suda, Simaris — prompts y trato al usuario |
| [Modelos Ollama](Modelos-Ollama) | Modelos por recursos, puerto 12434, creación automática |
| [Fansite Kit Audio](Fansite-Kit-Audio) | Catálogo de sonidos, mapeo NPC/evento |
| [Comandos](Comandos) | TUI, CLI flags, atajos |
| [QA y Testing](QA-y-Testing) | Suite de datos (--qa), QA end-to-end, CI |
| [Desarrollo](Desarrollo) | Build, tests, debug, contribución |
| [Créditos](Creditos) | Atribución Digital Extremes, WFCD, warframe.market, etc. |

---

## 🚀 Inicio Rápido

```powershell
# Clonar
git clone https://github.com/FabianGallardo-coder/Cephalon_Mate.git
cd Cephalon_Mate

# Requisitos: Rust 1.85+, Ollama en puerto 12434
# Modelos: cehalon-ordis/suda/simaris, qwen2.5:3b, qwen2.5:1.5b, nomic-embed-text

# TUI (default)
cargo run --release

# GUI (feature-gated)
cargo run --release --features gui -- --gui

# QA de datos
cargo run --release -- --qa
cargo run --release -- --qa --sync

# Pregunta headless
cargo run --release -- --ask "¿Dónde dropea Serration?"

# Ver ayuda
cargo run --release -- --help
```

---

## 🎮 Personalidades

| Comando | Cephalon | Voz | Estilo |
|---------|----------|-----|--------|
| `/personality ordis` | Ordis | Ordis | Militar, directo, "Tenno" |
| `/personality suda` | Suda | Lotus | Erudita, curiosa, "Viajero" |
| `/personality simaris` | Simaris | Lotus | Analítico, escáner, "Operador" |

---

## 🔧 Tools Disponibles

| Tool | Descripción |
|------|-------------|
| `worldstate` | Fissuras, alertas, sortie, invasiones (live) |
| `buscar_item` | Info completa: stats, drops, receta, polaridades |
| `donde_encontrar` | Fuentes de drop con %, polaridades, mods compatibles, receta |
| `consultar_precio` | Precio warframe.market (caché TTL 5 min) |
| `buscar_guia` | RAG stub (Fase 2) |

---

## 📊 QA de Datos

```powershell
# Suite completa (27 checks)
cargo run --release -- --qa

# Con sync previo
cargo run --release -- --qa --sync
```

**Checks**: warframes (8), mods (7), drops, probabilidades 0-100%, integridad upstream, items desconocidos, prefetch intención.

---

## 🔗 Enlaces

- **Repo**: https://github.com/FabianGallardo-coder/Cephalon_Mate
- **Releases**: https://github.com/FabianGallardo-coder/Cephalon_Mate/releases
- **Issues**: https://github.com/FabianGallardo-coder/Cephalon_Mate/issues
- **Warframe Fansite Kit**: https://digitalextremesltd.app.box.com/s/vh2u41yhdlgp3girffucbynadoi33173
- **WFCD**: https://github.com/WFCD/warframe-items
- **warframe.market**: https://warframe.market
- **warframestat.us**: https://api.warframestat.us
- **Ollama**: https://ollama.com

---

> **Cephalon Mate** es un proyecto de fans, no afiliado a Digital Extremes Ltd. ni Warframe.
> Warframe y todos los contenidos relacionados son propiedad de Digital Extremes Ltd.