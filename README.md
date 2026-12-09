<div align="center">
  <img src="assets/aiquant_hr_banner.png" alt="AI-Quant Banner" width="100%" />

  <h1>AI-Quant: Stocks & Analytics</h1>
  <p>
    <strong>Quantitative Pre-Market Intelligence, Causal Macro Modeling & Intraday Anomaly Detection for 2,000+ NSE Stocks</strong>
  </p>

  <p>
    <a href="https://play.google.com/store/apps/details?id=xyz.swapnilsalunke.aiquant">
      <img src="https://img.shields.io/badge/Google_Play-Live_Production-00E676?style=for-the-badge&logo=google-play&logoColor=black" alt="Google Play" />
    </a>
    <img src="https://img.shields.io/badge/Installs-800%2B-4F98CA?style=for-the-badge" alt="800+ Installs" />
    <img src="https://img.shields.io/badge/Coverage-2,000%2B_NSE_Stocks-1A2530?style=for-the-badge" alt="NSE Coverage" />
    <img src="https://img.shields.io/badge/Source-Proprietary_(Private_Repo)-FF5252?style=for-the-badge" alt="Proprietary" />
  </p>

  <p>
    <a href="#system-architecture">Architecture</a> •
    <a href="#core-modules">Core Modules</a> •
    <a href="#engineering-highlights">Engineering Highlights</a> •
    <a href="#tech-stack">Tech Stack</a> •
    <a href="docs/ARCHITECTURE.md">Deep-Dive Docs</a>
  </p>
</div>

---

## Overview

**AI-Quant** is a live, full-stack Android application built for retail traders and data-driven investors tracking the Indian equity market (NSE). Instead of acting as a static technical screener or a tip-sharing feed, AI-Quant models the underlying drivers of price movement by fusing **quantitative technical scoring**, **LLM-based news and earnings transcript sentiment**, **institutional flow tracking**, and a **20-indicator macroeconomic causal network**.

Every trading day before the 9:15 AM IST opening bell, an automated validation and compute pipeline audits the previous session's predictions, recalibrates model weights, scans 2,000+ NSE equities, and pushes ranked probabilistic setups and intraday pulse alerts directly to users.

> **Note on Repository Visibility:** AI-Quant is a live, monetized commercial application on the Google Play Store. To protect proprietary quantitative factor weights, model architectures, and trading pipelines, the application source code is maintained in a private repository. This public repository serves as the official architecture showcase, changelog, and public issue tracker.

---

## App Preview

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="assets/screen_ai_stocks.png" width="210" alt="AI Stocks Feed" /><br/>
        <sub><b>AI Stocks (Pre-Market Rankings)</b></sub>
      </td>
      <td align="center">
        <img src="assets/screen_macro_economics.png" width="210" alt="Macro Matrix" /><br/>
        <sub><b>Macro Matrix & Sector Scorecard</b></sub>
      </td>
      <td align="center">
        <img src="assets/screen_dynamics_dag.png" width="210" alt="Economic Dynamics DAG" /><br/>
        <sub><b>Causal Economic Dynamics (DAG)</b></sub>
      </td>
      <td align="center">
        <img src="assets/screen_ticker_detail.png" width="210" alt="Ticker Detail Sheet" /><br/>
        <sub><b>Ticker Detail & TradingView</b></sub>
      </td>
    </tr>
  </table>
</div>

---

## System Architecture

```mermaid
flowchart TB
    subgraph Automation["Automated Orchestration (GitHub Actions - 6 Daily Pipelines)"]
        V["T+1 Self-Calibration Validator<br/>(--validator)"]
        C["Pre-Market Core Quant Engine<br/>(--core)"]
        P["Intraday Market Pulse & Stat-Arb<br/>(--pulse x5 sweeps)"]
        N["Autonomous Notification Orchestrator<br/>(Holiday, Dedupe & Diversity Guard)"]
    end

    subgraph Intelligence["AI & Quantitative Compute Layer (Python / FastAPI / PyTorch)"]
        T["Vectorized Technical Engine<br/>(CPR, Camarilla, NR7, EMA, ADX, RSI, MACD)"]
        L["LLM NLP & Sentiment Pipeline<br/>(News + Earnings Transcript Parsing)"]
        D["Causal Macro Engine<br/>(20-Indicator DAG + K-Means Sector Clustering)"]
        M["Deep Learning R&D<br/>(CUDA MarketTransformer on 5D State Vectors)"]
    end

    subgraph Persistence["Real-Time Data & Billing Infrastructure"]
        FB[("Firebase RTDB & Auth<br/>(Stocks, Macro, FeatureAnalytics)")]
        FCM["Firebase Cloud Messaging<br/>(Free & Priority Premium Topics)"]
        RC["RevenueCat + Google Play Billing<br/>(RTDN, Grace Period & Account Hold)"]
    end

    subgraph Client["Flutter Android Client (Custom Dark HUD)"]
        UI["5-Tab IndexedStack Shell<br/>(AI Stocks | Macro Matrix | Dynamics | Watchlist | News)"]
        TV["Live 15s VIX/Index Streams + TradingView Charts"]
        IAM["Play In-App Messaging Recovery Flow"]
    end

    V --> C
    C --> T & L & D
    T & L & D --> FB
    C --> N
    P --> FB
    P --> N
    M -.-> T
    N --> FCM
    FB <--> UI
    FCM --> UI
    RC <--> IAM
    UI --- TV
```

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for a detailed breakdown of the scheduling topology, data schemas, and engineering trade-offs.

---

## Core Modules

| Module | What It Does | Key Technical Components |
| :--- | :--- | :--- |
| **AI Stocks (`Stocks Undercover`)** | Separates 2,000+ NSE stocks into weighted **Bullish** and **Bearish** feeds ahead of market open, split into Today's vs. Earlier Coverage. | Composite probability scoring, confidence ring HUD, 15s polling streams for US VIX, IND VIX, and NSE indices, instant multi-field search, TradingView integration. |
| **Macro Matrix** | Evaluates cross-market structure, sector risk, and institutional positioning so setups are filtered against broader market headwinds. | K-Means sector clustering, AI-Projected Sector Scorecard, Alpha HUD (FII/DII flows), and **Stat-Arb Magnets** for mean-reversion anomalies. |
| **Economic Dynamics** | Maps macroeconomic shifts (Crude Oil, WPI/Inflation, Repo Rate, Fiscal Deficit, GDP) into downstream NSE sector impacts. | Interactive 20-indicator Directed Acyclic Graph (DAG) with live economic intelligence feeds and automated macro risk-adjustments. |
| **Market Pulse & Alerts** | Surfaces intraday volatility shifts, volume breakouts, and sentiment reversals across 5 scheduled intraday sweeps. | Autonomous Notification Orchestrator with holiday protocols, `stat_arb` frequency dampening, sector/metal diversity checks, and semantic deduplication. |
| **Smart Watchlist & News** | Tracks custom user watchlists with live prices and evolving AI ratings alongside an NLP-filtered financial news feed. | Automated headline summarization (2-3 line catalyst briefs), earnings call highlights, and ticker-level real-time streams. |

---

## Engineering Highlights

* **Closed-Loop T+1 Validation:** Rather than running static hardcoded indicator weights, the pre-market pipeline executes a T+1 validation pass (`--validator`) before the core scan to audit prior session outcomes and adjust dynamic multipliers.
* **Resilient Cron Routing & Window Guards:** Six daily GitHub Actions schedules cover pre-market calibration and five intraday sweeps, backed by normalized schedule matching and a UTC Core Window Guard so delayed runners cannot accidentally fall back to intraday pulse jobs during the pre-market window.
* **Zero-Bloat Atomic Product Analytics:** Built an isolated `FeatureAnalytics` telemetry layer in Firebase RTDB using atomic `ServerValue.increment` counters with client-side tap debouncing, tracking global usage, daily rollups, and Free vs. Premium engagement without bloating `UserLogins` streams.
* **Full Subscription Lifecycle & Recovery:** Integrated RevenueCat with Google Play Billing and native `Purchases.showInAppMessages()` overlays triggered on attached window frames and app resumes to recover Grace Period and Account Hold declines, while guarding UPI/prepaid pending transactions against premature entitlement unlocks.
* **Custom Admin & Remote Control Panel:** Internal admin dashboard featuring real-time DAU/WAU analytics, Free vs. Pro feature engagement breakdowns, IST-normalized audit trails, manual entitlement overrides, and remote `ControlEnforcer` version/ad-gating without requiring binary releases.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Mobile Client** | Flutter, Dart, Firebase Auth, Firebase Realtime Database, FCM, TradingView WebView, AdMob, SharedPreferences |
| **Quant & AI Backend** | Python 3.10, FastAPI, NumPy, Pandas, PyTorch (CUDA), Scikit-Learn (K-Means), yfinance, Groq / Gemini LLM APIs |
| **Monetization & Billing** | RevenueCat (`purchases_flutter`), Google Play Billing Library (RTDN, In-App Messaging, Subscriptions v2) |
| **DevOps & Automation** | GitHub Actions (Scheduled Cron Orchestration), Automated Log Commits |


## Disclaimer

AI-Quant is an educational, research, and quantitative analytics platform. It does not provide personalized investment advice, guaranteed returns, or SEBI-registered advisory recommendations. All trading and investment decisions are the sole responsibility of the user.

---

## Author

**Swapnil Salunke**  
Computer Engineering | Full-Stack AI & Quantitative Systems  
[Download AI-Quant on Google Play](https://play.google.com/store/apps/details?id=xyz.swapnilsalunke.aiquant) • [GitHub Profile](https://github.com/SwapnilSalunke2002)
• [LinkedIn Profile](https://www.linkedin.com/in/swapnil-salunke-63729b1b8/)