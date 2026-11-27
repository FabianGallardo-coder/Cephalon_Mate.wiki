# Datos y Repositorios — Cephalon Mate

---

## 📡 Fuentes de Datos

| Fuente | URL | Uso | Frecuencia |
|--------|-----|-----|------------|
| **Worldstate** | `https://api.warframestat.us/pc/{fissures,alerts,sortie,invasions}` | Alertas, fissuras, invasiones, sorties | ~60s (configurable) |
| **warframe.market** | `https://api.warframe.market/v1/items` + `/v2/orders/item/{slug}` | Precios venta/compra | TTL ~5 min por item |
| **WFCD warframe-items** | `https://raw.githubusercontent.com/WFCD/warframe-items/master/data/json/<CAT>.json` (26 categorías) | Items completos: crafting, stats, drops, polaridades | Sync manual (`/sync`) o arranque |
| **WFCD warframe-worldstate-data** | GitHub WFCD | Metadatos worldstate (nombres, tipos) | Semanal |

---

## 🗂️ Categorías WFCD (26)

```
Arcanes, Arch-Gun, Arch-Melee, Archwing, Components, Enemy, Fish, Gear, Glyphs,
Honoria, Melee, Misc, Mods, Node, Pets, Primary, Quests, Railjack, Relics,
Resources, Secondary, SentinelWeapons, Sentinels, Sigils, Skins, Warframes
```

> **Nota**: Upstream WFCD **ya no publica** `items.json` agregado en releases. La app descarga por categoría (26 archivos JSON) desde `raw.githubusercontent.com/.../data/json/<Categoría>.json`. Fallback al agregado si existe.

---

## 📊 Repositorios Referenciados

| Repo | Stars | Descripción |
|------|-------|-------------|
| [WFCD/warframe-items](https://github.com/WFCD/warframe-items) | ⭐ 435+ | "All Warframe items from the official API" |
| [WFCD/warframe-worldstate-data](https://github.com/WFCD/warframe-worldstate-data) | — | Metadatos worldstate |

---

## 🗄️ Esquema SQLite (`data/cehalon_items.db`)

### Tabla `items` (23 columnas)

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `unique_name` | TEXT PK | Clave WFCD (ej. `/Lotus/Powersuits/Rhino`) |
| `name` | TEXT | Nombre legible (ej. "Rhino") |
| `description` | TEXT | Descripción del item |
| `type` | TEXT | Tipo WFCD (ej. "Warframe") |
| `category` | TEXT | Categoría (ej. "Warframes") |
| `subcategory` | TEXT | Subcategoría |
| `rarity` | TEXT | Rareza (Common, Uncommon, Rare, Legendary) |
| `polarity` | TEXT | CSV polaridades (ej. "vazarin,vazarin") |
| `mastery_req` | INTEGER | Mastery rank requerido |
| `tradable` | INTEGER | 0/1 |
| `image_name` | TEXT | Nombre archivo imagen |
| `build_price` | INTEGER | Costo créditos |
| `build_quantity` | INTEGER | Cantidad por build |
| `build_time` | INTEGER | Tiempo build (segundos) |
| `ingredients` | TEXT | JSON array (receta) |
| `components` | TEXT | JSON array (set parts) |
| `wikia_url` | TEXT | URL wiki oficial |
| `drops` | TEXT | JSON array fuentes drop |
| `polarities` | TEXT | JSON array polaridades |
| `stats` | TEXT | JSON object (stats numéricas) |
| `abilities` | TEXT | JSON array (warframes) |
| `passive` | TEXT | Pasiva (warframes) |
| `market_cost` | TEXT | Costo market (plat) |
| `updated_at` | DATETIME | Auto timestamp |

### Tabla `prices` (warframe.market cache)

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `item_slug` | TEXT PK | Slug market (ej. "rhino_prime_set") |
| `item_name` | TEXT | Nombre legible |
| `sell_min/max/avg` | INTEGER | Órdenes venta (plat) |
| `buy_max/min/avg` | INTEGER | Órdenes compra (plat) |
| `volume_24h` | INTEGER | Volumen trades 24h |
| `updated_at` | TEXT | ISO 8601 |
| `expires_at` | TEXT | ISO 8601 (TTL ~5 min) |

---

## 🔄 Flujo de Sincronización

### WFCD Sync (`/sync` o arranque)

```
1. Intenta JSON agregado (release latest) — usualmente 404
2. Descarga 26 categorías en paralelo desde raw.githubusercontent.com
3. Parse JSON → Vec<WfcdItem>
3. Upsert en SQLite (INSERT ... ON CONFLICT DO UPDATE)
4. Commit transacción
5. Reporta: "✅ X nuevos, Y actualizados"
```

**Back-off exponencial**: 250ms, 500ms, 1s, 2s, 4s (máx 5 intentos)

---

### Warframe.market Prices

```
consultar_precio("rhino_prime_set")
    │
    ├─ 1. Lee caché SQLite (TTL 5 min)
    │   └─ Hit → retorna inmediato
    └─ Miss → fetch API
        │
        ├─ GET /v2/orders/item/rhino_prime_set
        ├─ Filtra: visible + (online | ingame)
        ├─ Calcula: sell_min/max/avg, buy_max/min/avg, volume_24h
        ├─ Upsert en tabla prices (TTL 5 min)
        └─ Retorna PriceCache formateado
```

---

## 🎯 Normalización de Drops

WFCD `chance` viene como fracción (0.0–1.0 o 0–100). La app normaliza a **0–100%**.

```rust
// Ejemplo: chance = 0.33 → 33%
let pct = (chance * 100.0).round() as u16;
```

**Bug histórico corregido**: valores como `860%` → normalización correcta.

---

## 📈 Stats Principales (actual)

| Métrica | Valor |
|---------|-------|
| Items en BD | 20,166 |
| Cobertura drops | 23.8% (4,808 items) |
| Warframes completos | 8/8 (polaridades, stats, 4 habilidades) |
| Mods con drops | 5/7 (2 WARN sin drops en WFCD) |
| Probabilidades | 11,210 en rango 0–100% |
| Integridad upstream | 0 diferencias (15 items sample) |

---

## 🔗 Atribución Requerida

| Fuente | Atribución |
|--------|------------|
| **WFCD** | "Datos de items provistos por WFCD (https://github.com/WFCD/warframe-items)" |
| **warframe.market** | "Precios provistos por warframe.market (https://warframe.market)" |
| **warframestat.us** | "Worldstate provisto por warframestat.us (https://api.warframestat.us)" |
| **Digital Extremes** | Assets Warframe Fansite Kit — uso fansite/comunidad no comercial |

> Ver [THIRD_PARTY_NOTICES](../THIRD_PARTY_NOTICES) para detalles completos.

---

> Ver también: [Arquitectura](Arquitectura), [Estructura del Repo](Estructura-del-Repo), [Personalidades](Personalidades)