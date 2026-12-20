<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU Stack" width="100%">

# KCU Stack

**Build your own homelab with local AI, step by step.**

**English** · [Português (Portugal)](README.pt-PT.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideas](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Check](https://github.com/KCUuLAB/kcu-stack/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-stack/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-stack/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Contents</kbd></summary>

- [Who it is for](#who-it-is-for)
- [What is in here](#what-is-in-here)
- [Start in three steps](#start-in-three-steps)
- [Principles](#principles)
- [FAQ](#faq)
- [💬 Community](#-community)
- [Licence](#licence)

</details>

**A guide to building your own home server with local AI.** Which machines to choose, what to install first, which models fit on your card, and configuration templates ready to adapt.

> The diagrams and examples are representative. They are here so you can build yours; they do not describe our installation.

## Who it is for

Anyone with a spare PC, a mini PC or a graphics card who wants more out of them. You do not need to work in IT, but you will copy commands into a terminal. You start with one machine and two services.

## What is in here

| Part | What it has |
|---|---|
| [Choosing the machines](docs/en/maquinas.md) | What each kind of computer does well and where to start. |
| [Proxmox](docs/en/proxmox.md) | Keeping services apart, LXC or VM, and good first choices. |
| [Local AI](docs/en/ia.md) | What runs well on 8 GB, on 16 GB and on a Mac, with the settings that matter. |
| [Apps we recommend](docs/en/apps.md) | A short list, with each official site. |
| [Automating](docs/en/automaticos.md) | Where to start and what to avoid. The code is in [kcu-automaticos](https://github.com/KCUuLAB/kcu-automaticos). |
| [Alerts on Discord](docs/en/discord.md) | Getting only what needs attention. |
| [Homepage theme](tema-homepage) | A dark glass `custom.css` for gethomepage (in Portuguese). |
| [n8n workflows](n8n) | Automatic replies to comments on Instagram and YouTube (in Portuguese). |
| [Ready-made templates](homelab) | [One address for several services](homelab/ponte-tailscale), [weekly Proxmox backup](homelab/backup-proxmox) and [moving to Debian 13](homelab/atualizar-debian13) (in Portuguese). |

## Start in three steps

1. **[Choose a machine](docs/en/maquinas.md)** you already have. An old PC is enough.
2. **[Install two services](docs/en/proxmox.md):** a home page and an ad blocker. You see the result on day one.
3. **[Make a backup](homelab/backup-proxmox) and test it.** Only then add more.

## Principles

1. **Local first.** If it can run at home, it runs at home.
2. **Each machine has one role.** You use less power and understand better what failed.
3. **Nothing exposed without need.** Use a private network to reach your things.
4. **Alerts only when they matter.** Silence means everything is fine.
5. **Tested copies.** A backup that was never restored is only a hope.

Want help building yours? The step-by-step guides and the assistance are at [KCU Services](https://github.com/KCUServices).

## FAQ

**Do I need many machines?**
No. One is enough for the home page, ad blocking and automations. Add AI when you have a graphics card.

**How much power does it use?**
A mini PC or a Mac mini running all day uses little. A PC with a graphics card uses much more: turn it on when you need it.

**Why a private network instead of opening ports?**
Because only your devices can reach your services, and you do not have to touch the router.

**Can I ask for a topic?**
Yes, in [Discussions](https://github.com/orgs/KCUuLAB/discussions/categories/ideas).

What changed is in the [CHANGELOG](CHANGELOG.md).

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

[voltar]: https://img.shields.io/badge/BACK_TO_TOP-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-community-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[loja]: https://img.shields.io/badge/Store-Whop-FA4616?style=flat-square&labelColor=black
[loja-link]: https://whop.com/kcu-services/
[licenca]: https://img.shields.io/badge/licence-PolyForm_NC_1.0-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCUuLAB/kcu-stack?style=flat-square&labelColor=black&color=E2B04A&label=updated
