# QA y Testing — Cephalon Mate

---

## 🧪 Suite de QA de Datos (`--qa`)

### Ejecución

```powershell
# Solo QA (usa BD actual)
cargo run --release -- --qa

# QA + sync WFCD previo
cargo run --release -- --qa --sync
```

### 27 Checks (v1.0.0)

| Categoría | Checks | Descripción |
|-----------|--------|-------------|
| **BD** | 1 | `bd:poblada` — 20,166 items en BD |
| **Cobertura** | 1 | `datos:cobertura_drops` — 23.8% items con drops |
| **Warframes** | 8 | `warframe:info` — 8 warframes: polaridades, stats, 4 habilidades |
| **Mods** | 7 | `mod:drops` — fuentes drop + polaridad + compatibles |
| **Resumen Mods** | 1 | `mod:resumen` — 5 OK, 2 WARN (sin drops en WFCD) |
| **Compatibles** | 1 | `warframe:mods_compatibles` — Rhino → 9 mods por polaridad |
| **Búsqueda** | 1 | `busqueda:difusa` — 'soma' → 5 resultados |
| **donde_encontrar** | 1 | `salida:donde_encontrar` — 548 chars Serration |
| **Parseo drops** | 1 | `datos:parseo_drops` — ejemplo real parseado |
| **Integridad upstream** | 1 | `sync:integridad_upstream` — 15 items vs upstream = 0 diffs |
| **Probabilidades** | 1 | `datos:probabilidades` — 11,210 en rango 0–100% |
| **Item desconocido** | 1 | `datos:item_desconocido` — marca items ausentes |
| **Prefetch intención** | 1 | `prefetch:intencion` — drop mod, mods warframe, multi-item, control negativo |

**Total**: 27 checks · 0 fallidos · 2 WARN (mods sin drops en WFCD)

---

## ⚡ WARN Esperados

| Check | Item | Motivo |
|-------|------|--------|
| `mod:drops` | Galvanized Chamber | Sin fuentes de drop en WFCD upstream |
| `mod:drops` | Primed Cryo Rounds | Sin fuentes de drop en WFCD upstream |

> Estos WARN reflejan limitaciones del dataset WFCD, no bugs de la app.

---

## 🎯 QA End-to-End (`scripts/qa_ollama.ps1`)

### Ejecución

```powershell
# Default (cehalon-ordis)
pwsh scripts/qa_ollama.ps1

# Con modelo específico
pwsh scripts/qa_ollama.ps1 -Modelo cehalon-suda:latest
pwsh scripts/qa_ollama.ps1 -Modelo qwen2.5:3b
```

### 5 Preguntas de Validación

| # | Pregunta | Tipo Check | Esperado |
|---|----------|------------|----------|
| 1 | "¿Dónde dropea Serration?" | `esperar` | 2+ fuentes con % (ej. Charger 33%) |
| 2 | "¿Cuánto vale Soma Prime?" | `esperar` | Precio + "fuente: warframe.market" |
| 3 | "¿Qué mods van en Nova?" | `esperar` | Polaridad + lista mods compatibles |
| 4 | "Hornet Prime materiales" | `opcional` | "ITEM NO CATALOGADO" (no inventa) |
| 5 | "Hola Tenno ¿qué tal?" | `prohibido` | No tools, charla normal |

### Semántica de Checks

| Tipo | Significado |
|------|-------------|
| `esperar` | Texto DEBE aparecer (dato verificado) |
| `opcional` | Puede aparecer o no (tolerancia varianza 3B) |
| `prohibido` | NO debe aparecer (anti-alucinación) |

**Resultado**: 5/5 ✅ (también con Suda) — verificado 3 ejecuciones seguidas sin fallos.

### Estabilidad del E2E

Para que el resultado no dependa de la varianza del modelo (3B), la app apoya la
citación en dos frentes:

| Mecanismo | Efecto |
|-----------|--------|
| `options.temperature = 0.2` solo cuando el mensaje lleva `[DATOS VERIFICADOS]` | Nombres completos (`Accelerated Blast`, nunca `Accel Blst`) y ningún `%` inventado. En charla normal se mantiene la temperatura del Modelfile (0.6–0.8). |
| `[REGLAS DE RESPUESTA]` idénticas en TUI, `--ask` y GUI | "Copia los nombres COMO ESTÁN, sin abreviar" y "no asignes ninguna probabilidad que no aparezca literalmente en los datos". |

Antes de aplicarlo, 1 de cada 4 ejecuciones fallaba por nombres recortados o
probabilidades fabricadas. El contrato está cubierto por los tests
`brain::chat::tests::request_carries_temperature_when_set` y
`request_omits_options_when_none`.

---

## 🧪 Unit Tests (`cargo test`)

### 57 Tests Pasados

| Módulo | Tests | Cobertura |
|--------|-------|-----------|
| `brain::items` | 12 | DB init, schema, search, drops, polaridades, pricing |
| `brain::tools` | 6 | Tool defs, execute, call_label, worldstate cache |
| `brain::client` | 1 | Health check unreachable |
| `config` | 3 | Load defaults, parse existing, partial |
| `ui` | 5 | Render layout, narrow, resize, header adaptive |
| `logo` | 3 | ASCII, HUD line, header |
| `intent` | 8 | Detect, unknown_items, asks_game_data, prefetch |
| `qa` | 3 | WFCD backoff, messages, tool_args escaping |
| `tests` (integration) | 3 | WFCD backoff, messages, tool args |

**Total**: 57 passed, 6 ignored (requieren red/BD poblada)

### Tests Ignorados (requieren setup)

| Test | Requiere |
|------|----------|
| `brain::items::tests::search_items_works` | BD poblada |
| `brain::items::tests::sync_wfcd_works` | Red + WFCD |
| `brain::client::tests::chat_e2e_hola` | Ollama corriendo |
| `brain::client::tests::chat_stream_e2e_hola` | Ollama corriendo |
| `brain::client::tests::tool_loop_e2e_worldstate` | Ollama + BD |
| `brain::intent::tests::prefetch_intents_works` | BD poblada |

---

## 🏗️ CI Pipeline (`.github/workflows/ci.yml`)

### Jobs

| Job | Steps | Gate |
|-----|-------|------|
| `build-test` | checkout → rust-toolchain → cache → deps (libasound2) → `cargo build` → `cargo test --verbose` → `cargo build --release` → smoke test → QA datos | **Hard** (falla = PR bloqueado) |
| `scheduled` (03:00 UTC) | Mismo `build-test` + QA datos **gate duro** | **Hard** (diario) |

### Smoke Test

```bash
./target/release/cehalon-mate --smoke
# Verifica: "Worldstate actualizado" en output
```

### QA Datos en CI

```bash
./target/release/cehalon-mate --qa --sync | tee qa.log
grep -q "RESULTADO QA: ✅ PASS" qa.log
```

> En push/PR: `continue-on-error: true` (informativo, no bloquea por red)
> En scheduled (03:00 UTC): **gate duro** (detecta cambios upstream WFCD)

---

## 🧪 QA Manual

### Checklist Pre-Release

- [ ] `cargo test` → 57 passed
- [ ] `cargo run --release -- --smoke` → ✅
- [ ] `cargo run --release -- --qa` → 27 PASS
- [ ] `cargo run --release -- --qa --sync` → 27 PASS
- [ ] `pwsh scripts/qa_ollama.ps1` → 5/5
- [ ] `pwsh scripts/qa_ollama.ps1 -Modelo cehalon-suda:latest` → 5/5
- [ ] `cargo run --release --features gui -- --gui` → compila y arranca
- [ ] `cargo run --release -- --ask "test"` → responde con prefetch

### Debug Commands

```powershell
# Verbose test output
cargo test -- --nocapture

# Solo test específico
cargo test brain::items::tests::warframe_item_parses_stats_abilities_and_polarities

# QA con logs
cargo run --release -- --qa --sync 2>&1 | Tee-Object qa_debug.log
```

---

## 📊 Métricas de Calidad (v1.0.0)

| Métrica | Valor |
|---------|-------|
| Tests unitarios | 57 passed |
| QA datos checks | 27/27 PASS |
| QA E2E (Ollama) | 5/5 |
| Cobertura drops | 23.8% (4,808/20,166) |
| Warframes completos | 8/8 |
| Mods con drops | 5/7 (2 WARN upstream) |
| Probabilidades rango | 11,210 en 0–100% |
| Integridad upstream | 0 diffs (15 items sample) |
| Items desconocidos | Manejo correcto (no inventa) |

---

## 🔗 Scripts Relacionados

| Script | Propósito |
|--------|-----------|
| `scripts/qa_ollama.ps1` | QA E2E con 5 preguntas + semántica esperar/opcional/prohibido |
| `.github/workflows/ci.yml` | CI pipeline (build, test, smoke, QA, scheduled) |
| `src/qa.rs` | 27 checks implementados |

---

> Ver también: [Comandos](Comandos), [Arquitectura](Arquitectura), [Desarrollo](Desarrollo)