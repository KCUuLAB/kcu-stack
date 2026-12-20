**English** · [Português (Portugal)](../ia.md)

# Local AI

If it can run at home, your data does not leave and there is no bill at the end of the month. The cloud is for what does not fit.

```mermaid
flowchart LR
    q["What do you want to do?"] --> t["Text and summaries"] --> t1["Ollama + an 8 to 12B model"]
    q --> l["Captions and transcription"] --> l1["Whisper"]
    q --> i["Image, video and 3D"] --> i1["ComfyUI"]
    q --> c["Coding"] --> c1["Coding agent + local or cloud model"]
```

## First it has to fit on the card

A 27B model that does not fit in the card's memory is slower than a 12B one that does. We measured these, to give you an idea:

| Memory | What runs well | Approximate speed |
|---|---|---|
| 8 GB of VRAM | Whisper large-v3-turbo, text models up to 8B | 20 min of audio in under half a minute |
| 16 GB of VRAM | Gemma 4 12B (QAT), Z-Image Turbo, Qwen-Image-Edit, Wan 2.2 14B (fp8) | ~60 tokens/s; 3 to 4 s per image |
| Mac M4 with 16 GB | Qwen 3.5 9B | ~17 tokens/s |

## Text settings that matter

| Setting | Value | Why |
|---|---|---|
| Context | 32k | Long documents and chats without filling the memory |
| Keep-alive | 30 min | The model is not loading and unloading all the time |
| Thinking | off for simple tasks | Much faster answers |
| System instruction | fixed language | Without it, small models swap European Portuguese for Brazilian |

A model ready to answer in European Portuguese is in [kcu-ia-local](https://github.com/KCUuLAB/kcu-ia-local).

## Image, video and audio with [ComfyUI](https://github.com/comfyanonymous/ComfyUI)

| Task | Model |
|---|---|
| Image | Z-Image Turbo (int8) |
| Edit and keep the character | Qwen-Image-Edit 2511 + 4-step LoRA |
| Image to video | Wan 2.2 I2V 14B (fp8) + lightx2v |
| Music | ACE-Step |
| Image to 3D | TRELLIS.2 |
| Upscale and smooth | SeedVR2, RealESRGAN, FILM |

## Before you use it in paid work

Each model has its own licence and some do not allow commercial use. Always check the official page.
