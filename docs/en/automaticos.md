**English** · [Português (Portugal)](../automaticos.md)

# Automating without creating problems

The rule: **if you do something by hand more than twice, it can become automatic, and it must tell you when it fails.**

```mermaid
flowchart LR
    v["👀 Check"] -- "fine" --> s["🤫 Silence"]
    v -- "failed" --> t["🔁 Try again<br/>a few times"]
    t -- "back" --> s
    t -- "not back" --> a["💬 Warn once"]
```

## Where to start

| Idea | Why it is worth it | Code |
|---|---|---|
| Backups | The only one you cannot postpone | [Proxmox backup](../../homelab/backup-proxmox) |
| Knowing a service went down | You find out before anyone else | [vigia-servicos](https://github.com/KCUuLAB/kcu-automaticos/tree/main/vigia-servicos) |
| Windows clean-up | Full disks cause strange errors | [manutencao](https://github.com/KCUuLAB/kcu-automaticos/tree/main/manutencao) |
| Temperatures and disks | A disk gives signs before it dies | [sensores](https://github.com/KCUuLAB/kcu-automaticos/tree/main/sensores) |
| Replying to comments | Saves hours if you make videos | [n8n workflows](../../n8n) |

## What we learned

- **Rehearse first.** A mode that shows what it would do, without doing it, avoids most scares.
- **Few attempts.** A service restarted forever hides the problem. Two or three, further and further apart, then warn.
- **Only when the PC is free.** Check whether someone is using it before touching it.
- **Keep a record.** One line per run is enough to understand what happened.
- **Do not schedule everything at once**, and choose times when the machines you need are on.
- **Avoid the Windows Startup folder.** With scheduled tasks you know what runs, when, and whether it failed.
