# Configuration

Settings, phone access, the command line, prompt files and troubleshooting. Setup is in the [README](../README.md) and [Startup](STARTUP.md).

## Settings

| Variable | Default | Purpose |
|---|---|---|
| `COPNET_HOST` | `127.0.0.1` | Bind address. `tailscale` binds to this machine's Tailscale IPv4. |
| `COPNET_PORT` | `17123` | HTTP / WebSocket port. |
| `COPNET_TOKEN` | `dev-token` (loopback only) | A private token is required beyond localhost. |
| `COPNET_ALLOWED_ORIGINS` | — | Extra browser origins allowed on `/ws` (comma-separated, with scheme). |
| `COPNET_DATA_DIR` | `~/.copenet/sessions` | Session and transcript storage. |
| `COPNET_MARKET_SENTINEL` | off on loopback | Scheduled market scans. On by default for Tailscale binds. |
| `FRED_API_KEY` | — | FRED macro series. |
| `TRADING_ECONOMICS_API_KEY` | — | Economic calendar in the morning brief. |
| `COPNET_TRACE` | off | `1` starts with Debug capture on (prompt text, tool bodies). Lifecycle traces are always written. |
| `COPNET_WHISPER_MODEL` | `turbo` | MLX Whisper model for transcription. |
| `COPNET_SENTINEL_URL` | `http://127.0.0.1:17100` | Loopback bridge to the Sentinel order-flow app's agent API. |

## Prompts are plain Markdown

Behavior comes from Markdown files you can open and edit:

- **Profiles** (`src/copenet/prompts/presets/profiles/`) set base behavior.
- **Access overlays** (`src/copenet/prompts/presets/task-modes/`) state what the run may do.
- **Personas** (`SOUL.md`, `IDENTITY.md`, `USER.md`) give each runtime an identity you can edit.

Choosing a personality never grants more permissions. Access is a separate setting.

## Troubleshooting

**Provider unavailable.** Check the provider panel on Home. It shows whether each provider is missing, signed out or ready. For Claude Code, `claude` must be on your `PATH` and logged in.

**A run did something strange.** Open it in Observability, or read the newest file in `~/.copenet/logs/runs/`. To capture prompt text and tool bodies, turn on **Debug capture** in the Observability header and run it again.

**SEC data missing in Market.** Run `./scripts/setup.sh --with-sec` again. You don't need a separate CopeTech-Edgar checkout.

**Port in use.** `COPNET_PORT=17124 uv run copenet`

## Use it from your phone

CopeNet is laid out for a phone screen and can be installed to your home screen. Serve it over your private Tailscale network:

```bash
# One-time: keep a random token in the gitignored host env file.
umask 077
printf 'COPNET_TOKEN="%s"\nCOPNET_PORT=17123\n' \
  "$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')" > .copenet.env

# Bind to this Mac's Tailscale address only.
COPNET_HOST=tailscale uv run --env-file .copenet.env copenet
```

Open the tailnet address on another device and enter the token once. Never put the token in a URL.

## Drive it from the terminal

```bash
uv run copenet chat send --session demo --provider openai-codex "What's the regime read this morning?"
```
