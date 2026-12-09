# Changelog

All notable production milestones for **AI-Quant: Stocks & Analytics**.

## [2026-12] - Telemetry, Billing Recovery & Pipeline Hardening
* **Feature Engagement Analytics:** Deployed isolated `FeatureAnalytics` RTDB schema using atomic `ServerValue.increment` counters with Free vs. Premium tier attribution and Admin dashboard visualizations.
* **Google Play Payment Recovery:** Integrated native `BillingClient.showInAppMessages()` via RevenueCat on launch and app resume to handle Grace Period, Account Hold, and pending UPI subscription states.
* **Cron Pipeline Hardening:** Shifted all 6 production schedules earlier for pre-market readiness and added a UTC Core Window Guard to prevent fallback routing collisions.
* **Autonomous Notification Orchestrator:** Added exchange holiday protocols, `stat_arb` frequency dampening, and semantic deduplication.

## [2026-05 - 2026-10] - Scale, Causal Macro Engine & R&D
* **Production Growth:** Surpassed 800+ organic installs on Google Play Store.
* **Economic Dynamics DAG:** Shipped 20-indicator interactive causal network graph mapping macro indicators to NSE sector risk.
* **Macro Matrix & Stat-Arb:** Launched K-Means sector scorecard, FII/DII Alpha HUD, and Stat-Arb Magnets.
* **Deep Learning R&D:** Trained and backtested PyTorch `MarketTransformer` on 5D intraday candle state vectors across major NSE equities.

## [2025-10 - 2026-04] - Initial Launch & Core Quant Engine
* **Google Play Launch:** Released AI-Quant Android app with Bullish/Bearish pre-market feeds, TradingView integration, Watchlists, and NLP-curated financial news.
* **T+1 Validation Loop:** Automated daily accuracy checks to update dynamic scoring multipliers ahead of each pre-market scan.
* **Monetization:** Integrated RevenueCat subscription tiers, top-25% setup gating, and AdMob support.