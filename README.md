# CopeNet

![The CopeNet market page: the morning briefing, regime readout, pattern signals, tape, rates and sector rotation](docs/imgs/market-workstation.png)

A stock market terminal you run on your own machine, with a model-written daily brief. Each call in the brief is logged before the outcome is known and scored afterwards against what the market did. It uses free data sources and places no orders.

The model comes from a Claude or ChatGPT subscription you already have, or an Anthropic API key through Claude Code.

## Quickstart

You need Python 3.12+, [`uv`](https://docs.astral.sh/uv/), Node.js 20+, and a Claude or ChatGPT subscription.

```bash
git clone https://github.com/pattty847/CopeNet.git
cd CopeNet
./scripts/setup.sh --with-sec
uv run copenet
```

Open **http://127.0.0.1:17123**. Home walks you through connecting a provider. You only need one:

- **ChatGPT (Codex):** choose **Start OpenAI OAuth** on Home.
- **Claude (Claude Code):** install `claude` and run `claude auth login`. Claude Code also accepts an `ANTHROPIC_API_KEY`.

Charts, quotes and screeners work before you connect anything. `--with-sec` adds SEC filings, fundamentals and insider trades. Leave it off if you only want price data.

## What's in it

- **A market page** built around the morning brief: watchlists, SEC filings and insider activity, sector rotation and macro. Each call states what would prove it wrong.
- **A ticker workspace:** split-adjusted history, intraday bars from 1m to 4h, indicators, drawing tools, bar replay, and formula symbols like `VOO/GLD`.
- **Screeners, scans and alerts.** Alerts use the same indicator math the chart draws and fire on completed candles.
- **A chart agent** that receives a frozen snapshot of what is on your screen. You can open the exact context it saw.
- **A forward ledger.** Brief calls and chart forecasts are frozen when made and tracked against price as it arrives.
- **An agent console** for Claude Code and Codex with three access levels, Read-only, Ask and Full Access, and a record of every tool call with its arguments, output and policy decision.

The [tour](docs/TOUR.md) has screenshots of each and the list of data sources.

![The agent console: a session, its tool calls, and the inspector showing runtime, access level and tools](docs/imgs/copenet-agents-console.png)

## What it isn't

- **Not a hosted service.** It runs on your machine. Sessions, market data, traces and your account snapshot stay under `~/.copenet`. Reach it from your phone over your own Tailscale network.
- **Not a trading bot.** It researches, monitors, forecasts and keeps score. The broker connection is read-only, and no code path places an order.
- **Not a local-model runner.** CopeNet started local-only. Small models couldn't hold a multi-step tool workflow together, so it moved to frontier models in September 2026. Your data stays local; the reasoning does not.
- **Not a toolkit.** It's one app, not a framework for building your own agent pipelines.

## Docs

| Start here | Architecture | When something's wrong |
|---|---|---|
| [Tour](docs/TOUR.md) | [Architecture](docs/ARCHITECTURE.md) | [Tracing](docs/TRACING.md) |
| [Startup](docs/STARTUP.md) | [Session Continuity](docs/SESSION-CONTINUITY.md) | [Debugging](docs/DEBUGGING.md) |
| [Configuration](docs/CONFIGURATION.md) | [Capability Matrix](docs/CAPABILITY-MATRIX.md) | [Runbook](docs/RUNBOOK.md) |
| [Feature Glossary](docs/FEATURE-GLOSSARY.md) | [Event Contract](docs/EVENT-CONTRACT.md): `/ws` protocol | [Threat Model](docs/THREAT_MODEL.md) |
| [Testing](docs/TESTING.md) | [App API](docs/APP-API.md): `/api/v1` REST + SSE | |
| [Roadmap](docs/plans/ROADMAP.md) | [Target](docs/TARGET.md) | |

Contributors and coding agents: read [AGENTS.md](AGENTS.md) first.

---

*CopeNet is kept tidy by the Custodian, the append-only night-shift janitor. His badge says `ACCESS EVERYWHERE`. His patch says `DON'T WRITE. DELETE.` He's why nothing in your transcript gets rewritten.*
