<div align="center">
  <img src="assets/aiquant_hr_banner.png" alt="AI-Quant Banner" width="100%" />

  <h1>AI-Quant: Stocks & Analytics</h1>
  <p>
    <strong>Dual-Market Quantitative Intelligence, Breaking Catalyst Discovery & Macro Modeling for ~4,400 NSE & US Equities</strong>
  </p>

  <p>
    <a href="https://play.google.com/store/apps/details?id=xyz.swapnilsalunke.aiquant">
      <img src="https://img.shields.io/badge/Google_Play-Live_Production-00E676?style=for-the-badge&logo=google-play&logoColor=black" alt="Google Play" />
    </a>
    <img src="https://img.shields.io/badge/Installs-1000%2B-4F98CA?style=for-the-badge" alt="1000+ Installs" />
    <img src="https://img.shields.io/badge/Coverage-4,300%2B_IN_%26_US_Equities-1A2530?style=for-the-badge" alt="IN & US Coverage" />
    <img src="https://img.shields.io/badge/Architecture-Dual--Track_v2.0-7C4DFF?style=for-the-badge" alt="Dual-Track Architecture" />
    <img src="https://img.shields.io/badge/Source-Proprietary_(Private_Repo)-FF5252?style=for-the-badge" alt="Proprietary" />
  </p>

  <p>
    <a href="#whats-new-in-v20">What's New</a> •
    <a href="#system-architecture">Architecture</a> •
    <a href="#core-modules">Core Modules</a> •
    <a href="#engineering-highlights">Engineering Highlights</a> •
    <a href="#tech-stack">Tech Stack</a> •
    <a href="docs/ARCHITECTURE.md">Deep-Dive Docs</a>
  </p>
</div>

---

## Overview

**AI-Quant** is a live, full-stack Android application built for retail traders and data-driven investors tracking **Indian (NSE)** and **US & Global (NYSE/NASDAQ & ADR)** equities. Instead of acting as a static technical screener or a tip-sharing feed, AI-Quant models the underlying drivers of price movement by fusing **quantitative technical structure**, **breaking catalyst & anomaly discovery**, **LLM-driven news sentiment**, **options positioning (US)**, and **cross-asset macroeconomic modeling**.

Ahead of each market's opening bell, an automated validation and compute pipeline audits prior session outcomes, updates adaptive factor weights, scans **2,473 active NSE mainboard equities** and **1,926 liquid US equities & ADRs**, and delivers ranked probabilistic setups, macro briefings, and intraday pulse updates directly to users.

> **Note on Repository Visibility:** AI-Quant is a live, monetized commercial application on the Google Play Store. To protect proprietary quantitative factor weights, model architectures, and trading pipelines, the application and backend source code are maintained in private repositories. This public repository serves as the official architecture showcase, changelog, and public issue tracker.

---

## What's New in v2.0

* **Dual-Market Expansion (`IN` + `US`):** Scaled coverage from NSE-only (~2,000) to **~4,400 active equities** across **India (`2,473` NSE mainboard equities)** and **US & Global (`1,926` NYSE/NASDAQ equities including `140` ADRs)** using refreshed live market-cap rosters and isolated market namespaces.
* **Dual-Track Selection Pipeline:** Eliminates the classic technical-first blind spot by pairing **Track A (Technical Structure Extremes)** with **Track B (Breaking Catalyst & Volume/Range Shock Fast-Track)**—ensuring flat-chart stocks impacted by major earnings, M&A, regulatory, or contract catalysts still enter analysis with conditional event-aware weighting.
* **US Options Positioning Layer:** Computes nearest-expiry **Call/Put Wall** levels and **Put-Call OI Ratios (PCR)** on optionable US equities to surface dealer support/resistance pins and apply directional pin dampening, with graceful degradation where derivatives feeds are unavailable.
* **Direct-Source News & Cached NLP Pipeline:** Upgraded news collection to direct-publisher extraction (avoiding opaque aggregator redirect links), pre-scrape noise filtering, entity-collision guards, and hash-based caching to cut redundant LLM calls.
* **Cross-Asset Macro Intelligence Matrix:** Tracks **28 India-linked** and **22 US/global** cross-asset anchors (index futures, regional indices, sovereign yields, FX, commodities, and volatility) with outlier-robust normalization and AI-generated causal briefs.
* **Expanded 11-Run Automation Cadence:** Upgraded both markets to **11 scheduled GitHub Actions runs** (1 core pre-market build, 5 intraday alert sweeps, and 5 silent pulse-only refreshes), including **DST-aware `America/New_York` scheduling** for the US engine.

---

## App Preview

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="assets/screen_ai_stocks.png" width="210" alt="AI Stocks Feed" /><br/>
        <sub><b>AI Stocks (Dual-Market Rankings)</b></sub>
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
    subgraph Ingestion["1. Dual-Market & Macro Data Ingestion"]
        MKT["NSE & US OHLCV, Volatility & Options Feeds"]
        NEWS["Direct-Source Financial News & Catalyst Feeds"]
        MAC["Cross-Asset Global & Domestic Macro Anchors"]
    end

    subgraph Engine["2. Dual-Track Quantitative & AI Engine"]
        VAL["T+1 Validation & Direction-Split Calibration"]
        TA["Track A: Technical Structure & Drift Guards"]
        TB["Track B: Catalyst Radar & Volume/Range Shocks"]
        NLP["Cached Batched LLM Sentiment & Filtering"]
        OPT["US Options Wall & PCR Positioning"]
        DAG["Macro Intelligence Matrix & Causal DAG"]
        PULSE["Intraday Market Pulse (4 IN / 8 US Sectors)"]
    end

    subgraph Cloud["3. Real-Time Delivery & Monetization Layer"]
        DB[("Namespaced Real-Time Cloud DB & Auth")]
        NOTIF["Autonomous Notification Orchestrator"]
        BILL["Subscription & Billing Sync"]
    end

    subgraph Client["4. Flutter Mobile Client"]
        HUD["Market Switcher, Ratings HUD & Coverage Split"]
        CHART["Interactive Charts, Catalyst Badges & Watchlists"]
        ALERTS["Live Market Pulse & Alerts"]
    end

    MKT & NEWS & MAC --> Engine
    VAL -.-> TA & TB
    TA & TB --> NLP --> OPT
    OPT & DAG --> DB
    PULSE --> DB
    PULSE & OPT --> NOTIF
    DB <--> HUD & CHART
    NOTIF --> ALERTS
    BILL <--> Client
```

> **Note:** The architecture diagram above is a high-level conceptual representation provided for illustrative purposes only. Proprietary quantitative models, factor weighting logic, internal data pipelines, and production infrastructure details are intentionally abstracted or omitted.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for a conceptual overview of the platform's design principles.

---

## Core Modules

| Module | What It Does | Key Technical Components |
| :--- | :--- | :--- |
| **AI Stocks (`Stocks Undercover`)** | Ranks **~4,400 NSE & US equities** into **Bullish** and **Bearish** feeds ahead of market open, separating **Latest Session** vs. **Earlier Coverage**. | Dual-Track labeling (core technical setups vs. breaking-news and volume-shock catalysts), drift exhaustion & calibration layers, multi-field search, TradingView charts, live index/VIX polling. |
| **Options Positioning *(US)*** | Adds derivatives context directly alongside equity ratings for optionable US stocks to flag crowded strikes near spot. | Nearest-expiry Call Wall / Put Wall distance mapping, near-spot OI PCR ratios, directional pin-risk dampening, and automatic fallback where chains are unavailable. |
| **Macro Intelligence Matrix** | Tracks cross-market regime risk, sector rotation, and global macro transmission ahead of the domestic open. | 28 IN / 22 US cross-asset anchors with outlier-robust volatility scaling, weighted primary-driver attribution, AI causal briefs, K-Means sector clustering, FII/DII flows, and **Stat-Arb Magnets**. |
| **Economic Dynamics** | Maps domestic macroeconomic shifts (Crude Oil, Inflation, Policy Rates, Fiscal Deficit, GDP) into downstream sector impacts. | Interactive 20-indicator Directed Acyclic Graph (DAG) with live economic intelligence feeds and automated sector risk adjustments. |
| **Market Pulse & Alerts** | Surfaces intraday benchmark health, sector breadth (**4 IN** / **8 US SPDR ETFs**), volatility shifts, and news sentiment across **10 intraday refreshes** per market. | Autonomous Notification Orchestrator with holiday protocols, category cooldowns, sector/metal diversity balancing, and 24-hour semantic deduplication. |
| **Smart Watchlist & News** | Tracks custom watchlists with evolving AI ratings alongside a noise-trimmed, direct-source financial news feed. | Automated 2–3 line catalyst summaries, key takeaways, urgency scoring, and ticker-level real-time streams with hash-based deduplication. |

---

## Engineering Highlights

* **Dual-Track Discovery & Event-Aware Scoring:** Splits each session's compute budget between structural technical extremes (`Track A`) and market-wide breaking catalyst / volume-shock anomalies (`Track B`) so major news catalysts are captured without multiplying API costs or latency.
* **Closed-Loop, Direction-Split T+1 Validation:** Runs a pre-market T+1 validation pass (`--validator`) before core scans to grade prior predictions and tune separate long/short factor multipliers, isolating historical baselines from new architecture cohorts.
* **Direct-Source News & Multi-Layer Noise Suppression:** Replaces fragile redirect-heavy feeds with direct-publisher extraction, fast-fail timeouts for slow/paywalled domains, pre-scrape clickbait filtering, entity-collision protection (handling ambiguous tickers, exchange labels, and sibling company names), and persistent article-hash caching.
* **Drift, Option-Pin & Post-Market Integrity Guards:** Applies directional drift exhaustion damping to stretched moves, dampens US ratings running into near-spot Call/Put OI walls, prevents post-close runs from contaminating EOD structures with live-open quotes, and uses atomic dated archive writes alongside cumulative latest-coverage upserts.
* **Resilient 11-Run DST-Aware Scheduling:** Operates dedicated `IN` (UTC) and `US` (`America/New_York`, DST-safe) GitHub Actions pipelines spanning pre-market builds, 5 intraday notification sweeps, and 5 silent pulse-only updates, backed by window guards, concurrency queuing, and circuit breakers for cloud-blocked feeds.
* **Zero-Bloat Atomic Product Analytics:** Isolated `FeatureAnalytics` telemetry layer in Firebase RTDB using atomic `ServerValue.increment` counters with client-side tap debouncing, tracking global usage, daily rollups, and Free vs. Premium engagement without bloating login streams.
* **Full Subscription Lifecycle & Recovery:** Integrated RevenueCat with Google Play Billing and native `Purchases.showInAppMessages()` overlays triggered on attached window frames and app resumes to recover Grace Period and Account Hold declines, while guarding pending UPI/prepaid transactions against premature unlocks.
* **Custom Admin & Remote Control Panel:** Internal dashboard with DAU/WAU analytics, Free vs. Pro engagement breakdowns, IST-normalized audit trails, manual entitlement overrides, and remote `ControlEnforcer` version/ad-gating without binary releases.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Mobile Client** | Flutter, Dart, Riverpod, Firebase Auth, Firebase Realtime Database, FCM, TradingView WebView, AdMob, SharedPreferences |
| **Quant & AI Backend** | Python 3.10, FastAPI, NumPy, Pandas, PyTorch (CUDA), Scikit-Learn, XGBoost, yfinance, TradingView Scanner, BeautifulSoup, newspaper3k, Groq / Gemini LLM APIs |
| **Monetization & Billing** | RevenueCat (`purchases_flutter`), Google Play Billing Library (RTDN, In-App Messaging, Subscriptions v2) |
| **DevOps & Automation** | GitHub Actions (DST-Aware Dual-Market Cron Orchestration), Concurrency & Circuit-Breaker Guards, Automated Log Commits |

---

## Disclaimer

AI-Quant is an educational, research, and quantitative analytics platform. It does not provide personalized investment advice, guaranteed returns, or SEBI-registered advisory recommendations. All trading and investment decisions are the sole responsibility of the user.

---

## Author

**Swapnil Salunke**  
Computer Engineering | Full-Stack AI & Quantitative Systems  
[Download AI-Quant on Google Play](https://play.google.com/store/apps/details?id=xyz.swapnilsalunke.aiquant) • [GitHub Profile](https://github.com/SwapnilSalunke2002) • [LinkedIn Profile](https://www.linkedin.com/in/swapnil-salunke-63729b1b8/)
