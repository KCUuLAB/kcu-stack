**English** · [Português (Portugal)](../proxmox.md)

# Organising a server with Proxmox

[Proxmox VE](https://www.proxmox.com) lets you put each service in its own container (LXC) or virtual machine: if one breaks, the others carry on, and each has its own copy.

```mermaid
flowchart LR
    subgraph pve["🧱 Proxmox VE (example)"]
        subgraph lxc["LXC containers"]
            a["🛡️ DNS and ads"]
            b["⚙️ Automations"]
            c["🔎 Private search"]
        end
        subgraph vm["Virtual machines"]
            d["🐳 Docker"]
            e["🏠 App store"]
        end
    end
```

## LXC or VM?

| | LXC | VM |
|---|---|---|
| Memory and disk | uses very little | reserves more |
| Start-up | seconds | like a PC |
| Kernel | shares the Proxmox one | has its own |
| Use it for | small, simple services | Docker with many apps, closed systems, Windows |

## Good first choices

| Service | What for |
|---|---|
| [Pi-hole](https://pi-hole.net) | Blocking ads on every device |
| [Homepage](https://gethomepage.dev) | One page with everything you have |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Knowing when something goes down |
| [n8n](https://n8n.io) | Automating tasks |
| [Portainer](https://www.portainer.io) | Managing Docker without the command line |
| [SearXNG](https://github.com/searxng/searxng) | Searching without tracking |
| [Umbrel](https://umbrel.com) | Installing home apps with one click |

Start with two or three. Add another only when the first ones work without you thinking about them.

## After installing

1. **Copies first.** Set up the [backup to another machine](../../homelab/backup-proxmox) before you store data you would miss, and test a restore.
2. **One note per service.** What it is for and how to build it again.
3. **Update with a copy made.** The guide to [moving to Debian 13](../../homelab/atualizar-debian13) shows how.
4. [ProxMenux](https://github.com/MacRimi/ProxMenux) gives you menus for the common tasks.

## Legal use

Media, game and download servers can be used legally or not. Use only content that is yours, bought or freely licensed: copyright law applies at home too.
