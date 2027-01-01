# AI-Quant System Architecture

This document outlines the production architecture, data flow, and engineering decisions behind **AI-Quant: Stocks & Analytics**. Specific model coefficients, prompt templates, decoding internals, and proprietary factor weights are omitted.

---

## 1. Dual-Market Automated Execution Topology

AI-Quant 2.0 runs two isolated, serverless quantitative pipelines via GitHub Actions—one for **India (`IN`, NSE mainboard)** and one for **US & Global (`US`, NYSE/NASDAQ & ADRs)**. Each market executes **11 scheduled cycles** (`1` pre-market core pipeline, `5` intraday/pre-open notification sweeps, and `5` silent `pulse_only` refreshes) alongside manual `workflow_dispatch` triggers.

### India Pipeline (`IN` — UTC Scheduled, Daily)
1. **Pre-Market Core Pipeline (`01:11 AM IST / 19:41 UTC`):**
   - **`--validator`:** Grades prior-session predictions against realized outcomes and updates direction-split (`LONG`/`SHORT`) factor multipliers on post-`2027-01-01` cohorts.
   - **`--core`:** Refreshes the cross-asset macro matrix, runs the Dual-Track technical and catalyst scan across **2,473 active NSE mainboard equities**, enriches survivors with LLM sentiment, and commits ratings to Firebase RTDB.
   - **`--autonomous-premarket`:** Generates and dispatches the morning intelligence brief.
2. **Intraday Alert Sweeps (`5` Runs):** Runs `--pulse` followed by `--autonomous-pulse` at `02:26 AM`, `05:26 AM`, `08:26 AM`, `11:26 AM`, and `02:26 PM IST`.
3. **Silent Pulse Refreshes (`5` `pulse_only` Runs):** Executes `--pulse` without push notifications, spaced evenly between Process 2 and Process 5 to keep dashboard metrics current.

### US & Global Pipeline (`US` — `America/New_York`, Mon–Fri)
Uses GitHub Actions' native IANA `timezone` scheduling so runs automatically track Eastern Time across EST/EDT transitions:
1. **Pre-Market Core Pipeline (`02:13 AM ET`):** Runs `--validator` and `--core` across **1,926 liquid US equities & ADRs**, deferring morning alert delivery until the `06:00–09:25 AM ET` pre-open window.
2. **Pre-Open & Intraday Alert Sweeps (`5` Runs):**
   - **Process 2 (`07:41 AM ET`):** Runs `--pulse` and delivers the deferred morning alert within `06:00–09:25 AM ET` (protected by cooldown deduplication).
   - **Processes 3–6 (`11:07 AM`, `01:11 PM`, `03:07 PM`, `05:41 PM ET`):** Execute `--pulse` followed by `--autonomous-pulse`.
3. **Silent Pulse Refreshes (`5` `pulse_only` Runs):** Run `--pulse` at evenly spaced ~74-minute intervals between Process 2 and Process 5.

### Runner-Drift & Cloud Safeguards
- **Normalized Schedule Matching:** Whitespace-normalized `case` routing avoids shell globbing on `*` tokens.
- **Core Window Guards:** `19:31–20:46 UTC` (`IN`) and `01:30–06:30 ET` (`US`) route unmatched or delayed pre-market jobs safely while keeping daytime runs from re-triggering Core.
- **Non-Canceling Concurrency:** Separate per-market concurrency groups (`cancel-in-progress: false`) queue delayed runs rather than aborting mid-commit.
- **Cloud-Safe Fail-Fast:** Disables direct NSE option-chain scraping on GitHub Actions by default and trips a fast circuit breaker on repeated datacenter WAF blocks.

---

## 2. Quantitative & AI Layers

### A. Universe Ingestion & Metadata Bypass
- **`IN`:** Official NSE mainboard equity master list (`EQ` series) joined with live TradingView India metadata (sector, industry, market cap, volume, SVG logos).
- **`US`:** S&P 500, Nasdaq-100, and TradingView US liquid equity/ADR scan.
- Pre-populated CSV metadata lets bulk OHLCV scoring bypass rate-limited per-ticker profile lookups for nearly the entire universe.

### B. Dual-Track Selection Funnel
Each market caps its deep-analysis queue and splits it into two tracks to capture both structural setups and sudden catalysts without inflating LLM cost:
- **Track A (`TECH_EXTREME`):** Ranks candidates with cliff-free, market-calibrated technical blends—Pre-Market structure (CPR, Camarilla pivots, NR7), Swing trend/momentum (EMA, ADX, RSI, MACD, Bollinger Bands), multi-horizon PSAR, and macro-sector impact—adjusted by **directional drift exhaustion damping** so overstretched moves do not crowd out fresh setups.
- **Track B (`CATALYST_RADAR`):** Reserves slots from the technically neutral middle pool for tickers flagged by:
  - an **O(1) market-wide direct-source HTML catalyst radar** scanning earnings, M&A, regulatory, approval, and order-win headlines locally against the full universe, or
  - **volume/range shock detection** computed strictly from completed daily bars.
- Unused Track B slots overflow back into Track A on quieter days. High-urgency Track B catalysts on flat charts qualify for conditional event-aware weighting during final blending.

### C. Direct-Source News & Cached LLM Sentiment
Pairs custom direct-publisher HTML extraction (avoiding opaque aggregator redirect links) with Yahoo Finance metadata fallbacks:
- **Noise & Timeout Controls:** Pre-filters syndicated SEO/clickbait templates prior to HTTP fetching and applies fast-fail timeouts/skips on slow or paywalled hosts while retaining fallback summaries.
- **Entity-Collision Protection:** Guards matching against ambiguous English-word tickers, exchange-tag collisions, generic company stems, and sibling-company prefix overlaps using longest-span subsumption.
- **Hash-Based Caching & Batched Inference:** Reuses previously scored per-ticker article hashes across runs to reduce redundant LLM calls and database writes, extracting sentiment scores, urgency scores, 2–3 line summaries, and key takeaways.

### D. Options Positioning Layer (`US`)
After news relevance gates complete, nearest-expiry option chains are fetched strictly for surviving US tickers to compute:
- **Call Wall** and **Put Wall** open-interest concentrations near spot, plus near-spot **Put-Call OI Ratio (PCR)**.
- **Directional Pin-Risk Dampening:** Applies a conservative dampener when a directional rating pushes directly into a crowded opposing OI wall (bullish into a Call Wall or bearish into a Put Wall).

### E. Cross-Asset Macro Matrix & Causal DAG
- **Macro Intelligence Matrix:** Tracks **28 India-linked** and **22 US/global** cross-asset anchors (index futures, regional indices, sovereign yields, FX, commodities, volatility). Outlier-robust z-score clipping reduces thin-session distortion, and weighted primary-driver attribution anchors a concise AI causal brief.
- **Economic Dynamics DAG:** A 20-indicator Directed Acyclic Graph models how domestic macro shifts (Crude Oil, Inflation/WPI, Repo Rate, Fiscal Deficit, GDP Growth, US/India VIX) propagate into NSE sectors, paired with **K-Means sector clustering** for the **AI-Projected Sector Scorecard**.

### F. Autonomous Notification Orchestrator
Applies four checks before dispatching FCM alerts to reduce alert fatigue:
- **Holiday Protocol:** Suppresses market-day alerts on exchange holidays.
- **Stat-Arb Dampening:** Caps repetitive mean-reversion alerts.
- **Sector Diversity Guard:** Reduces single-sector or commodity/metal alert clustering.
- **Semantic Deduplication:** Filters near-duplicate headlines across rolling time windows.

### G. Deep Learning R&D (`MarketTransformer`)
An experimental PyTorch Transformer trained with CUDA on 10-minute intraday candle sequences encoded as 5-dimensional state vectors (including RSI, MACD histogram, and ATR expansion) to evaluate tail-end setups under post-friction PnL assumptions.

---

## 3. Client & Data Architecture (Flutter + Firebase)

### Dual-Market Namespacing & Integrity
- **Market Isolation:** Logical paths resolve dynamically by market (`IN` at root for backward compatibility; `US` under `Markets/US/`), with consistent RTDB key sanitization across both backend and client.
- **Archive vs. Latest Writes:** Dated rating archives use **atomic `.set()`** writes so same-day re-runs keep validation cohorts clean; `Daily_Ratings/Latest` uses **`.update()`** upserts to preserve **Latest Session** and **Earlier Coverage** side by side.
- **Post-Market Bar Safety:** Live-quote overrides apply strictly before local market close (`16:00` IST/ET) so closed-session runs stay anchored on completed EOD structure.

### Client Rendering & UX Integration
- **State Preservation:** `MyMainpage` hosts a 5-tab `IndexedStack` so live streams, scroll offsets, and chart views persist across tab switches without re-fetching.
- **Session-Aware Lazy Lists:** `MyHomePage` determines the active session from the latest available `trade_date` (avoiding blank lists on weekends/holidays) and flattens Latest Session Coverage, rolling Earlier Coverage, premium lock cards, and ad slots into a single `ListView.builder` with `AutomaticKeepAliveClientMixin` on stock tiles.
- **Dual-Track & Options UI Guards:** Track B catalyst badges (`HTML_RADAR`, `VOLUME_SHOCK`, `RADAR+VOL`, event-weighted tags) and Option Wall/PCR readouts default safely on older records and hide option cards when `options_available` is `false`.
- **Non-Blocking Cold Boot:** `main()` awaits only Firebase core, local cache, and RevenueCat initialization before dismissing the splash screen; AdMob, notifications, and remote config checks run post-frame in parallel.

### Isolated Telemetry Schema (`FeatureAnalytics`)
Product analytics live under an isolated top-level node updated via atomic `ServerValue.increment(1)` operations with a 2-second client cooldown, keeping `UserLogins` listeners lightweight:

```text
FeatureAnalytics/
├── totals/{feature_key}                 # App-wide ranked totals
├── daily/{YYYY-MM-DD}/{feature_key}     # Daily engagement trends
├── by_tier/{free|premium}/{feature_key} # Tier-segmented engagement
└── users/{uid}/
    ├── counts/{feature_key}             # Per-user feature totals
    ├── last_feature                     # Most recent tab/action
    └── last_active                      # ISO timestamp
```

---

## 4. Monetization & Billing Resilience

- **Dual-Source Entitlement Resolution:** `PurchaseService` combines live RevenueCat `CustomerInfo` listeners with an optional admin-grant override in RTDB, caching state locally in `SharedPreferences` for immediate startup rendering.
- **Payment Recovery Flow:** Hooks `Purchases.showInAppMessages()` into `MyMainpage` via `WidgetsBindingObserver` (post-frame and on `AppLifecycleState.resumed`) so Android has an active `WindowManager` token to display Google Play's payment-fix snackbar during Grace Period and Account Hold states.
- **Pending Transaction Safety:** Explicitly intercepts `PurchasesErrorCode.paymentPendingError` (common with Indian UPI and prepaid flows) so Premium remains locked until settlement, updating automatically once RevenueCat receives the Real-Time Developer Notification (RTDN).
- **Dynamic FCM Channel Sync:** Subscribes verified Premium users to `premium_notifier` and defers boot-time topic updates until both RevenueCat and Firebase finish initial hydration.