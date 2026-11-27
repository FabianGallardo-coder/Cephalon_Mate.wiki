# Fansite Kit Audio — Cephalon Mate

---

## 🎵 Catálogo del Warframe Fansite Kit

> **Fuente**: [Digital Extremes Box Link](https://digitalextremesltd.app.box.com/s/vh2u41yhdlgp3girffucbynadoi33173)
> **Licencia**: Uso fansite/comunidad no comercial — no redistribuir como propios, no uso comercial.

---

## 📁 Estructura del Kit

```
Warframe Fansite Kit/
├── Audio/
│   ├── NPCs/
│   │   ├── Ordis/           # 482 archivos totales
│   │   │   ├── Incoming Call 1.mp3
│   │   │   ├── Incoming Call 2.mp3
│   │   │   ├── Incoming Message 1.mp3
│   │   │   ├── Incoming Message 2.mp3
│   │   │   ├── Alarm (System in Need).mp3
│   │   │   ├── Alarm (Emergency).mp3
│   │   │   └── ...
│   │   └── Lotus/           # Compartida por Suda/Simaris
│   │       ├── Incoming Communication.mp3
│   │       ├── Message Waiting.mp3
│   │       ├── Message Received.mp3
│   │       ├── Message Arrived.mp3
│   │       ├── Transmission Received.mp3
│   │       ├── It Is Time Tenno.mp3
│   │       ├── Somethings Happening Tenno.mp3
│   │       └── ...
│   └── ...
├── Logos/                   # 29 archivos
├── Images/                  # 1,588 archivos
├── Key Art/                 # 141 archivos
├── Concept Art/             # 19 archivos
├── Content Creation/        # 54 archivos
└── Languages/               # 7 archivos
```

**Total**: ~2,320 archivos (~1.7 GB)

---

## 🎙️ Mapeo NPC → Evento → Archivo

| Cephalon | NPC Carpeta | Evento | Archivo |
|----------|-------------|--------|---------|
| **Ordis** | `Ordis/` | Mensaje entrante | `Incoming Call 1.mp3` |
| Ordis | `Ordis/` | Esperando respuesta | `Incoming Call 2.mp3` |
| Ordis | `Ordis/` | Tool ejecutada (datos) | `Incoming Message 2.mp3` |
| Ordis | `Ordis/` | Respuesta lista | `Incoming Message 1.mp3` |
| Ordis | `Ordis/` | Worldstate actualizado | `Incoming Call or Message.mp3` |
| Ordis | `Ordis/` | Fissura Steel Path (crítica) | `Alarm (System in Need).mp3` |
| Ordis | `Ordis/` | Alertas activas al refrescar | `Alarm (Emergency).mp3` |
| Ordis | `Ordis/` | Error | `Miscellaneous/CipherFail.mp3` |
| **Suda/Simaris** | `Lotus/` | Mensaje entrante | `Incoming Communication.mp3` |
| Suda/Simaris | `Lotus/` | Esperando respuesta | `Message Waiting.mp3` |
| Suda/Simaris | `Lotus/` | Tool ejecutada | `Message Received.mp3` |
| Suda/Simaris | `Lotus/` | Respuesta lista | `Message Arrived.mp3` |
| Suda/Simaris | `Lotus/` | Worldstate actualizado | `Transmission Received.mp3` |
| Suda/Simaris | `Lotus/` | Fissura Steel Path | `It Is Time Tenno.mp3` |
| Suda/Simaris | `Lotus/` | Alertas activas | `Somethings Happening Tenno.mp3` |
| Suda/Simaris | `Lotus/` | Error | `Miscellaneous/CipherFail.mp3` |

---

## 🔧 Implementación Técnica

### Resolución de Rutas (`src/audio.rs`)

```rust
pub fn audio_dir() -> PathBuf {
    // 1. Variable de entorno
    if let Ok(p) = std::env::var("CEPHALON_FANSITE_KIT") {
        return PathBuf::from(p).join("Audio");
    }
    // 2. Relativo al ejecutable
    let base = PathBuf::from("Warframe Fansite Kit");
    if base.exists() {
        return base.join("Audio");
    }
    // 3. Fallback hardcodeado (dev)
    PathBuf::from(r"C:\Users\Fabian\Desktop\_Proyectos\Cephalon_Mate\Warframe Fansite Kit\Audio")
}
```

### Thread de Audio (`src/audio.rs`)

```rust
// Canal mpsc desde event loop → audio thread
let (tx, rx) = mpsc::channel();

// Audio thread: precarga sonidos + loop de eventos
thread::spawn(move || {
    let (_stream, handle) = OutputStream::try_default()?;
    let sink = Sink::try_new(&handle)?;
    let sounds = Self::load_sounds(&kit_root); // HashMap<Evento, Vec<PathBuf>>
    
    loop {
        match rx.recv() {
            AudioEvent::CephalonMessage { personality } => play_random(&sounds, personality, "incoming"),
            AudioEvent::NpcMessage { npc, kind } => play_random(&sounds, npc, kind),
            AudioEvent::WorldstateUpdated { personality } => play_random(&sounds, personality, "worldstate"),
            AudioEvent::ToolExecuted { success } => play_random(&sounds, "tool_done"),
            AudioEvent::Error => play_random(&sounds, "error"),
            AudioEvent::CriticalAlert { personality } => play_random(&sounds, personality, "critical"),
            AudioEvent::Shutdown => break,
            _ => {}
        }
    }
});
```

### Eventos de Audio (`AudioEvent`)

```rust
pub enum AudioEvent {
    CephalonMessage { personality: Personality },
    NpcMessage { npc: Npc, kind: NpcMessageKind },
    WorldstateUpdated { personality: Personality },
    ToolExecuted { success: bool },
    Error,
    CriticalAlert { personality: Personality },
    SpinnerTick,          // TODO: implementar
    Shutdown,
}
```

---

## 🎮 Eventos y Mapeo en Código

### `src/main.rs` — Puntos de Emisión

```rust
// Usuario envía mensaje
audio_player.play(AudioEvent::CephalonMessage { personality });

// Tool completada
audio_player.play(AudioEvent::ToolExecuted { success: true });

// Worldstate refrescado
audio_player.play(AudioEvent::WorldstateUpdated { personality });

// Fissura Steel Path detectada
audio_player.play(AudioEvent::CriticalAlert { personality });

// Error de red/tool
audio_player.play(AudioEvent::Error);
```

### `src/audio.rs` — NpcMessageKind

```rust
pub enum NpcMessageKind {
    Waiting,    // "Esperando respuesta"
    Arrived,    // "Respuesta lista"
    Done,       // "Tool ejecutada"
}
```

---

## ⚙️ Configuración

### `config.toml`
```toml
audio_enabled = true
# audio_volume = 0.5    # TODO: implementar
# audio_mute = false    # TODO: implementar
```

### Variable de Entorno (Opcional)
```powershell
$env:CEPHALON_FANSITE_KIT = "C:\ruta\a\Warframe Fansite Kit"
```

---

## 📊 Estado Actual

| Feature | Estado |
|---------|--------|
| Thread audio no bloqueante | ✅ |
| Mapeo NPC/evento | ✅ |
| Precarga sonidos al inicio | ✅ |
| Fallback sin audio (sin device) | ✅ |
| Volumen configurable | ⏳ Pendiente (`audio_volume`) |
| Mute toggle (tecla M) | ⏳ Pendiente |
| Spinner "pensando" | ⏳ Pendiente (`SpinnerTick` existe pero no se emite) |

---

## 🔗 Archivos Relacionados

| Archivo | Descripción |
|---------|-------------|
| `src/audio.rs` | Thread audio, mapeo NPC/evento, precarga |
| `src/main.rs` | Emisión eventos (`audio_player.play(...)`) |
| `src/gui/mod.rs` | GUI: mismos eventos que TUI |
| `Warframe Fansite Kit/Audio/` | Assets origen (gitignored) |
| `modelfiles/*.Modelfile` | Personalidades (referencian NPCs) |

---

> Ver también: [Personalidades](Personalidades), [Arquitectura](Arquitectura), [THIRD_PARTY_NOTICES](../THIRD_PARTY_NOTICES)