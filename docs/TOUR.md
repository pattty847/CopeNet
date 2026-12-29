# CopeNet tour

What is in the app, with screenshots. Setup is in the [README](../README.md); the full catalog is the [Feature Glossary](FEATURE-GLOSSARY.md).

## Data sources

CopeNet uses public and free sources:

| What | Source | Cost |
|---|---|---|
| Daily history, split-adjusted, cached locally | Yahoo Finance | Free |
| **Intraday bars from 1m to 4h** (1m reaches back 30 days, 5m 60 days, 1h two years) | Yahoo Finance | Free |
| Live quotes on the ticker you're viewing | Yahoo Finance stream | Free |
| 10-K/10-Q financials, 8-Ks, insider trades | SEC EDGAR | Free |
| Screeners across the whole US market | TradingView screener (delayed) | Free |
| Treasury yield curve | US Treasury | Free |
| Macro series | FRED | Free API key |
| Economic calendar | Trading Economics | Free API key |
| Your positions and fills (read-only) | Webull OpenAPI | Free with an account |

Indicators, drawings, alerts and charts have no limits, and all of it runs on your hardware.

## The cockpit

### Market workstation

The Market landing page is a sectioned workstation built around a daily read. The morning brief combines your watchlists, SEC filings and insider activity, sector rotation, accumulation signals and macro context. For each call it also states what would prove it wrong. An unattended sweep refreshes it at 9:45 ET every weekday.

![CopeNet Market workstation: the morning briefing](imgs/market-workstation.png)

### Ticker workspace

Every symbol opens a chart-first workspace:
- split-adjusted history and intraday intervals
- registry-driven indicators, a TradingView-style drawing toolkit with magnet snapping, and bar replay
- comparisons and formula symbols like `VOO/GLD` or `0.6*VOO + 0.4*TLT`
- your cost basis and fill markers from your own account

The financial explorer plots every SEC-reported line with a link to the filing it came from. Historical P/E uses the EPS that was public *on that date*, not a restated number that leaks the future.

![CopeNet ticker workspace](imgs/market-ticker-workspace.png)

### Screeners, scans and alerts

Screeners find names, scans collect their data, and alerts watch the result. Alerts use the exact indicator math the chart draws. They fire on completed candles and can send a chart image to your phone through Telegram, but only for rules you opted in.

## The AI analyst

### It sees what you see

The chart agent receives a frozen snapshot of the candles, indicators, quote and panels on your screen when you hit send. It reads your drawings as a table and draws levels and zones tied to its evidence. It can research an event on the web. You can open the exact context it saw and confirm it didn't make anything up. Account data stays out unless you opt in.

### It makes predictions and they get checked

- **The forward ledger.** Every call in the daily brief is logged before the outcome is known and scored later against what happened. You get a running track record, not a feed of confident guesses.
- **Chart forecasts.** Ask a model to forecast a chart. It commits to an entry, stop, targets and thesis, or declines. The setup is frozen and plotted, then tracked against real price as it arrives. You can run two models on the same chart and compare their records.

### It's a real agent, not a chat box

The analyst runs on a full agent harness: persistent sessions, real tools (files, shell, web, market data, memory) and explicit permissions. The same harness drives the **Agents** console, where Claude Code and Codex do general work: coding, research, and transcribing a podcast so you can discuss it.

- **Access is policy, not prose.** Each session runs as **Read-only**, **Ask**, or **Full Access**. Risky commands stop and wait for your approval. The model can't talk its way past the gate.
- **Every action leaves a receipt.** The thread shows each tool call in the order it happened, titled in the model's own words. Each call opens to its full output, arguments and policy decision.
- **The agent remembers what it changed.** A change ledger follows every edit across turns. If you touch a file in between, the agent is told the file changed on disk and must read it again.
- **Fleet rooms** give ChatGPT and Claude the same question. Each answers independently before either sees the other, then they critique each other.

![CopeNet Agents Console](imgs/copenet-agents-console.png)

### And you can see how it worked

Observability reconstructs any run from durable records: what the model saw, what it called, its reasoning provenance, and the raw trace. The Usage view shows only tokens the provider reported. Missing data shows as missing, never estimated, and there are no invented dollar figures.

![CopeNet Observability run inspector](imgs/copenet-observability-run-inspector.png)

![CopeNet Observability usage view](imgs/copenet-observability-usage.png)

Home ties it together: active sessions, the morning read, your watchlist, system health, and NASA's picture of the day.

![CopeNet Home Dashboard](imgs/copenet-home-dashboard.png)

The full catalog lives in the **[Feature Glossary](FEATURE-GLOSSARY.md)**.
