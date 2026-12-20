[English](en/maquinas.md) · **Português (Portugal)**

# Escolher as máquinas

Não precisas de muito para começar. A regra que funciona: **cada trabalho vai para a máquina que o faz melhor e gasta menos.**

```mermaid
flowchart LR
    a["🧱 Mini PC<br/>serviços sempre ligados"]
    b["🎮 PC com placa gráfica<br/>imagem, vídeo, 3D e modelos grandes"]
    c["🍎 Computador que gasta pouco<br/>IA de texto"]
    a -. "cresce para" .-> c -. "cresce para" .-> b
```

## Por onde começar

| Tens… | Começa por | Chega para |
|---|---|---|
| Um PC antigo | Debian com Docker | página inicial, bloqueio de anúncios, automações |
| Um mini PC com 16 a 32 GB de RAM | Proxmox VE | vários serviços separados uns dos outros |
| Um PC com placa NVIDIA de 8 GB | Ollama e legendas com Whisper | texto, transcrição e imagem leve |
| Um PC com placa NVIDIA de 16 GB | ComfyUI | imagem, edição, vídeo curto e 3D |
| Um Mac com Apple Silicon e 16 GB | Ollama | texto todo o dia a gastar pouco |

## À volta das máquinas

| Peça | Para quê |
|---|---|
| Switch Gigabit | Ligar tudo por cabo. A IA e as cópias agradecem. |
| Patch panel e cabos curtos | Saber que cabo é qual daqui a um ano. |
| UPS | Dar tempo para desligar bem quando falha a luz. |
| SSD para o que corre, HDD para o que está parado | Velocidade onde conta, espaço barato onde não conta. |

## Lições que aprendemos

- **Windows num HDD não dá.** Arranques lentos e serviços a falhar por esperarem pelo disco. O sistema vai sempre para SSD.
- **Separa a IA dos jogos em discos ou partições.** Os modelos ocupam centenas de GB e enchem o disco sem dares por isso.
- **Discos de servidor precisam de ar.** Dentro de uma caixa normal passam dos 50 °C parados. Uma ventoinha a soprar para eles baixa a temperatura mais de 20 °C.
- **Vê a cache de escrita.** Alguns discos SAS vêm com ela desligada; ligá-la pode dar mais de 40 % na escrita.
- **Um só disco é um risco.** Faz cópias para outra máquina desde o primeiro dia: ver [backup do Proxmox](../homelab/backup-proxmox).
