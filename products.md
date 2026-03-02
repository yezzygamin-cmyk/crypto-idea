# 3 Product Portfolio for a 2-Person Crypto Team

## Goal
Design 3 realistic products that your team can build without hiring, using low-cost infrastructure and public APIs/tools.

## Team Reality (used in this plan)
- You: backend, APIs, infra, shipping.
- Friend: meme coin domain knowledge, wallet/narrative selection, distribution/community.
- Agent: coding support, research, docs, automation, testing scaffolding.

---

## Product 1: Meme Intel Alerts Hub (Telegram + Lightweight Web)

### What it is
A fast alert product focused on actionable trader events, delivered first on Telegram and then on a simple dashboard.

### Core feeds (modular)
- Whale wallet buys/sells and notable wallet movements.
- Pump.fun/new launch radar with simple momentum tags.
- CEX/DEX listing alerts.
- Token unlock and vesting shock alerts.

### Why this is low-friction
- Fastest route to MVP and first revenue.
- Alert products are simpler than full execution/trading bots.
- Telegram distribution is low cost and crypto-native.

### MVP scope (2-4 weeks)
- Wallet watchlists and tagging.
- Event parser + rules engine + Telegram alerts.
- Basic web page: watchlists, recent alerts, confidence labels.
- Paid tier gates: more wallets, lower latency, private channels.

### Similar codebases to study
- `https://github.com/Simoblaster/solana-tracker` (Solana DEX tx tracking + Telegram alerts).
- `https://github.com/solrose427/solana-wallet-tracking-bot` (Pump.fun-oriented wallet tracking).
- `https://github.com/rickstaa/crypto-listings-sniper` (fast listing alert architecture, messaging adapters).
- `https://github.com/StephanAkkerman/new-binance-listings` (simple listing monitor loop + Telegram delivery).

---

## Product 2: Risk Guard API (Rug Risk + Unlock Pressure + Wallet Quality)

### What it is
An API-first risk scoring service for new tokens, with an optional web UI for manual checks.

### Core feeds (modular)
- Token contract and metadata checks (authorities, metadata quality, socials).
- Holder concentration and liquidity depth checks.
- LP/pool sanity checks and suspicious pattern heuristics.
- Unlock/vesting pressure factor and known event penalties.
- Optional wallet-behavior features (insider-like or sniper-like patterns).

### Why this is realistic
- API products have clear recurring revenue path.
- Can launch as "decision support" without promising certainty.
- Reuses many components from Product 1 ingestion pipeline.

### MVP scope (3-6 weeks)
- Single endpoint: token address in, score + breakdown out.
- Deterministic scoring rules first (no heavy ML initially).
- Cache layer + request limits + API keys.
- Explainability output (why score changed).

### Caveat to keep in product copy
- Never claim "safe token". Position as probabilistic risk analysis.

### Similar codebases to study
- `https://github.com/degenfrends/solana-rugchecker` (TypeScript rug-check library and scoring helpers).
- `https://github.com/Cerebellum-Network/TokenLockup` (vesting/lockup mechanics for unlock logic intuition).
- `https://github.com/6th-Man-Ventures/token-vesting` (token unlock dataset + processing/analysis workflow).
- `https://github.com/lsverso/VSO-Token-Dashboard` (token unlock dashboarding and schedule aggregation idea).

---

## Product 3: Trader Ops Console (Portfolio + PnL + Basis Assistant + Tax Export)

### What it is
A trader operations dashboard that unifies portfolio state, performance, opportunity alerts, and export workflows.

### Core feeds (modular)
- Multi-wallet portfolio and realized/unrealized PnL feed.
- Funding/basis monitor (spot-perp and perp-perp spread alerts).
- Event-linked watchlist context from Product 1 and Product 2.
- Tax export assistant (CSV + correction flow).

### Why this is the third product (not first)
- Higher logic complexity (cost basis, reconciliation, edge cases).
- More user trust requirements than alerts-only tools.
- Best built after data pipelines from Product 1 and Product 2 stabilize.

### MVP scope (4-8 weeks, after Product 1)
- Wallet import and normalized transaction history.
- Cost-basis engine (FIFO first).
- PnL dashboard + simple spread/funding alert panel.
- Tax CSV export with manual correction tags.

### Similar codebases to study
- `https://github.com/rotki/rotki` (portfolio/PnL/tax architecture in a privacy-first model).
- `https://github.com/ccxt/ccxt` (unified exchange API abstraction for basis/funding ingestion).
- `https://github.com/hummingbot/hummingbot` (strategy and connector architecture patterns).

---

## Build Order (lowest issue path)
1. Product 1 (Meme Intel Alerts Hub).
2. Product 2 (Risk Guard API), reusing ingestion and alert infra.
3. Product 3 (Trader Ops Console), after data quality is stable.

## Practical Conclusion
- If your objective is to build with minimal blockers: start with alerts and API intelligence first, avoid execution-heavy bots for now.
- The three products above are intentionally layered so each one reuses the previous data pipeline.
- This creates a compounding roadmap: faster shipping, lower infra cost, and clearer monetization at each stage.

## Reference Note
- External repositories, stars, and maintenance activity can change quickly; validate before implementation decisions.
