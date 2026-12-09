# AI-Quant System Architecture

This document outlines the production architecture, data flow, and engineering decisions behind **AI-Quant: Stocks & Analytics**. Specific model coefficients, prompt templates, and proprietary factor weights are omitted.

---

## 1. Automated Execution Topology

AI-Quant runs as a serverless, event-driven quantitative pipeline orchestrated via GitHub Actions across **6 daily schedules** synchronized to Indian Standard Time (IST):

1. **Pre-Market Core Pipeline (01:10 AM IST / 19:40 UTC)**
   * **Phase 1 (`--validator`):** Evaluates prior-session predictions against realized market outcomes and updates dynamic factor multipliers.
   * **Phase 2 (`--core`):** Executes vectorized technical scans, LLM sentiment parsing, and macro risk adjustments across 2,000+ NSE stocks, writing ranked Bullish and Bearish payloads to Firebase RTDB.
   * **Phase 3 (`--autonomous-premarket`):** Runs the notification orchestrator to generate and dispatch the morning intelligence brief.
2. **Intraday Market Pulse Sweeps (5 Scheduled Runs)**
   * Runs `--pulse` to refresh intraday volatility anomalies, volume breakouts, and Stat-Arb mean-reversion candidates, followed by `--autonomous-pulse` for event-driven push alerts.

### Guardrails Against Runner Drift
Because hosted CI schedulers can queue jobs during peak UTC windows, the workflow enforces:
* Normalized schedule string matching via `case` blocks to avoid shell globbing on `*` tokens.
* A **Core Window Guard** covering `19:30-20:45 UTC` so an unmatched or delayed pre-market run is explicitly routed to the Core pipeline rather than falling back to an intraday pulse run.

---

## 2. Quantitative & AI Layers

### A. Vectorized Technical & Volatility Engine
Processes OHLCV series using NumPy vectorization to score multi-timeframe setups on a normalized scale (`-1.0` to `+1.0`):
* **Pre-Market Structure:** Central Pivot Range (CPR), Camarilla pivot levels, and NR7 volatility contraction.
* **Trend & Momentum:** EMA alignment, ADX trend strength, RSI regime bounds, MACD histogram acceleration, and Bollinger Band expansion.

### B. LLM Sentiment & Catalyst Extraction
Parses real-time financial news feeds and earnings call transcripts via rotated LLM inference pipelines to:
* Filter noise and extract 2-3 line actionable catalyst summaries with source links.
* Score directional sentiment per ticker so technical signals aligned with fundamental catalysts rank higher than isolated price spikes.

### C. Causal Macroeconomic Engine (20-Indicator DAG)
A Directed Acyclic Graph (DAG) models how macro variables (Crude Oil, Wholesale Price Index inflation, Repo Rate, Fiscal Deficit, GDP Growth, US/India VIX) propagate into NSE sectors. Combined with **K-Means sector clustering**, this generates the **AI-Projected Sector Scorecard** and applies macro risk penalties to individual stock scores.

### D. Autonomous Notification Orchestrator
Prevents alert fatigue and repetitive triggers through four deterministic checks before dispatching via FCM:
* **Holiday Protocol:** Suppresses market-day alerts on exchange holidays.
* **Stat-Arb Dampening:** Caps repetitive mean-reversion alerts.
* **Sector Diversity Guard:** Prevents single-sector or commodity/metal alert clustering.
* **Semantic Deduplication:** Blocks near-duplicate headlines within rolling time windows.

### E. Deep Learning R&D (`MarketTransformer`)
An experimental PyTorch Transformer trained with CUDA on 10-minute intraday candle sequences encoded as 5-dimensional state vectors (including RSI, MACD histogram, and ATR expansion) to evaluate high-probability tail-end setups under realistic post-friction PnL constraints.

---

## 3. Client & Data Architecture (Flutter + Firebase)

### Performance & Rendering
* **State Preservation:** The root shell (`MyMainpage`) uses a 5-tab `IndexedStack` so live streams, scroll offsets, and chart views persist across tab switches without re-fetching.
* **Flattened Lazy Lists:** `MyHomePage` flattens Today's Coverage, Earlier Coverage, premium lock cards, and ad slots into a single `ListView.builder` stream with `AutomaticKeepAliveClientMixin` on stock tiles to eliminate scroll jank.
* **Non-Blocking Cold Boot:** `main()` awaits only Firebase core, local cache, and RevenueCat initialization before removing the native splash screen; AdMob, notifications, and remote config checks run in parallel post-frame.

### Isolated Telemetry Schema (`FeatureAnalytics`)
To prevent admin listeners on `UserLogins` from re-downloading unbounded click arrays on every tap, product analytics live under an isolated top-level node updated with atomic `ServerValue.increment(1)` operations and a 2-second client cooldown:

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

* **Dual-Source Entitlement Resolution:** `PurchaseService` combines live RevenueCat `CustomerInfo` listeners with an optional admin-grant override in RTDB, caching state locally in `SharedPreferences` for instant startup UI rendering.
* **Payment Recovery Flow:** Hooks `Purchases.showInAppMessages()` into `MyMainpage` via `WidgetsBindingObserver` (post-frame and on `AppLifecycleState.resumed`) so Android has an active `WindowManager` token to display Google Play's transactional payment-fix snackbar during Grace Period and Account Hold states.
* **Pending Transaction Safety:** Explicitly intercepts `PurchasesErrorCode.paymentPendingError` (common with Indian UPI and prepaid flows) so Premium never unlocks prior to settlement, while updating automatically once RevenueCat receives the Real-Time Developer Notification (RTDN).
* **Dynamic FCM Channel Sync:** Automatically subscribes verified Premium users to `premium_notifier` and guards against boot-time topic flip-flopping until both RevenueCat and Firebase finish initial hydration.