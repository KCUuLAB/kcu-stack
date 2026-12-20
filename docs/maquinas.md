# Máquinas

São cinco máquinas, cada uma com um papel. A regra é simples: **o trabalho vai para a máquina que o faz melhor e gasta menos.**

```mermaid
flowchart TB
    subgraph sempre["🟢 Sempre ligadas (gastam pouco)"]
        mac["🍎 Mac mini · M4 · 16 GB<br/>IA de texto"]
        pve["🧱 Mini PC · Proxmox<br/>DNS, automações, página inicial, vigias"]
        sites["🌐 Portátil Sony<br/>os nossos sites"]
    end
    subgraph dia["💪 Os PCs grandes"]
        jogos["🎮 PC de jogos · RTX 4070 Ti SUPER 16 GB<br/>imagem, vídeo, 3D, código"]
        trab["💻 PC de trabalho · RTX 2060 SUPER 8 GB<br/>agentes, estúdio, transcrição, apps"]
    end

    trab -- "texto e resumos" --> mac
    trab -- "imagem, vídeo, 3D" --> jogos
    pve -- "vigia e acorda" --> trab
    pve -- "vigia" --> jogos
    pve -- "vigia" --> mac
    pve -. "backup semanal" .-> trab
    trab -- "envia as páginas" --> sites
```

| Máquina | Papel | CPU | GPU | RAM | Disco | Sistema |
|---|---|---|---|---|---|---|
| 🎮 PC de jogos | IA pesada (imagem, vídeo, 3D) e jogos | Ryzen 7 7800X3D (8 núcleos) | RTX 4070 Ti SUPER, 16 GB | 32 GB DDR5 | NVMe 1 TB + HDD USB 1 TB | Windows 11 Pro |
| 💻 PC de trabalho | Agentes, estúdio de vídeo, transcrição, apps de secretária | Ryzen 5 3600X | RTX 2060 SUPER, 8 GB | 32 GB DDR4 | NVMe 500 GB + HDD 2 TB + 2 × HDD SAS 4 TB | Windows 11 Pro |
| 🍎 Mac mini | IA de texto 24/7 | Apple M4 | integrada | 16 GB | SSD 256 GB | macOS |
| 🧱 Mini PC | Servidor Proxmox (homelab) | Ryzen 5 7430U (12 threads) | integrada | 32 GB | SSD 480 GB | Proxmox VE 9 |
| 🌐 Portátil Sony | Só serve os sites (nginx, atrás da Cloudflare) | Sony VAIO SVE1112M1EW, 11,6" | integrada | — | — | Linux |

## Porquê assim

- **PC de jogos = GPU grande.** Os 16 GB de VRAM aguentam modelos de imagem e vídeo que não cabem noutro lado. Quando não está a gerar nada, joga-se nele.
- **Mac mini = texto sempre ligado.** O M4 corre um modelo de 9B a uma velocidade decente e gasta muito pouco. Os agentes pedem-lhe texto a qualquer hora sem acordar os PCs grandes.
- **PC de trabalho = onde se trabalha.** Agentes de programação, o estúdio de vídeo e as apps que abrimos no telemóvel com o [KCU Window](https://github.com/KCUuLAB/kcu-window).
- **Mini PC = o que nunca pode desligar.** DNS, automações, página inicial, vigias e o agente principal. Gasta pouco e está ligado 24/7.

- **Portátil antigo = os sites.** Servir páginas pede pouco, por isso um portátil parado chega bem. Fica separado do resto: é a única máquina com algo público, e o que é público não se mistura com o que é nosso. Sai por um túnel da Cloudflare, sem portas abertas no router.

### À volta das máquinas

| Peça | Para quê |
|---|---|
| Switch TP-Link TL-SG116 (16 portas, Gigabit) | Liga tudo por cabo. |
| Patch panel Cat6 de 12 portas e cabos Cat6a curtos | Os cabos arrumados no rack. |
| UPS MasterPower, 650 VA | Mantém tudo ligado num corte de luz. |
| Ecrã tátil de 9" | Mostra o estado das máquinas. |
| Discos USB de 1 TB | Arquivo do que está parado. O que corre fica sempre no SSD. |

## Lições que aprendemos

- **Windows num HDD não dá.** Arranques lentos e serviços a morrer por esperarem pelo disco. O sistema vai sempre para SSD.
- **Separa IA de jogos em discos ou partições.** Os modelos ocupam centenas de GB e enchem o disco sem dares por isso.
- **Discos SAS de servidor precisam de ar.** Dois HDD SAS de 4 TB numa placa SAS chegaram aos 50 °C parados dentro da caixa. Com uma ventoinha a soprar para eles ficam nos 27 a 31 °C, mesmo a escrever. Vêm com a cache de escrita desligada de fábrica: ligá-la levou a escrita de 115 para 173 MB/s.
- **Um só SSD no servidor é um risco.** Faz backups para outra máquina desde o primeiro dia (ver [Automáticos](automaticos.md)).
