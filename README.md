# home-microserver-tablet

Turn an old Android tablet or phone into a light home Linux microserver.

Real project by Guilherme Rannow, Curitiba, Brazil: Galaxy Tab S9, Termux + Debian, fixed local IP, n8n automation, Hermes assistant, OpenCode, monitoring, Windows shortcuts. 100% free stack, hardware already owned.

## Architecture

```text
Android tablet (Galaxy Tab S9, on charger)
└── Termux
    └── Debian (proot)
        ├── n8n        — automation, runs 24h
        ├── Hermes     — personal assistant, pt-BR
        └── OpenCode   — heavy code work
Supervisor + boot scripts + 15-minute watcher keep everything up.
Windows PC reaches it over the local network with shortcuts.
```

## Stack

| Piece | What it does | Cost |
|---|---|---|
| Galaxy Tab S9 | The server itself, quiet on the charger | Already owned |
| Termux + Debian | Linux environment on Android | Free |
| n8n | Daily automation: tech/AI news collected, translated and summarized in pt-BR, sent by e-mail at 07:00 | Free, self-hosted |
| Hermes | Personal assistant in pt-BR, cloud model | Free tier |
| OpenCode | Programming agent for heavy code work | Free models |
| Supervisor + boot + watcher | Restarts services, survives reboots, checks every 15 minutes | Free |

## What it proves

- Linux administration on constrained hardware
- Automation that runs every day without babysitting
- Network setup: fixed local IP, service ports, Windows shortcuts
- Cost discipline: a working home server with zero monthly bill

## Rules learned the hard way

- Diagnose first, backup what works
- One checked copy-paste script, never loose guessed commands
- Verify the real user path before claiming fixed
- No local LLM on weak hardware, use cloud models
- Leave it quiet on the charger, no reboot test without need

## Honest limits

No GPU, not a cloud replacement, home network only unless Tailscale/VPN. Documented from real daily use, not an invented tutorial.

## License

MIT. Created by Guilherme Rannow, 2026.
