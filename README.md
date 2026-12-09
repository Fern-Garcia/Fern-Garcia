# Fernando Garcia — Quantitative Trading, Market Microstructure & Serverless Automation

Quantitative researcher and algorithmic systems developer focused on **intraday orderflow modeling, out-of-sample walk-forward validation, and sub-5ms serverless market infrastructure**.

### Core Engineering Principles
- **Zero Look-Ahead Bias:** Structural Volume Profile (`POC`, `VAH/VAL`, `HVN`) and liquidity sweeps computed strictly on closed historical windows (`[t - N, t - 1]`).
- **Strict Walk-Forward Discipline:** Chronological `60%` In-Sample / `40%` Out-of-Sample splits with explicit commission and spread slippage penalties (`-0.04R`).
- **Edge-First Architecture:** Ultra-lightweight `O(1)` tick-proxy approximations and stateless serverless execution (`< 5 ms` CPU) running 24/5 without dedicated infrastructure.

---

### Tech Stack
- **Quant & Data Engineering:** Python, NumPy, Vectorized Signal Research, Walk-Forward Optimization
- **Charting & Execution Research:** Pine Script v6, MQL5, Market Microstructure (`CVD`, Liquidity Sweeps, Gamma/Dealer Hedging Proxies)
- **Cloud & APIs:** JavaScript (ES Modules), Cloudflare Workers, Cron Triggers, REST Market Data (`Alpaca IEX`, `OANDA`, `Biquote MT5`), Telegram Bot API

---

### Featured Repositories

| Project | Domain | Key Highlight | Link |
| :--- | :--- | :--- | :--- |
| **`orderflow-walkforward-lab`** | Python · Quant Research | Zero-look-ahead 60d `5m` Walk-Forward engine across 7 indices/equities/commodities (`PF OOS` up to `2.80`) | [Explore Repo](https://github.com/Fern-Garcia/orderflow-walkforward-lab) |
| **`pine-orderflow-microstructure`** | Pine Script v6 | Real-time Rolling Volume Profile, `CVD` exhaustion, Gamma regime & mobile HUD running under strict free-tier compute limits | [Explore Repo](https://github.com/Fern-Garcia/pine-orderflow-microstructure) |
| **`serverless-market-alerts`** | Cloudflare Workers · JS | Dependency-free edge worker (`< 5 ms` CPU) streaming 6-asset `5m` real-time orderflow alerts with `±pts` execution levels to Telegram | [Explore Repo](https://github.com/Fern-Garcia/serverless-market-alerts) |

### HyperFrames Video Systems (`9:16` Automation)

| Project | Domain | Key Highlight | Link |
| :--- | :--- | :--- | :--- |
| **`hyperframes-vertical-studio`** | Studio Suite · CLI | Unified `9:16` HyperFrames orchestrator, cross-platform installer, studio ruleset, compliance framework & skill pack | [Explore Repo](https://github.com/Fern-Garcia/hyperframes-vertical-studio) |
| **`editorial-kinetic-video-engine`** | JS Engine · Python QA | Dark/Paper kinetic engine, phonetic presenter lip-sync, NumPy procedural SFX bank & Chromium layout audit | [Explore Repo](https://github.com/Fern-Garcia/editorial-kinetic-video-engine) |
| **`hyperframes-codex-storytelling`** | HyperFrames · Storytelling | Illuminated 3-scene manuscript composition template + `RV1909`/Public-Domain verifier, audio & caption prep | [Explore Repo](https://github.com/Fern-Garcia/hyperframes-codex-storytelling) |

---

### Commercial Licensing & Inquiries
All repositories listed above are released under the **PolyForm Noncommercial License 1.0.0** (free for personal, educational, and technical evaluation use). For commercial licensing, custom systems, or consulting inquiries, contact **[@Fern-Garcia](https://github.com/Fern-Garcia)** by opening an issue in the corresponding repository.

---

### Disclaimer & Limitation of Liability
- **Not Financial Advice:** All software, indicators, backtests, and documentation across these repositories are provided strictly for **quantitative research, educational, and technical portfolio evaluation purposes only**. Nothing herein constitutes financial, investment, legal, or trading advice, nor a recommendation or solicitation to buy or sell any financial instrument.
- **Trading Risk & Zero Liability:** Trading equities, ETFs, futures, options, forex, and leveraged CFDs carries a high level of risk and may result in the loss of all invested capital. Past or simulated walk-forward/out-of-sample performance is not indicative of future results. The software is provided **"AS IS"**, without warranty of any kind regarding data accuracy, latency, uptime, or fitness for live execution. Under no circumstances shall **Fernando Garcia (`@Fern-Garcia`)** be held liable or responsible for any direct, indirect, incidental, or consequential financial losses or damages arising from the use, misuse, or interpretation of this code.
- **Third-Party Trademarks & Data Compliance:** *TradingView®*, *Pine Script®*, *MetaTrader 5®*, *Cloudflare®*, *Telegram®*, *Alpaca®*, and *OANDA®* are trademarks of their respective owners; these projects are independent and not affiliated with or endorsed by any of them. Users are solely responsible for complying with the terms of service and market-data licensing rules of any third-party API or platform they connect.
