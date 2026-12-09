# O que mudou

Cada versão fica ligada ao episódio em que foi mostrada.

## Documentação em dia: 2026-12-09

- **Transcrição saiu do PC de jogos (06/12):** o servidor de voz e transcrição foi retirado; a transcrição passa a ser no PC de trabalho (WhisperX). Diagramas e tabelas de Máquinas, IA local e Automáticos corrigidos.
- **IA local:** no diagrama, o WhisperX do PC de trabalho passa a dizer o que faz para o KCU Estúdio: acerta os tempos de cada palavra das legendas. A transcrição em si é feita pelo faster-whisper.
- **Vigia de segurança no Mac mini:** junta os alertas e bloqueia sozinho os ataques web simples (CrowdSec), com o Qwen local a ler os alertas.
- **Painel dos PCs** no Proxmox, ao lado do n8n e da ponte.

## Mudança de casa: 2026-12-03

- O repositório passou da KCU Services para o **KCU Lab** ([github.com/KCUuLAB](https://github.com/KCUuLAB)), onde ficam as ferramentas grátis que aparecem nos vídeos. Os links antigos continuam a funcionar. Se já o tinhas clonado: `git remote set-url origin https://github.com/KCUuLAB/kcu-stack`.

## [Por lançar]: 2026-11-27

- **Documentação em dia (03/12):** discos SAS no PC de trabalho e a lição da temperatura e da cache de escrita; o "conselho" (Codex CLI e Gemini CLI a rever os planos do Claude); REA com Ghidra para engenharia reversa.
- **Firewall nos guests** (`homelab/firewall-guests`): um script para containers e VMs que liga a firewall do Proxmox com SSH só para quem administra, o resto da rede local como antes e o que vem de fora bloqueado. Guarda o `.fw` anterior, tem `--ensaio` e `--desfazer`, e um script para testar portas a partir de um container que não é admin.
- **Atualizar para o Debian 13** (`homelab/atualizar-debian13`): passa um container de bookworm para trixie com backup antes (e confirma que o Proxmox é 8.4 ou mais recente), repositórios externos incluídos, reinício e verificação no fim. O README tem o que verificar depois (SSH, Docker, pacotes retirados) e como desfazer.

## [ep00] Primeira versão pública: 2026-11-24

- Máquinas, Proxmox, IA local, apps do dia a dia e automáticos, tal como estão hoje.
- Pasta `homelab/` com dois modelos: a ponte Tailscale (nginx) e o backup semanal do Proxmox com aviso no Discord. No Proxmox entram a VM do Stremio, o MeTube e o RomM, com uma nota de uso legal.
