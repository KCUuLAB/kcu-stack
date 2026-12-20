<div align="center"><a name="readme-top"></a>

<img src=".github/capa.png" alt="KCU Stack" width="100%">

# KCU Stack

**O nosso setup completo: máquinas, Proxmox, IA local, n8n e apps, com diagramas.**

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideias](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Verificar](https://github.com/KCUuLAB/kcu-stack/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-stack/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-stack/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Índice</kbd></summary>

- [Como tudo se liga](#como-tudo-se-liga)
- [O que está aqui](#o-que-está-aqui)
- [Princípios que seguimos](#princípios-que-seguimos)
- [O que fica de fora (de propósito)](#o-que-fica-de-fora-de-propósito)
- [Episódios](#episódios)
- [FAQ](#faq)
- [💬 Comunidade](#-comunidade)
- [Licença](#licença)

</details>

**O nosso setup completo, como ele está a funcionar hoje.** São cinco máquinas em casa, um servidor Proxmox com 11 serviços, IA local a correr sem nuvem e as apps que usamos todos os dias. Para cada peça dizemos *para que serve* e *porque escolhemos assim*.

> Isto não é um tutorial de "copia e cola". É um mapa: vê o que te faz sentido e adapta ao teu. Nos vídeos mostramos cada parte a ser usada, sem cortes.
>
> *Our full home setup: five machines, a Proxmox server, local AI and the apps we use every day, with the reasons behind each choice. (In Portuguese.)*

![A nossa página inicial](img/homepage.png)

*A página inicial do homelab, onde tudo começa. Tapámos o widget do tempo, que diz onde vivemos.*

## Como tudo se liga

```mermaid
flowchart LR
    tel["📱 Telemóvel / portátil<br/>(em casa ou fora)"]
    vpn{{"🔐 Rede privada<br/>Tailscale"}}
    jogos["🎮 PC de jogos<br/>IA pesada: imagem, vídeo, 3D"]
    trab["💻 PC de trabalho<br/>agentes, estúdio, apps"]
    mac["🍎 Mac mini<br/>IA de texto, sempre ligado"]
    pve["🧱 Mini PC Proxmox<br/>homelab 24/7"]
    sites["🌐 Portátil Sony<br/>serve os nossos sites"]
    visitas["🌍 Quem visita os sites"]

    tel --> vpn
    vpn --> pve
    vpn --> trab
    vpn --> mac
    pve -- "ponte: um só endereço<br/>para tudo" --> jogos
    pve --> trab
    trab -- "pede texto" --> mac
    trab -- "pede imagem/vídeo" --> jogos
    pve -- "backup semanal" --> trab
    trab -- "envia as páginas" --> sites
    visitas -- "pela Cloudflare,<br/>por túnel de saída" --> sites
```

**A ideia central:** não há portas abertas no router. Só os sites são públicos, e passam pela Cloudflare, por um túnel que sai de casa. O resto passa por uma rede privada (Tailscale), e um pequeno servidor no Proxmox faz de "porta de entrada" única para os serviços de casa. Do telemóvel, abrimos uma página inicial e chegamos a tudo.

## O que está aqui

| Parte | O que tem |
|---|---|
| [Máquinas](docs/maquinas.md) | As 5 máquinas, o hardware de cada uma e porque cada coisa corre onde corre. |
| [Proxmox](docs/proxmox.md) | Cada container e VM do servidor de casa, e o papel de cada um. |
| [IA local](docs/ia.md) | Os modelos que usamos, em que máquina, e as definições que funcionam bem em 8 GB e em 16 GB de VRAM. |
| [Apps do dia a dia](docs/apps.md) | Obsidian, Voice Studio, FreeBuff, a homepage, KCU Window, PIGGY + LifeOS… |
| [Automáticos](docs/automaticos.md) | O que corre sozinho: limpar RAM, manutenção, vigias, backups, relatórios. O código está no [kcu-automaticos](https://github.com/KCUuLAB/kcu-automaticos). |
| [Canal do Discord](docs/discord.md) | Onde os alertas, os backups e o agente nos avisam. |
| [Tema da homepage](tema-homepage) | O `custom.css` da nossa página inicial, pronto a usar. |
| [Fluxos do n8n](n8n) | Respostas automáticas a comentários: Instagram (comentário → DM com o link) e YouTube. |
| [Homelab](homelab) | Modelos prontos a adaptar: a [ponte Tailscale](homelab/ponte-tailscale) (um só endereço para todos os serviços de casa), o [backup semanal do Proxmox](homelab/backup-proxmox) com aviso no Discord e a [atualização para o Debian 13](homelab/atualizar-debian13) com backup antes. |

## Princípios que seguimos

1. **Local primeiro.** Se dá para correr em casa, corre em casa. A nuvem fica para o que não cabe.
2. **Cada máquina com um papel.** A GPU grande faz imagem e vídeo, o Mac faz texto 24/7 a gastar pouco, o Proxmox guarda os serviços que nunca podem desligar, e um portátil antigo só serve os sites.
3. **Nenhuma porta aberta.** Rede privada para entrar. Os sites, que são públicos, vivem numa máquina à parte e saem por túnel.
4. **Tudo se vigia sozinho.** Se algo cai, volta a arrancar e avisa no Discord.
5. **Nada corre ao calhas.** Cada tarefa tem hora, só mexe quando o PC está livre e deixa registo do que fez.

## O que fica de fora (de propósito)

- **Endereços, nomes de rede, portas e chaves.** Nenhum setup público deve ter isso, e o teu também não.
- **O hardening do servidor passo a passo.** Está no [Playbook de Proteção](https://whop.com/kcu-services/kcu-playbook-protecao/) e na [Checklist de Segurança](https://whop.com/kcu-services/kcu-checklist-seguranca-servidor/).
- **As listas do Pi-hole** que bloqueiam apostas e pornografia estão no [Pi-hole anti-apostas](https://whop.com/kcu-services/kcu-pihole-anti-apostas/).

Queres isto montado no teu sem perder fins de semana? Temos a [Assistência KCU](https://whop.com/kcu-services/kcu-assistencia/).

<div align="right">

[![][voltar]](#readme-top)

</div>

## Episódios

| Ep. | Vídeo | Estado do stack | O que mudou |
|---|---|---|---|
| 00 | *em breve* | [ep00](../../tree/ep00) | Primeira versão pública |

O que mudou em cada versão está no [CHANGELOG](CHANGELOG.md).

## FAQ

**Preciso de 5 máquinas?**
Não. Começa com uma. Um mini PC com Proxmox já te dá a homepage, o Pi-hole e as automações. Junta IA quando tiveres uma GPU.

**Porquê Tailscale e não abrir portas?**
Porque uma porta aberta é encontrada por bots em minutos. Com uma rede privada, só os teus aparelhos chegam aos serviços.

**Quanto gasta isto de luz?**
O mini PC, o Mac e o portátil gastam pouco e estão sempre ligados. Os dois PCs grandes são os que mais gastam. Se não precisas deles à noite, o [desligar-noite](https://github.com/KCUuLAB/kcu-automaticos/tree/main/desligar-noite) desliga-os sem cortar o trabalho a ninguém.

**Posso pedir para mostrarem uma parte em vídeo?**
Sim, é para isso que servem as [Discussions](https://github.com/orgs/KCUuLAB/discussions/categories/ideas).

## 💬 Comunidade

| | |
|---|---|
| 💬 **[Discord do KCU Estúdio](https://discord.gg/PB48nVT9Ze)** | Conversa, tira dúvidas e pede ajuda privada por ticket. |
| 💡 **[Ideias no GitHub](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)** | Propõe melhorias: as boas entram, com o teu nome. |
| ▶️ **[KCU Lab no YouTube](https://www.youtube.com/@KCUuLab)** | Vídeos completos, do início ao fim, sem cortes. |

## Licença

[PolyForm Noncommercial 1.0.0](LICENSE): podes usar e adaptar à vontade para uso pessoal. Para vender ou usar num negócio, fala connosco no Instagram [@kcuu.lab](https://www.instagram.com/kcuu.lab).

**Marca e imagens:** o nome KCU, os logótipos e as imagens dos produtos são do KCU Lab, com todos os direitos reservados. A licença cobre só o código e a documentação. Ver [MARCA.md](MARCA.md).

<div align="right">

[![][voltar]](#readme-top)

</div>

[voltar]: https://img.shields.io/badge/VOLTAR_AO_TOPO-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-comunidade-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[loja]: https://img.shields.io/badge/Loja-Whop-FA4616?style=flat-square&labelColor=black
[loja-link]: https://whop.com/kcu-services/
[licenca]: https://img.shields.io/badge/licença-PolyForm_NC_1.0-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCUuLAB/kcu-stack?style=flat-square&labelColor=black&color=E2B04A&label=atualizado
