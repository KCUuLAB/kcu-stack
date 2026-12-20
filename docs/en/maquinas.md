**English** · [Português (Portugal)](../maquinas.md)

# Choosing the machines

You do not need much to start. The rule that works: **each job goes to the machine that does it best and uses the least power.**

```mermaid
flowchart LR
    a["🧱 Mini PC<br/>services that stay on"]
    b["🎮 PC with a graphics card<br/>image, video, 3D and large models"]
    c["🍎 Low-power computer<br/>text AI"]
    a -. "grows into" .-> c -. "grows into" .-> b
```

## Where to start

| You have… | Start with | Enough for |
|---|---|---|
| An old PC | Debian with Docker | home page, ad blocking, automations |
| A mini PC with 16 to 32 GB of RAM | Proxmox VE | several services kept apart from each other |
| A PC with an 8 GB NVIDIA card | Ollama and Whisper captions | text, transcription and light image work |
| A PC with a 16 GB NVIDIA card | ComfyUI | image, editing, short video and 3D |
| An Apple Silicon Mac with 16 GB | Ollama | text all day on little power |

## Around the machines

| Part | What for |
|---|---|
| Gigabit switch | Wire everything. AI and copies are grateful. |
| Patch panel and short cables | Knowing which cable is which a year from now. |
| UPS | Time to shut down properly when the power fails. |
| SSD for what runs, HDD for what rests | Speed where it matters, cheap space where it does not. |

## Lessons we learned

- **Windows on an HDD does not work.** Slow starts and services failing while they wait for the disk. The system always goes on an SSD.
- **Keep AI and games on separate disks or partitions.** Models take hundreds of GB and fill the disk before you notice.
- **Server disks need air.** In a normal case they pass 50 °C while idle. A fan blowing on them drops that by more than 20 °C.
- **Check the write cache.** Some SAS disks ship with it off; turning it on can give over 40% on writes.
- **A single disk is a risk.** Copy to another machine from day one: see [Proxmox backup](../../homelab/backup-proxmox).
