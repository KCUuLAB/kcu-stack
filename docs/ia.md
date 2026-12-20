[English](en/ia.md) · **Português (Portugal)**

# IA local

Se dá para correr em casa, os dados não saem e não há conta ao fim do mês. A nuvem fica para o que não cabe.

```mermaid
flowchart LR
    q["O que queres fazer?"] --> t["Texto e resumos"] --> t1["Ollama + modelo de 8 a 12B"]
    q --> l["Legendas e transcrição"] --> l1["Whisper"]
    q --> i["Imagem, vídeo e 3D"] --> i1["ComfyUI"]
    q --> c["Programar"] --> c1["Agente de código + modelo local ou na nuvem"]
```

## Primeiro tem de caber na placa

Um modelo de 27B que não cabe na memória da placa é mais lento do que um de 12B que cabe. Valores medidos por nós, para teres uma ideia:

| Memória | O que corre bem | Velocidade aproximada |
|---|---|---|
| 8 GB de VRAM | Whisper large-v3-turbo, modelos de texto até 8B | 20 min de áudio em menos de meio minuto |
| 16 GB de VRAM | Gemma 4 12B (QAT), Z-Image Turbo, Qwen-Image-Edit, Wan 2.2 14B (fp8) | ~60 tokens/s; 3 a 4 s por imagem |
| Mac M4 com 16 GB | Qwen 3.5 9B | ~17 tokens/s |

## Definições que fazem diferença no texto

| Definição | Valor | Porquê |
|---|---|---|
| Contexto | 32k | Documentos e conversas longas sem encher a memória |
| Keep-alive | 30 min | O modelo não anda sempre a carregar e a descarregar |
| «Pensamento» (thinking) | desligado nas tarefas simples | Responde muito mais depressa |
| Instrução de sistema | língua fixa | Sem isto, os modelos pequenos trocam o português de Portugal pelo do Brasil |

O modelo pronto a responder em português de Portugal está no [kcu-ia-local](https://github.com/KCUuLAB/kcu-ia-local).

## Imagem, vídeo e áudio com [ComfyUI](https://github.com/comfyanonymous/ComfyUI)

| Tarefa | Modelo |
|---|---|
| Imagem | Z-Image Turbo (int8) |
| Editar mantendo a personagem | Qwen-Image-Edit 2511 + LoRA de 4 passos |
| Imagem para vídeo | Wan 2.2 I2V 14B (fp8) + lightx2v |
| Música | ACE-Step |
| Imagem para 3D | TRELLIS.2 |
| Aumentar e suavizar | SeedVR2, RealESRGAN, FILM |

## Antes de usares num trabalho pago

Cada modelo tem a sua licença e algumas não deixam uso comercial. Confirma sempre na página oficial.
