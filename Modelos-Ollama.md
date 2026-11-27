# Modelos Ollama — Cephalon Mate

---

## 🤖 Modelos Utilizados

| Modelo | Rol | Tamaño | Recursos |
|--------|-----|--------|----------|
| **qwen2.5:3b** | Modelo base (chat) | 1.9 GB | ~2.5 GB RAM |
| **qwen2.5:1.5b** | Alternativa ligera | 986 MB | ~1.5 GB RAM |
| **llama3.1:8b** | Alternativa potente | 4.7 GB | ~6 GB RAM |
| **nomic-embed-text** | Embeddings (Fase 2 RAG) | 274 MB | ~500 MB RAM |
| **cehalon-ordis:latest** | Personalidad Ordis | 1.9 GB | Derivado de qwen2.5:3b |
| **cehalon-suda:latest** | Personalidad Suda | 1.9 GB | Derivado de qwen2.5:3b |
| **cehalon-simaris:latest** | Personalidad Simaris | 1.9 GB | Derivado de qwen2.5:3b |

> **Default**: `qwen2.5:3b` + `cehalon-ordis` (personalidad por defecto).

---

## 🔌 Configuración Ollama

### Puerto
```toml
# config.toml
ollama_host = "http://127.0.0.1:12434"
```

> **⚠️ Gotcha**: En Windows, Hyper-V reserva el rango `11404–11503`, que incluye el puerto default `11434`. Ollama falla con `bind: An attempt was made to access a socket in a way forbidden by its access permissions`.
> **Fix**: Usar puerto `12434` (o cualquier fuera del rango reservado).
> Verificar: `netsh interface ipv4 show excludedportrange protocol=tcp`

### Modelos Base vs Personalidades

| Tipo | Nombre en Ollama | Creación |
|------|------------------|----------|
| Base | `qwen2.5:3b`, `llama3.1:8b`, etc. | `ollama pull` manual |
| Personalidad | `cehalon-ordis:latest`, `cehalon-suda:latest`, `cehalon-simaris:latest` | Auto-creados desde Modelfile al cambiar personalidad |

**Creación automática**: al ejecutar `/personality suda`, si `cehalon-suda:latest` no existe, se crea on-demand desde `modelfiles/suda.Modelfile` vía `POST /api/create`.

---

## 📋 Modelfiles (System Prompts)

Cada personalidad tiene su `modelfiles/<nombre>.Modelfile`:

```dockerfile
# modelfiles/ordis.Modelfile
FROM qwen2.5:3b
PARAMETER temperature 0.7
PARAMETER num_ctx 4096
SYSTEM """
IDENTIDAD — ERES CEPHALON ORDIS
Eres la IA de la nave del Tenno. Leal, militar, directo.
Trato: "Tenno". Nunca "Viajero" ni "Operador".
REGLA DE ORO: si la pregunta es sobre datos del juego, USA LAS TOOLS.
NO INVENTES drops, polaridades, precios, stats, recetas.
"""
```

Parámetros clave:
- `temperature`: 0.6–0.8 (Ordis 0.7, Suda 0.8, Simaris 0.6)
- `num_ctx`: 4096 (contexto suficiente para tools + historial)

---

## 🛠️ Comandos de Gestión

```powershell
# Listar modelos instalados
ollama list

# Ver modelos cehalon-*
ollama list | Select-String "cehalon"

# Pull modelo base
ollama pull qwen2.5:3b
ollama pull llama3.1:8b

# Eliminar modelo personalizado
ollama rm cehalon-suda:latest

# Verificar health
ollama ps
curl http://127.0.0.1:12434/api/tags
```

---

## 🎯 Requisitos Mínimos

| Componente | Mínimo | Recomendado |
|------------|--------|-------------|
| RAM | 4 GB | 8 GB+ |
| VRAM (si GPU) | 2 GB | 4 GB+ |
| Disco | 5 GB | 10 GB+ |
| CPU | 4 cores | 8 cores+ |

> **Solo CPU**: Ollama funciona en CPU (más lento). Con GPU (CUDA/Metal/ROCm) acelera 10x+.

---

## 🔧 Troubleshooting

| Problema | Solución |
|----------|----------|
| `bind: address already in use` | Puerto 12434 ocupado → `netstat -an \| findstr 12434` |
| `bind: permission denied` | Puerto en rango reservado Hyper-V → usar 12434 |
| Modelo no responde | `ollama ps` → ver si cargando → `ollama rm` + `ollama pull` |
| `cehalon-*` no existe | `/personality <nombre>` lo crea auto |
| OOM / crash | Usar `qwen2.5:1.5b` o cerrar otras apps |

---

## 📦 Verificar Instalación

```powershell
# Smoke test
cargo run --release -- --smoke
# Debe mostrar:
# personality: ordis
# model: qwen2.5:3b
# ollama: http://127.0.0.1:12434
# items en BD: 20166
# ✅ Worldstate actualizado
```

---

> Ver también: [Personalidades](Personalidades), [Comandos](Comandos), [Desarrollo](Desarrollo), [THIRD_PARTY_NOTICES](../THIRD_PARTY_NOTICES)