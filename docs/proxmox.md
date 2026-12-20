[English](en/proxmox.md) · **Português (Portugal)**

# Organizar um servidor com Proxmox

O [Proxmox VE](https://www.proxmox.com) deixa-te pôr cada serviço no seu container (LXC) ou máquina virtual: se um parte, os outros continuam, e cada um tem a sua cópia.

```mermaid
flowchart LR
    subgraph pve["🧱 Proxmox VE (exemplo)"]
        subgraph lxc["Containers LXC"]
            a["🛡️ DNS e anúncios"]
            b["⚙️ Automações"]
            c["🔎 Pesquisa privada"]
        end
        subgraph vm["Máquinas virtuais"]
            d["🐳 Docker"]
            e["🏠 Loja de apps"]
        end
    end
```

## LXC ou VM?

| | LXC | VM |
|---|---|---|
| Memória e disco | gasta muito pouco | reserva mais |
| Arranque | segundos | como um PC |
| Kernel | partilha o do Proxmox | tem o seu |
| Usa para | serviços pequenos e simples | Docker com muitas apps, sistemas fechados, Windows |

## Boas escolhas para começar

| Serviço | Para quê |
|---|---|
| [Pi-hole](https://pi-hole.net) | Bloquear anúncios em todos os aparelhos |
| [Homepage](https://gethomepage.dev) | Uma página com tudo o que tens |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Saber quando algo cai |
| [n8n](https://n8n.io) | Automatizar tarefas |
| [Portainer](https://www.portainer.io) | Gerir o Docker sem linha de comandos |
| [SearXNG](https://github.com/searxng/searxng) | Pesquisar sem rastreio |
| [Umbrel](https://umbrel.com) | Instalar apps de casa com um clique |

Começa com dois ou três. Junta outro só quando os primeiros já trabalham sem te lembrares deles.

## Depois de instalar

1. **Cópias primeiro.** Configura o [backup para outra máquina](../homelab/backup-proxmox) antes de meteres dados que te fazem falta, e testa um restauro.
2. **Uma nota por serviço.** Para que serve e como se volta a montar.
3. **Atualiza com cópia feita.** O guia para [passar para o Debian 13](../homelab/atualizar-debian13) mostra como.
4. [ProxMenux](https://github.com/MacRimi/ProxMenux) dá-te menus para as tarefas comuns.

## Uso legal

Servidores de média, de jogos e de descargas podem servir para coisas legais ou não. Usa só conteúdo teu, comprado ou com licença livre: as leis de direitos de autor aplicam-se em casa também.
