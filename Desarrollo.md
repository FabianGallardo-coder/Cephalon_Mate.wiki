# Desarrollo — Cephalon Mate

---

## 🛠️ Setup del Entorno

### Prerrequisitos

| Herramienta | Versión | Notas |
|-------------|---------|-------|
| Rust | 1.85+ | `rustup default stable` |
| Ollama | 0.40+ | Puerto 12434 (ver [Modelos Ollama](Modelos-Ollama)) |
| Git | 2.40+ | Para clonado y CI |
| PowerShell | 7+ | Scripts QA (`scripts/qa_ollama.ps1`) |

### Clonado y Build

```powershell
git clone https://github.com/FabianGallardo-coder/Cephalon_Mate.git
cd Cephalon_Mate

# TUI (default)
cargo build --release
cargo run --release

# GUI (feature-gated)
cargo build --release --features gui
cargo run --release --features gui -- --gui
```

### Warframe Fansite Kit (Assets)

```powershell
# Descargar desde: https://digitalextremesltd.app.box.com/s/vh2u41yhdlgp3girffucbynadoi33173
# Extraer en raíz del repo:
# Cephalon_Mate/Warframe Fansite Kit/

# Verificar estructura:
ls Warframe Fansite Kit/
# Audio/  Logos/  Images/  Key Art/  Concept Art/  Content Creation/  Languages/
```

> **Nota**: El kit NO se commitea (`.gitignore` excluye `Warframe Fansite Kit*`). Pesa ~1.7 GB.

---

## 🧪 Testing Local

### Tests Unitarios

```powershell
# Todos los tests
cargo test

# Verbose
cargo test -- --nocapture

# Solo un módulo
cargo test brain::items

# Solo un test
cargo test brain::items::tests::warframe_item_parses_stats_abilities_and_polarities

# Tests ignorados (requieren Ollama/BD)
cargo test -- --ignored
```

### QA de Datos

```powershell
# Solo QA (BD actual)
cargo run --release -- --qa

# QA + sync WFCD
cargo run --release -- --qa --sync
```

### Smoke Test

```powershell
cargo run --release -- --smoke
# Debe imprimir: "✅ Worldstate actualizado"
```

### QA End-to-End (Ollama Real)

```powershell
# Default (cehalon-ordis)
pwsh scripts/qa_ollama.ps1

# Con modelo específico
pwsh scripts/qa_ollama.ps1 -Modelo cehalon-suda:latest
pwsh scripts/qa_ollama.ps1 -Modelo qwen2.5:3b
```

---

## 🔧 Debugging

### Logs Verbose

```powershell
# TUI con logs
RUST_LOG=debug cargo run --release 2>&1 | Tee-Object debug.log

# QA con logs
cargo run --release -- --qa --sync 2>&1 | Tee-Object qa_debug.log

# Solo errores
cargo run --release 2>&1 | Select-String "ERROR|WARN|error|warn"
```

### Debug TUI (ratatui)

```powershell
# Reducir terminal para test narrow layout
# Resize event se maneja automáticamente

# Ver key events
RUST_LOG=trace cargo run --release 2>&1 | Select-String "KeyEvent|KeyCode"
```

### Inspección BD SQLite

```powershell
# Python (sqlite3 no instalado por default en Windows)
python -c "
import sqlite3
conn = sqlite3.connect('data/cehalon_items.db')
cursor = conn.cursor()
cursor.execute('SELECT COUNT(*) FROM items')
print(f'Items: {cursor.fetchone()[0]}')
cursor.execute('SELECT name, polarity FROM items WHERE type LIKE \"%Warframe%\" LIMIT 5')
for row in cursor.fetchall(): print(row)
"
```

### Debug Ollama

```powershell
# Health check
curl http://127.0.0.1:12434/api/tags

# Listar modelos
ollama list

# Chat manual
curl -X POST http://127.0.0.1:12434/api/chat -H "Content-Type: application/json" -d '{"model":"cehalon-ordis","messages":[{"role":"user","content":"hola"}],"stream":false}'

# Ver logs Ollama
ollama serve  # en otra terminal
```

---

## 🔄 Hot Reloading (Development)

### Cargo Watch

```powershell
# Instalar
cargo install cargo-watch

# Auto-rebuild + run TUI en cambios
cargo watch -x "run --release"

# Solo check
cargo watch -x check

# Tests en cambios
cargo watch -x test
```

> **Nota**: TUI requiere terminal interactiva; `cargo watch` puede interferir con stdin. Mejor usar `cargo watch -x check` y run manual.

---

## 📦 Release Process

### Versionado

```toml
# Cargo.toml
version = "1.0.0"  # SemVer: MAJOR.MINOR.PATCH
```

### Checklist Pre-Release

- [ ] `cargo test` → 57 passed
- [ ] `cargo run --release -- --smoke` → OK
- [ ] `cargo run --release -- --qa` → 27 PASS
- [ ] `cargo run --release -- --qa --sync` → 27 PASS
- [ ] `pwsh scripts/qa_ollama.ps1` → 5/5
- [ ] `pwsh scripts/qa_ollama.ps1 -Modelo cehalon-suda:latest` → 5/5
- [ ] `cargo run --release --features gui -- --gui` → compila y arranca
- [ ] `cargo run --release -- --ask "test"` → responde con prefetch
- [ ] `CHANGELOG.md` actualizado
- [ ] `Cargo.toml` version bump

### Tag y Push

```powershell
git tag -f -a v1.0.1 -m "v1.0.1 — descripción"
git push --force origin v1.0.1
git push origin Master
```

> CI se dispara en push a `Master` + tag → build, test, smoke, QA, GUI build.

---

## 🏗️ CI/CD (GitHub Actions)

### Workflow (`.github/workflows/ci.yml`)

```yaml
on:
  push:
    branches: [main, master, Master]
  pull_request:
    branches: [main, master, Master]
  schedule:
    - cron: '0 3 * * *'  # 03:00 UTC diario

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - run: sudo apt-get update && sudo apt-get install -y libasound2-dev
      - run: cargo build
      - run: cargo test --verbose
      - run: cargo build --release
      - run: ./target/release/cehalon-mate --smoke
      - run: ./target/release/cehalon-mate --qa --sync
  scheduled-qa:
    if: github.event_name == 'schedule'
    runs-on: ubuntu-latest
    steps: ... # mismo build-test pero QA gate duro
```

### Secrets Requeridos

Ninguno (CI usa solo recursos públicos: GitHub, WFCD raw, warframe.market, warframestat.us).

---

## 🧱 Estructura de Commits

### Convención (Conventional Commits)

```
feat: nueva funcionalidad
fix: corrección de bug
docs: documentación
refactor: refactor sin cambio funcional
test: tests
chore: mantenimiento (deps, config)
ci: CI/CD
```

### Ejemplos

```bash
git commit -m "feat(gui): add egui/eframe GUI with --gui flag"
git commit -m "fix(items): normalize drop probabilities to 0-100%"
git commit -m "docs(wiki): add Arquitectura, Estructura, Datos pages"
git commit -m "test(qa): add prefetch_intents_works test"
git commit -m "ci: add scheduled daily QA gate at 03:00 UTC"
```

---

## 📚 Recursos Útiles

| Enlace | Descripción |
|--------|-------------|
| [Rust Book](https://doc.rust-lang.org/book/) | Aprender Rust |
| [ratatui docs](https://ratatui.rs/) | TUI framework |
| [egui docs](https://docs.rs/egui/) | GUI immediate mode |
| [Ollama API](https://github.com/ollama/ollama/blob/main/docs/api.md) | API local LLM |
| [ureq docs](https://docs.rs/ureq/) | HTTP client bloqueante |
| [WFCD repo](https://github.com/WFCD/warframe-items) | Dataset items |
| [warframe.market API](https://warframe.market/api_docs) | Precios |
| [warframestat.us](https://api.warframestat.us) | Worldstate |

---

## 🐛 Known Issues / TODO

| Issue | Prioridad | Estado |
|-------|-----------|--------|
| ~~Fuente "JetBrains Mono" no encontrada en GUI~~ | Alta | **Resuelto** — fuentes del sistema cargadas desde disco con fallback a las embebidas en egui |
| `audio_volume` / `mute` no implementados | Media | Pendiente |
| Spinner "pensando" no emite `SpinnerTick` | Media | Pendiente |
| RAG (`buscar_guia`) stub | Baja | Fase 2 |
| Embeddings `nomic-embed-text` no usados | Baja | Fase 2 |
| Tests E2E requieren Ollama manual | Media | Documentado |

---

## 🤝 Contribuir

1. Fork → feature branch → PR
2. `cargo test` + `cargo check` + `cargo fmt` deben pasar
3. Commits convencionales
4. Actualizar docs/wiki si toca arquitectura/comandos
5. CI debe pasar (build + test + smoke + QA)

---

> Ver también: [Arquitectura](Arquitectura), [QA y Testing](QA-y-Testing), [Comandos](Comandos)