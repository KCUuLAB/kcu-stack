**English** · [Português (Portugal)](../discord.md)

# Alerts in a Discord channel

A **Discord channel** is a simple, free way to get your machines' alerts on your phone without installing anything else.

```mermaid
flowchart LR
    vigias["👀 Watchdogs and automations"] -- "webhook" --> canal["💬 Discord channel"]
    backups["💾 Backups"] -- "webhook" --> canal
    agente["🤖 Agent"] --> canal
    canal --> tu["📱 You, on your phone"]
```

## Rules we learned

- **Success makes no noise.** A script that runs well posts nothing (or only the result). Constant "all good" messages hide the ones that matter.
- **Warn only about what needs attention:** a service that went down, a disk filling up, a backup that failed, a power cut.
- **Webhooks and tokens never in the code.** Keep them in an environment variable or in a file outside the repository. Anyone with a webhook address can post in your channel.
- **One webhook per source.** If one leaks, you delete only that one.

## How to connect

1. In your channel: Channel settings → Integrations → **Webhooks** → New webhook. Copy the address.
2. Store it in an environment variable and use it in your scripts. The ones in [kcu-automaticos](https://github.com/KCUuLAB/kcu-automaticos) already read `KCU_DISCORD_WEBHOOK`:

   ```powershell
   [Environment]::SetEnvironmentVariable('KCU_DISCORD_WEBHOOK', 'https://discord.com/api/webhooks/...', 'User')
   ```
