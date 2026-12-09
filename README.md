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

---

### Commercial Licensing & Inquiries
All repositories listed above are released under the **PolyForm Noncommercial License 1.0.0** (free for personal, educational, and technical evaluation use). For commercial licensing, custom systems, or consulting inquiries, contact **[@Fern-Garcia](https://github.com/Fern-Garcia)** by opening an issue in the corresponding repository.
