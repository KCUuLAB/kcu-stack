[English](en/automaticos.md) · **Português (Portugal)**

# Automatizar sem criar problemas

A regra: **se uma coisa se faz mais de duas vezes à mão, pode passar a ser automática, e tem de avisar quando falha.**

```mermaid
flowchart LR
    v["👀 Verificar"] -- "está bem" --> s["🤫 Silêncio"]
    v -- "falhou" --> t["🔁 Tentar de novo<br/>poucas vezes"]
    t -- "voltou" --> s
    t -- "não voltou" --> a["💬 Avisar uma vez"]
```

## Por onde começar

| Ideia | Porque vale a pena | Código |
|---|---|---|
| Cópias de segurança | É a única que não podes adiar | [backup do Proxmox](../homelab/backup-proxmox) |
| Saber que um serviço caiu | Descobres antes dos outros | [vigia-servicos](https://github.com/KCUuLAB/kcu-automaticos/tree/main/vigia-servicos) |
| Limpeza do Windows | Discos cheios dão erros estranhos | [manutencao](https://github.com/KCUuLAB/kcu-automaticos/tree/main/manutencao) |
| Temperaturas e discos | Um disco avisa antes de morrer | [sensores](https://github.com/KCUuLAB/kcu-automaticos/tree/main/sensores) |
| Responder a comentários | Poupa horas a quem faz vídeos | [fluxos do n8n](../n8n) |

## O que aprendemos

- **Ensaia primeiro.** Um modo que mostra o que faria, sem fazer, evita a maior parte dos sustos.
- **Poucas tentativas.** Um serviço reiniciado para sempre esconde o problema. Duas ou três, cada vez mais espaçadas, e depois avisa.
- **Só quando o PC está livre.** Vê se alguém o está a usar antes de mexeres nele.
- **Deixa registo.** Uma linha por corrida chega para perceberes o que aconteceu.
- **Não metas tudo à mesma hora**, e escolhe horas em que as máquinas de que precisas estão ligadas.
- **Evita a pasta de Arranque do Windows.** Com tarefas agendadas sabes o que corre, quando e se falhou.
