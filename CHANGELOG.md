# Changelog

All notable production milestones for **AI-Quant: Stocks & Analytics**.

## [2027-01] - AI-Quant 2.0: Dual-Market Expansion, Dual-Track Discovery & Options Layer
- **Dual-Market Universe (`IN` + `US`):** Expanded coverage from NSE-only (~2,000) to **~4,400 active equities** across **India (`2,473` active NSE mainboard equities)** refreshed from the official NSE roster and **US & Global (`1,926` liquid NYSE/NASDAQ equities including `140` ADRs)**, separated under isolated market namespaces.
- **Dual-Track Selection Pipeline:** Added a **Breaking Catalyst & Volume/Range Shock Fast-Track (`Track B`)** alongside **Technical Structure Extremes (`Track A`)** so flat-chart equities hit by major earnings, M&A, regulatory, or contract events enter analysis with conditional event-aware weighting—without expanding LLM compute cost.
- **US Options Positioning Layer:** Added nearest-expiry **Call Wall**, **Put Wall**, and near-spot **Put-Call OI Ratio (PCR)** extraction for optionable US equities with directional pin-risk dampening on crowded strikes, plus cloud-safe circuit-breaker protection for Indian derivatives feeds.
- **Direct-Source News & Entity Precision:** Replaced redirect-heavy aggregator feeds with direct-publisher HTML extraction, pre-scrape clickbait/noise filtering, fast-fail handling on slow or paywalled domains, multi-layer ticker/company collision guards, and persistent hash-based caching across batched LLM inference.
- **Cross-Asset Macro Matrix & Expanded Pulse:** Shipped **28 India-linked** and **22 US/global** cross-asset macro anchors with outlier-robust volatility normalization, bias-aligned primary-driver attribution, and AI causal briefs; expanded US Market Pulse breadth to **8 SPDR sector ETFs** alongside **4 NSE sector indices**.
- **Data Integrity & Validation Hardening:** Introduced direction-split (`LONG`/`SHORT`) T+1 factor multipliers isolated to post-`2027-01-01` cohorts, post-market quote guards keeping closed-session runs anchored on EOD bars, atomic writes on dated rating archives paired with cumulative latest-coverage upserts, and a standalone Dual-Track comparative audit utility.
- **11-Run Dual-Market Automation:** Rescheduled both `IN` (UTC) and `US` (DST-aware `America/New_York`) workflows **+90 minutes** and added **5 silent `pulse_only` refreshes** evenly spaced between intraday windows on each market (`11` runs per market daily/weekdays), updating both Core Window Guards.

## [2026-12] - Telemetry, Billing Recovery & Pipeline Hardening
- **Feature Engagement Analytics:** Deployed isolated `FeatureAnalytics` RTDB schema using atomic `ServerValue.increment` counters with Free vs. Premium tier attribution and Admin dashboard visualizations.
- **Google Play Payment Recovery:** Integrated native `BillingClient.showInAppMessages()` via RevenueCat on launch and app resume to handle Grace Period, Account Hold, and pending UPI subscription states.
- **Cron Pipeline Hardening:** Shifted all 6 production schedules earlier for pre-market readiness and added a UTC Core Window Guard to prevent fallback routing collisions.
- **Autonomous Notification Orchestrator:** Added exchange holiday protocols, `stat_arb` frequency dampening, and semantic deduplication.

## [2026-05 - 2026-10] - Scale, Causal Macro Engine & R&D
- **Production Growth:** Surpassed 800+ organic installs on Google Play Store.
- **Economic Dynamics DAG:** Shipped 20-indicator interactive causal network graph mapping macro indicators to NSE sector risk.
- **Macro Matrix & Stat-Arb:** Launched K-Means sector scorecard, FII/DII Alpha HUD, and Stat-Arb Magnets.
- **Deep Learning R&D:** Trained and backtested PyTorch `MarketTransformer` on 5D intraday candle state vectors across major NSE equities.

## [2025-10 - 2026-04] - Initial Launch & Core Quant Engine
- **Google Play Launch:** Released AI-Quant Android app with Bullish/Bearish pre-market feeds, TradingView integration, Watchlists, and NLP-curated financial news.
- **T+1 Validation Loop:** Automated daily accuracy checks to update dynamic scoring multipliers ahead of each pre-market scan.
- **Monetization:** Integrated RevenueCat subscription tiers, top-25% setup gating, and AdMob support.