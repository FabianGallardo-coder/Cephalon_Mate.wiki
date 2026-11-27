# Créditos y Atribución — Cephalon Mate

---

## 🎮 Warframe y Digital Extremes

**Warframe®** y todos los contenidos relacionados son propiedad de **Digital Extremes Ltd.**

Este proyecto es un **fansite/proyecto comunitario no comercial**, no afiliado a Digital Extremes Ltd. ni a Warframe.

### Warframe Fansite Kit
- **Titular**: Digital Extremes Ltd.
- **Fuente oficial**: [Box Link DE](https://digitalextremesltd.app.box.com/s/vh2u41yhdlgp3girffucbynadoi33173)
- **Uso en este proyecto**:
  - **Audio**: Voces de Cephalon Ordis, Lotus (Suda/Simaris), efectos UI, alarmas
  - **Visuales**: Logos, sprites HUD, íconos items/warframes, key art, concept art
- **Licencia**: Warframe Fansite Kit — provisto por Digital Extremes para uso en fansites y proyectos comunitarios **no comerciales**
- **Restricciones**: No redistribuir assets como propios, no uso comercial, no modificar archivos de audio originales sin permiso

> **Nota**: El kit completo (~1.7 GB, 2.320 archivos) **NO se distribuye con este repositorio**. Cada usuario debe descargarlo desde la fuente oficial de Digital Extremes.

---

## 📊 Datos de Juego

### WFCD / warframe-items
- **Proyecto**: WFCD (Warframe Community Data)
- **Repositorio**: [WFCD/warframe-items](https://github.com/WFCD/warframe-items)
- **Descripción**: "All Warframe items from the official API"
- **Estrellas**: ⭐ 435+
- **Uso**: Base de datos completa (20.166 items) — warframes, mods, armas, componentes, drops, polaridades, stats, recetas
- **Método**: Descarga 26 categorías JSON desde `raw.githubusercontent.com/WFCD/warframe-items/master/data/json/<CAT>.json`
- **Atribución**: *"Datos de items provistos por WFCD (https://github.com/WFCD/warframe-items)"*

### WFCD warframe-worldstate-data
- **Repositorio**: [WFCD/warframe-worldstate-data](https://github.com/WFCD/warframe-worldstate-data)
- **Uso**: Metadatos worldstate (nombres, tipos de misiones, facciones)

---

## 💰 Precios — warframe.market

- **Servicio**: warframe.market
- **API**: `https://api.warframe.market/v1` + `v2/orders/item/{slug}`
- **Web**: https://warframe.market
- **Uso**: Precios de compra/venta en tiempo real (órdenes visibles de usuarios online/ingame)
- **Caché**: TTL 5 minutos en SQLite local
- **Atribución**: *"Precios provistos por warframe.market (https://warframe.market)"*

---

## 🌍 Worldstate — warframestat.us

- **Servicio**: warframestat.us
- **API**: `https://api.warframestat.us/pc/{fissures,alerts,sortie,invasions}`
- **Web**: https://warframestat.us
- **Uso**: Worldstate en vivo (fissuras, alertas, sorties, invasiones)
- **Frecuencia**: Refresh ~60s en background thread
- **Atribución**: *"Worldstate provisto por warframestat.us (https://api.warframestat.us)"*

---

## 🤖 IA Local — Ollama

- **Proyecto**: Ollama
- **Web**: https://ollama.com
- **Repositorio**: [ollama/ollama](https://github.com/ollama/ollama)
- **Licencia**: MIT License
- **Uso**: Inferencia local de modelos LLM (qwen2.5, llama3.1, nomic-embed-text, cehalon-ordis/suda/simaris)
- **Modelos base**: qwen2.5:3b, qwen2.5:1.5b, llama3.1:8b, nomic-embed-text
- **Personalidades**: cehalon-ordis/suda/simaris (derivados via Modelfile)

---

## 🦀 Dependencias Rust (crates.io)

Todas las dependencias listadas en `Cargo.toml` y `Cargo.lock` bajo sus respectivas licencias (principalmente MIT, Apache-2.0, BSD-3-Clause).

### Principales

| Crate | Versión | Licencia | Uso |
|-------|---------|----------|-----|
| `ratatui` | 0.30 | MIT | TUI framework |
| `crossterm` | 0.29 | MIT | Terminal manipulation |
| `egui` / `eframe` | 0.30 | MIT | GUI immediate mode |
| `ureq` | 3.5 | MIT/Apache-2.0 | HTTP client bloqueante |
| `rusqlite` | 0.43 | MIT | SQLite bindings |
| `rodio` | 0.19 | MIT | Audio playback |
| `serde` / `serde_json` | 1.0 | MIT/Apache-2.0 | Serialización |
| `chrono` | 0.4 | MIT/Apache-2.0 | Fechas/tiempo |
| `toml` | 1.2 | MIT | Config parsing |
| `urlencoding` | 2.1 | MIT | URL encoding |
| `crossbeam-channel` | 0.5 | MIT/Apache-2.0 | Canales MPSC/MPMC |
| `image` | 0.25 | MIT | Carga assets (png, jpeg, dds) |

> Ver `Cargo.lock` para lista completa con versiones exactas y árbol de dependencias.

---

## 🔤 Fuentes del Sistema

El tema visual usa las siguientes familias de fuentes del sistema (fallback automático):

| Familia | Uso | Fallback |
|---------|-----|----------|
| **JetBrains Mono** | Monospace (logs, código, BD) | Cascadia Code → Consolas → monospace |
| **Cascadia Code** | Monospace alternativo | Consolas → monospace |
| **Segoe UI** | Proporcional (UI general) | Inter → Roboto → sans-serif |
| **Inter** | Proporcional alternativo | Roboto → sans-serif |
| **Roboto** | Proporcional fallback | sans-serif |

> No se distribuyen fuentes; se usan las instaladas en el sistema del usuario.

---

## 📄 Licencia del Proyecto

**Cephalon Mate** se distribuye bajo **MIT License** — ver [LICENSE](../LICENSE).

```
MIT License

Copyright (c) 2026 Fabian Gallardo

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 📋 Archivo Formal

Ver **[THIRD_PARTY_NOTICES](../THIRD_PARTY_NOTICES)** en la raíz del repositorio para la versión completa y formal de esta atribución.

---

## 🙏 Agradecimientos Especiales

- **Digital Extremes** — Por crear Warframe y proveer el Fansite Kit oficial
- **Comunidad WFCD** — Por mantener la base de datos de items más completa y actualizada
- **warframe.market team** — Por la API de precios abierta y confiable
- **warframestat.us team** — Por el worldstate API estable y documentado
- **Ollama team** — Por hacer inferencia local accesible y simple
- **Comunidad Rust** — Por el ecosistema de crates excelente (ratatui, egui, ureq, rusqlite, rodio, etc.)
- **Comunidad Warframe** — Por la pasión, wikis, datamines y soporte continuo

---

> **Cephalon Mate** es un proyecto de fans, desarrollado por un Tenno para Tenno.
> **"We are Tenno. We are the warriors of light."** — Ordis