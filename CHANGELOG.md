# O que mudou

Cada versão fica ligada ao episódio em que foi mostrada.

## A quinta máquina: 2026-12-20

- **Os PCs já não se desligam à 01:00:** há trabalho a correr de noite. O reinício das 05:00 também saiu. Horas dos automáticos corrigidas.
- **O agente principal** passou para um container do Proxmox, para estar sempre ligado.
- **Conselho:** o Gemini passou a correr pelo Antigravity CLI.
- **Faltava o portátil Sony que serve os nossos sites.** Entra em Máquinas e nos diagramas, com o porquê de estar separado do resto.
- **«Nada exposto» ficou mais certo:** os sites são públicos, e passam pela Cloudflare por um túnel de saída. Não há portas abertas no router.
- O que está à volta das máquinas: switch, patch panel, UPS, ecrã e disco portátil.

## Ligação à montra do KCU Estúdio: 2026-12-14

- Em Apps, a ligação do KCU Estúdio aponta para a montra no KCU Lab.

## Documentação em dia: 2026-12-13

- **Agentes:** o Hermes passou de um assistente só para uma equipa de agentes com coordenador, com Hermes próprios no Mac mini e no container do LifeOS. Usa modelos por subscrição, já não o Qwen do Mac.
- **Backups:** a VM do Stremio saiu do backup semanal.
- **Arranque:** o gateway dos agentes no PC de jogos arranca pela pasta de Arranque.

## Documentação em dia: 2026-12-09

- **Transcrição saiu do PC de jogos (06/12):** o servidor de voz e transcrição foi retirado; a transcrição passa a ser no PC de trabalho (WhisperX). Diagramas e tabelas de Máquinas, IA local e Automáticos corrigidos.
- **IA local:** no diagrama, o WhisperX do PC de trabalho passa a dizer o que faz para o KCU Estúdio: acerta os tempos de cada palavra das legendas. A transcrição em si é feita pelo faster-whisper.
- **Painel dos PCs** no Proxmox, ao lado do n8n e da ponte.

## Mudança de casa: 2026-12-03

- O repositório passou da KCU Services para o **KCU Lab** ([github.com/KCUuLAB](https://github.com/KCUuLAB)), onde ficam as ferramentas grátis que aparecem nos vídeos. Os links antigos continuam a funcionar. Se já o tinhas clonado: `git remote set-url origin https://github.com/KCUuLAB/kcu-stack`.

## [Por lançar]: 2026-11-27

- **Documentação em dia (03/12):** discos SAS no PC de trabalho e a lição da temperatura e da cache de escrita; o "conselho" (Codex CLI e Gemini CLI a rever os planos do Claude); REA com Ghidra para engenharia reversa.
- **Atualizar para o Debian 13** (`homelab/atualizar-debian13`): passa um container de bookworm para trixie com backup antes (e confirma que o Proxmox é 8.4 ou mais recente), repositórios externos incluídos, reinício e verificação no fim. O README tem o que verificar depois (SSH, Docker, pacotes retirados) e como desfazer.

## [ep00] Primeira versão pública: 2026-11-24

- Máquinas, Proxmox, IA local, apps do dia a dia e automáticos, tal como estão hoje.
- Pasta `homelab/` com dois modelos: a ponte Tailscale (nginx) e o backup semanal do Proxmox com aviso no Discord. No Proxmox entram a VM do Stremio, o MeTube e o RomM, com uma nota de uso legal.
