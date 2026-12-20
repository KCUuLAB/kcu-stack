<div align="center"><a name="readme-top"></a>

<img src=".github/capa.png" alt="KCU Stack" width="100%">

# KCU Stack

**Monta o teu próprio homelab com IA local, passo a passo.**

[English](README.md) · **Português (Portugal)**

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideias](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Verificar](https://github.com/KCUuLAB/kcu-stack/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-stack/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-stack/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Índice</kbd></summary>

- [Para quem é](#para-quem-é)
- [O que está aqui](#o-que-está-aqui)
- [Começar em três passos](#começar-em-três-passos)
- [Princípios](#princípios)
- [FAQ](#faq)
- [💬 Comunidade](#-comunidade)
- [Licença](#licença)

</details>

**Um guia para montares o teu próprio servidor de casa com IA local.** Que máquinas escolher, o que instalar primeiro, que modelos cabem na tua placa e modelos de configuração prontos a adaptar.

> Os diagramas e os exemplos são representativos. Servem para tu montares o teu, não descrevem a nossa instalação.

## Para quem é

Para quem tem um PC parado, um mini PC ou uma placa gráfica e quer tirar mais partido deles. Não precisas de ser informático, mas vais copiar comandos para um terminal. Começas com uma máquina e dois serviços.

## O que está aqui

| Parte | O que tem |
|---|---|
| [Escolher as máquinas](docs/maquinas.md) | O que cada tipo de computador faz bem e por onde começar. |
| [Proxmox](docs/proxmox.md) | Como separar os serviços, LXC ou VM, e boas primeiras escolhas. |
| [IA local](docs/ia.md) | O que corre bem em 8 GB, em 16 GB e num Mac, com as definições que fazem diferença. |
| [Apps que recomendamos](docs/apps.md) | Uma lista curta, com o site oficial de cada uma. |
| [Automatizar](docs/automaticos.md) | Por onde começar e o que evitar. O código está no [kcu-automaticos](https://github.com/KCUuLAB/kcu-automaticos). |
| [Avisos no Discord](docs/discord.md) | Receber só o que precisa de atenção. |
| [Tema da homepage](tema-homepage) | Um `custom.css` de vidro escuro para o gethomepage. |
| [Fluxos do n8n](n8n) | Respostas automáticas a comentários no Instagram e no YouTube. |
| [Modelos prontos](homelab) | [Um só endereço para vários serviços](homelab/ponte-tailscale), [backup semanal do Proxmox](homelab/backup-proxmox) e [atualização para o Debian 13](homelab/atualizar-debian13). |

## Começar em três passos

1. **[Escolhe uma máquina](docs/maquinas.md)** que já tenhas. Um PC antigo chega.
2. **[Instala dois serviços](docs/proxmox.md):** uma página inicial e um bloqueador de anúncios. Vês o resultado no primeiro dia.
3. **[Faz uma cópia de segurança](homelab/backup-proxmox) e testa-a.** Só depois juntas mais coisas.

## Princípios

1. **Local primeiro.** Se dá para correr em casa, corre em casa.
2. **Cada máquina com um papel.** Gastas menos e percebes melhor o que falhou.
3. **Nada exposto sem necessidade.** Usa uma rede privada para chegares às tuas coisas.
4. **Avisos só quando importam.** O silêncio quer dizer que está tudo bem.
5. **Cópias testadas.** Uma cópia que nunca foi restaurada é só uma esperança.

Queres ajuda para montar o teu? Os guias passo a passo e a assistência estão na [KCU Services](https://github.com/KCUServices).

## FAQ

**Preciso de muitas máquinas?**
Não. Uma chega para a página inicial, o bloqueio de anúncios e as automações. Junta IA quando tiveres uma placa gráfica.

**Quanto gasta de luz?**
Um mini PC ou um Mac mini ligado o dia todo gasta pouco. Um PC com placa gráfica gasta muito mais: liga-o quando precisas.

**Porquê uma rede privada em vez de abrir portas?**
Porque só os teus aparelhos chegam aos teus serviços, e não tens de mexer no router.

**Posso pedir um tema?**
Sim, nas [Discussions](https://github.com/orgs/KCUuLAB/discussions/categories/ideas).

O que mudou está no [CHANGELOG](CHANGELOG.md).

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
