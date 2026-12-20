<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU Stack" width="100%">

# KCU Stack

**Our complete setup: machines, Proxmox, local AI, n8n and apps, with diagrams.**

**English** · [Português (Portugal)](README.pt-PT.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideas](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Check](https://github.com/KCUuLAB/kcu-stack/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-stack/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-stack/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Contents</kbd></summary>

- [How it all connects](#how-it-all-connects)
- [What is here](#what-is-here)
- [Principles we follow](#principles-we-follow)
- [What is left out (on purpose)](#what-is-left-out-on-purpose)
- [Episodes](#episodes)
- [FAQ](#faq)
- [💬 Community](#-community)
- [Licence](#licence)

</details>

**Our complete setup, as it is running today.** It is five machines at home, a Proxmox server with 11 services, local AI running without the cloud, and the apps we use every day. For each piece we say *what it is for* and *why we chose it this way*.

> This is not a "copy and paste" tutorial. It is a map: see what makes sense to you and adapt it to your own setup. In the videos we show each part being used, with no cuts.

![Our home page](img/homepage.png)

*The homelab home page, where everything starts. We covered the weather widget, because it shows where we live.*

## How it all connects

```mermaid
flowchart LR
    tel["📱 Phone / laptop<br/>(at home or away)"]
    vpn{{"🔐 Private network<br/>Tailscale"}}
    jogos["🎮 Gaming PC<br/>heavy AI: image, video, 3D"]
    trab["💻 Work PC<br/>agents, studio, apps"]
    mac["🍎 Mac mini<br/>text AI, always on"]
    pve["🧱 Proxmox mini PC<br/>homelab 24/7"]
    sites["🌐 Sony laptop<br/>serves our sites"]
    visitas["🌍 People visiting the sites"]

    tel --> vpn
    vpn --> pve
    vpn --> trab
    vpn --> mac
    pve -- "bridge: a single address<br/>for everything" --> jogos
    pve --> trab
    trab -- "asks for text" --> mac
    trab -- "asks for image/video" --> jogos
    pve -- "weekly backup" --> trab
    trab -- "sends the pages" --> sites
    visitas -- "through Cloudflare,<br/>by outbound tunnel" --> sites
```

**The core idea:** there are no open ports on the router. Only the sites are public, and they go through Cloudflare, by a tunnel that leaves from home. Everything else goes through a private network (Tailscale), and a small server on Proxmox acts as the single "front door" for the home services. From the phone, we open one home page and reach everything.

## What is here

| Part | What it has |
|---|---|
| [Machines](docs/maquinas.md) | The 5 machines, the hardware of each one and why each thing runs where it runs. |
| [Proxmox](docs/proxmox.md) | Each container and VM on the home server, and the role of each one. |
| [Local AI](docs/ia.md) | The models we use, on which machine, and the settings that work well on 8 GB and on 16 GB of VRAM. |
| [Everyday apps](docs/apps.md) | Obsidian, Voice Studio, FreeBuff, the homepage, KCU Window, PIGGY + LifeOS… |
| [Automatics](docs/automaticos.md) | What runs by itself: clearing RAM, maintenance, watchdogs, backups, reports. The code is in [kcu-automaticos](https://github.com/KCUuLAB/kcu-automaticos). |
| [Discord channel](docs/discord.md) | Where the alerts, the backups and the agent notify us. |
| [Homepage theme](tema-homepage) | The `custom.css` of our home page, ready to use. |
| [n8n flows](n8n) | Automatic replies to comments: Instagram (comment → DM with the link) and YouTube. |
| [Homelab](homelab) | Templates ready to adapt: the [Tailscale bridge](homelab/ponte-tailscale) (a single address for all the home services), the [weekly Proxmox backup](homelab/backup-proxmox) with a Discord notice and the [upgrade to Debian 13](homelab/atualizar-debian13) with a backup first. |

## Principles we follow

1. **Local first.** If it can run at home, it runs at home. The cloud is for what does not fit.
2. **Each machine has a role.** The big GPU does image and video, the Mac does text 24/7 using little power, Proxmox holds the services that can never go off, and an old laptop only serves the sites.
3. **No open ports.** A private network to get in. The sites, which are public, live on a separate machine and go out through a tunnel.
4. **Everything watches itself.** If something goes down, it starts again and tells us on Discord.
5. **Nothing runs at random.** Each task has a time, only acts when the PC is free and leaves a record of what it did.

## What is left out (on purpose)

- **Addresses, network names, ports and keys.** No public setup should have these, and yours should not either.
- **Server hardening, step by step.** It is in the [Protection Playbook](https://whop.com/kcu-services/kcu-playbook-protecao/) and in the [Security Checklist](https://whop.com/kcu-services/kcu-checklist-seguranca-servidor/).
- **The Pi-hole lists** that block gambling and pornography are in [Pi-hole anti-gambling](https://whop.com/kcu-services/kcu-pihole-anti-apostas/).

Do you want this set up on your own system without losing weekends? We have [Assistência KCU](https://whop.com/kcu-services/kcu-assistencia/).

<div align="right">

[![][voltar]](#readme-top)

</div>

## Episodes

| Ep. | Video | Stack state | What changed |
|---|---|---|---|
| 00 | *coming soon* | [ep00](../../tree/ep00) | First public version |

What changed in each version is in the [CHANGELOG](CHANGELOG.md).

## FAQ

**Do I need 5 machines?**
No. Start with one. A mini PC with Proxmox already gives you the homepage, Pi-hole and the automations. Add AI when you have a GPU.

**Why Tailscale and not open ports?**
Because bots find an open port within minutes. With a private network, only your own devices reach the services.

**How much power does this use?**
The mini PC, the Mac and the laptop use little and are always on. The two big PCs use the most. If you do not need them at night, [desligar-noite](https://github.com/KCUuLAB/kcu-automaticos/tree/main/desligar-noite) turns them off without interrupting anyone's work.

**Can I ask you to show a part on video?**
Yes, that is what the [Discussions](https://github.com/orgs/KCUuLAB/discussions/categories/ideas) are for.

## 💬 Community

| | |
|---|---|
| 💬 **[KCU Estúdio Discord](https://discord.gg/PB48nVT9Ze)** | Chat, ask questions and get private help by ticket. |
| 💡 **[Ideas on GitHub](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)** | Suggest improvements: the good ones go in, with your name. |
| ▶️ **[KCU Lab on YouTube](https://www.youtube.com/@KCUuLab)** | Full videos, from start to finish, with no cuts. |

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE): you can use and adapt this freely for personal use. To sell it or use it in a business, talk to us on Instagram [@kcuu.lab](https://www.instagram.com/kcuu.lab).

**Brand and images:** the KCU name, the logos and the product images belong to KCU Lab, all rights reserved. The licence covers only the code and the documentation. See [MARCA.md](MARCA.md).

<div align="right">

[![][voltar]](#readme-top)

</div>

[voltar]: https://img.shields.io/badge/VOLTAR_AO_TOPO-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-community-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[loja]: https://img.shields.io/badge/Loja-Whop-FA4616?style=flat-square&labelColor=black
[loja-link]: https://whop.com/kcu-services/
[licenca]: https://img.shields.io/badge/licence-PolyForm_NC_1.0-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCUuLAB/kcu-stack?style=flat-square&labelColor=black&color=E2B04A&label=updated
