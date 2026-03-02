# Planning Readiness Baseline (No Open Items)

## Objective
Lock the shared assumptions, guardrails, metrics, and decision gates required to plan and execute the 3 products in `products.md` without ambiguity.

## Team + Constraint Baseline
- Team: 2 people (engineering/operator + crypto domain/distribution) with agent-assisted implementation.
- Hiring: no external hires planned.
- Execution style: lean MVPs, fast feedback loops, paid users early.
- Portfolio order: Product 1 -> Product 2 -> Product 3.
- Primary ecosystem focus: Solana-first data and trader workflows.

## Final Prioritization Scorecard
Scoring scale: 1 (worst) to 5 (best). Weighted score = `sum(score * weight)`.

| Criterion | Weight | Product 1 | Product 2 | Product 3 |
| --- | --- | --- | --- | --- |
| Time to MVP | 0.25 | 5.0 | 3.5 | 2.5 |
| Time to first revenue | 0.20 | 4.5 | 3.5 | 2.5 |
| Build complexity risk | 0.20 | 4.0 | 3.0 | 2.0 |
| Operational burden | 0.15 | 4.0 | 3.0 | 2.5 |
| Compliance risk | 0.10 | 4.0 | 3.0 | 2.5 |
| Market pull | 0.10 | 4.5 | 4.0 | 3.5 |
| **Weighted total** | **1.00** | **4.45** | **3.35** | **2.45** |

Final build sequence is confirmed by score: Product 1 first, Product 2 second, Product 3 third.

---

## Shared Product Guardrails

### Hard scope boundaries
- No automated trade execution in initial portfolio.
- No custody of user funds.
- No private-key handling for user wallets.
- No promises of guaranteed profitability or guaranteed safety.

### Mandatory disclaimer baseline
- "Information is provided for informational purposes only and is not financial, legal, tax, or investment advice."
- "Crypto assets are volatile and may result in total loss."
- "Risk outputs are probabilistic and may contain false positives or false negatives."

### Prohibited marketing/UX claims
- "Guaranteed profits"
- "Safe token" or "100% safe"
- "Zero risk"
- "Insider alpha guaranteed"
- "Tax filing guaranteed compliant in all jurisdictions"

---

## Shared Architecture Baseline

### Default stack (all products)
- Runtime: TypeScript/Node.js.
- API framework: Fastify or Express.
- Database: Supabase Postgres.
- Queue/cron: lightweight worker jobs (Cloudflare Worker cron or Supabase scheduled jobs).
- Cache: Redis-compatible cache for hot lookups.
- Interface: Telegram first; web dashboard second.
- Monitoring: uptime checks + app logs + error alerts.

### Data provider baseline
- Solana RPC primary: Helius.
- Solana RPC fallback: Alchemy.
- Market/token enrichment primary: Birdeye where needed.
- Source confidence policy: every high-impact signal includes source ID and timestamp.

### Reliability targets (portfolio-wide)
- API/web availability: >=99.0% monthly.
- Alert pipeline successful delivery: >=98.0%.
- Critical job failure detection: <=5 minutes.
- Mean time to acknowledge Sev-1: <=15 minutes during active support window.

---

## Budget + Unit Economics Baseline

## Provider assumptions (current references)
- Helius: Free tier, paid starts at Developer ($49/mo).
- Alchemy: Free tier with pay-as-you-go option.
- Birdeye: Standard free, Lite starts around $39/mo.
- Supabase: Free tier, Pro starts at $25/mo.
- Cloudflare Workers: meaningful free tier, low usage-based costs.

### Monthly infra envelope by stage
| Stage | Typical monthly cost | Notes |
| --- | --- | --- |
| Discovery + prototype | $0-$40 | Free tiers + domain |
| Product 1 paid launch | $74-$130 | Supabase Pro + Helius Dev (+ optional Birdeye Lite) |
| Product 1 + Product 2 | $120-$250 | More API traffic, caching, monitoring |
| All three products active | $220-$500 | Higher DB/compute and support tooling |

### Price baseline (initial)
- Product 1 (alerts): Free / Pro $19 / Team $59.
- Product 2 (API): Free / Starter $29 / Pro $99.
- Product 3 (console): Free / Pro $29 / Plus $79.

### Break-even sanity check (infra only)
- At $130 monthly burn, Product 1 needs ~7 Pro users at $19.
- At $250 monthly burn, Product 2 needs ~9 Starter users at $29.
- At $500 monthly burn, blended portfolio can cover burn with ~18 users at $29 ARPA equivalent.

---

## Product-Specific Readiness Specs

## Product 1: Meme Intel Alerts Hub

### ICP (first users)
- Active meme and high-volatility Solana traders who already consume X/Telegram signal channels.

### Core v1 scope
- Whale movement alerts.
- New launch/listing alerts.
- Unlock/vesting shock alerts.
- Telegram distribution + simple web history.

### Out of scope for v1
- Auto-trading.
- Portfolio accounting.
- ML-heavy predictive ranking.

### Success metrics (launch + 90 days)
- D30: >=400 free members, >=120 weekly active, >=10 paid.
- D60: >=1,200 free members, >=35 paid, monthly churn <=15%.
- D90: >=3,000 free members, >=75 paid, monthly churn <=12%.
- Alert latency: p95 <=20 seconds from ingestion to publish for primary feeds.
- Manual quality review: >=70% alerts rated "actionable".

### Kill/Pivot triggers
- By D60: paid users <15 or actionable score <55% -> narrow to best-performing feeds and re-position.
- Two consecutive weeks of uptime <98% -> pause growth pushes and stabilize infra first.

## Product 2: Risk Guard API

### ICP (first users)
- Bot developers, trading communities, and dashboards needing token risk checks before user action.

### Core v1 scope
- Token risk endpoint with score + explainability factors.
- API keys + quota limits.
- Basic dashboard for manual token checks.

### Out of scope for v1
- Full chain-wide behavior model.
- "Automated compliance certification" positioning.
- Any guarantee language.

### Success metrics (launch + 90 days)
- D30 post-launch: >=150 API keys created, >=30 weekly active keys.
- D60: >=15 paying API accounts, signup->first-call >=45%.
- D90: >=35 paying API accounts, net revenue churn <=10%.
- API latency: p95 <=1.5s uncached, <=400ms cached.

### Kill/Pivot triggers
- By D60: paying accounts <8 and weekly active keys <20 -> re-scope to embedded widget + B2B pilots.
- False-positive complaints >20% for two consecutive weeks -> revise scoring weights before scale.

## Product 3: Trader Ops Console

### ICP (first users)
- Multi-wallet active traders who need consolidated PnL and export-ready transaction outputs.

### Core v1 scope
- Wallet import + normalized history.
- FIFO cost-basis PnL.
- CSV tax export assistant.
- Basic basis/funding panel.

### Out of scope for v1
- Full jurisdiction-specific tax advisory logic.
- Brokerage-grade accounting integrations.
- Advanced derivatives strategy automation.

### Success metrics (launch + 90 days)
- D30 post-launch: >=200 signups, >=60 weekly active.
- D60: >=20 paying users, import success >=90% for supported sources.
- D90: >=50 paying users, support response median <12 hours.
- Reconciliation quality: >=98% pass rate on internal regression fixture set.

### Kill/Pivot triggers
- By D90: paying users <15 or reconciliation pass rate <95% -> restrict to "export assistant" vertical only.
- Support tickets per active user >0.30/week for two weeks -> freeze feature expansion and reduce complexity.

---

## Legal + Compliance Operating Rules

### Product copy policy
- Every landing page includes explicit "not advice" and risk disclosures.
- Risk product labels use "risk level", "confidence", and "factors", never "safe/unsafe guarantee".
- Tax-related UX uses "assistant/export tooling" wording, not legal or tax advice wording.

### Data use policy
- Only ingest data from terms-compliant APIs/sources.
- Keep source attribution for derived signals.
- Remove or rotate any source immediately if terms/access model changes.

### Promotion channel constraints
- Paid crypto ads may require certification or be region-restricted; organic distribution is primary.
- Launch campaigns avoid upvote manipulation or incentivized ranking behavior on launch platforms.

---

## Security + Data Protection Baseline

### Secret and access control
- Secrets only in environment variables/secret manager.
- No secrets in repo, logs, or analytics events.
- Admin accounts require MFA.
- Principle of least privilege for DB/API tokens.

### Data handling
- Store only necessary user data.
- Encrypt in transit (TLS) and rely on managed at-rest encryption.
- Redact sensitive identifiers in logs when possible.
- Default retention: 30-day app logs, 90-day audit trail for billing/support events.

### Backup and recovery
- Daily database backups.
- Weekly restore test to verify backup integrity.
- Recovery objective baseline: RPO <=24h, RTO <=4h for MVP stages.

---

## Operations + Support Model

### Incident severity
- Sev-1: service unavailable or critical data corruption risk.
- Sev-2: major feature degraded, workaround exists.
- Sev-3: minor bug or non-critical degradation.

### Response targets
- Sev-1 acknowledge <=15 min, mitigation start <=30 min.
- Sev-2 acknowledge <=2 hours.
- Sev-3 triage <=1 business day.

### Team rotation
- Weekly primary owner for alerts/incidents.
- Secondary owner handles backup and user communication.
- Post-incident note recorded within 24 hours for Sev-1/Sev-2.

---

## Analytics + Decision Dashboard Baseline

### Mandatory events (all products)
- `signup_started`, `signup_completed`
- `first_value_reached` (first alert consumed, first API call, first PnL run)
- `subscription_started`, `subscription_canceled`
- `error_user_visible`, `support_contacted`

### Weekly review pack (single dashboard)
- Acquisition: new users, channel source mix.
- Activation: time-to-first-value.
- Revenue: MRR, conversion, churn.
- Reliability: uptime, incident count, alert/API latency.
- Quality: false-positive rate, support load.

---

## Stage Gates (Required Before Moving Forward)

### Gate A: Start Product 1 build
- This document accepted.
- Provider accounts active (Helius, Supabase, Cloudflare, Telegram).
- Baseline disclaimers and terms pages drafted.

### Gate B: Start Product 2 build
- Product 1 has >=25 paid users.
- Product 1 churn <=15% for 30 days.
- Product 1 uptime >=99% in the last 30 days.

### Gate C: Start Product 3 build
- Combined portfolio MRR >=$2,000 for 30-day rolling window.
- Support load manageable (<40 inbound tickets/month total).
- Shared data pipeline stable (no Sev-1 in prior 30 days).

### Gate D: Scale paid acquisition
- Organic conversion baseline proven (at least 2 consecutive months of positive net MRR).
- Compliance review completed for chosen ad channels and geographies.

---

## Final Go Decision
- Portfolio is planning-ready with a complete baseline.
- Next step is to create detailed execution plans per product in sequence:
  1. Product 1 execution plan
  2. Product 2 execution plan
  3. Product 3 execution plan

## Source references used for this baseline
- `https://www.helius.dev/pricing`
- `https://www.alchemy.com/pricing`
- `https://docs.birdeye.so/docs/pricing`
- `https://supabase.com/docs/guides/platform/billing-on-supabase`
- `https://workers.cloudflare.com/pricing`
- `https://core.telegram.org/bots/faq`
- `https://support.google.com/adspolicy/answer/14009787`
- `https://docs.rapidapi.com/docs/monetizing-your-api-on-rapidapicom`
- `https://blog.postman.com/increasing-adoption-of-an-api-with-a-public-workspace/`
- `https://blog.postman.com/announcing-public-workspace-metrics/`
