---
name: Product 2 Execution Plan
overview: Build and launch Product 2 (Risk Guard API) as an API-first token risk scoring service with deterministic explainability, key/quota controls, and concrete completion gates.
todos:
  - id: p2-stage0-foundation
    content: Set up Product 2 repository modules, environment model, CI checks, and base schema.
    status: pending
  - id: p2-stage1-ingestion
    content: Implement token feature ingestion for metadata, concentration, liquidity, unlock, and wallet-behavior signals.
    status: pending
  - id: p2-stage2-scoring
    content: Implement deterministic scoring model and explainability payload with versioned factor outputs.
    status: pending
  - id: p2-stage3-api-entitlements
    content: Ship risk scoring API endpoints with API keys, rate limits, caching, and plan-based quotas.
    status: pending
  - id: p2-stage4-dashboard-distribution
    content: Ship manual-check dashboard, API docs, and public distribution assets.
    status: pending
  - id: p2-stage5-hardening-launch
    content: Complete quality hardening, run launch gates, and release with runbook coverage.
    status: pending
isProject: false
---

# Product 2 Execution Plan: Risk Guard API

## Scope Lock

Use these documents as fixed inputs:

- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/products.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/products.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/planning-readiness.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/planning-readiness.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/promotion-playbook.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/promotion-playbook.md)

In-scope v1 capabilities:

- Token risk endpoint: token mint in, risk score and factor breakdown out.
- Deterministic scoring model with explicit factor weights.
- API keys, quotas, and rate limits by plan.
- Lightweight dashboard for manual token checks and score history.
- Explainability payload that shows why a token is high/low risk.

Out of scope for v1:

- Guarantee language such as "safe token" claims.
- Full chain-wide ML behavior model.
- Automated compliance certification positioning.
- Trading execution or bot order placement.

## Product Definition

Product 2 is an API-first decision-support service for token risk screening.

Primary users:

- Bot builders who need pre-trade risk checks.
- Trading communities that need instant token vetting.
- Dashboards that need an embeddable risk endpoint with explainable factors.

Positioning:

- "Risk analysis with transparent factors."
- Never "safety guarantee."

## Architecture Blueprint

```mermaid
flowchart LR
providerA[On-chain Providers] --> ingestWorkers[Feature Ingest Workers]
providerB[Market/Liquidity Providers] --> ingestWorkers
providerC[Unlock/Calendar Sources] --> ingestWorkers
ingestWorkers --> featureStore[(token_features)]
featureStore --> scoringEngine[Risk Scoring Engine]
scoringEngine --> scoreStore[(risk_scores)]
scoreStore --> explainability[(factor_breakdowns)]
explainability --> apiService[Risk API Service]
apiService --> dashboard[Manual Check Dashboard]
apiService --> clients[External API Clients]
apiService --> observability[Observability + Alerts]
```

Design constraints:

- Score requests must be idempotent and reproducible on replay.
- Every score must include factor-level evidence and confidence metadata.
- Cached responses must expose freshness so clients can reason about staleness.
- All external provider failures must degrade gracefully with explicit fallback flags.

## Data Sources and Feature Contracts

### Token and Transaction Inputs

- Primary: Helius transaction and asset APIs.
- Fallback: direct Solana RPC lookups for critical contract/account fields.

Required extracted features:

- Mint/freeze authority state.
- Program ownership and upgradeability indicators.
- Recent transaction density and abnormal transfer patterns.

### Holder and Liquidity Inputs

- Primary: market/liquidity provider for pool depth and pair health.
- Fallback: on-chain pool account snapshots when provider data is stale.

Required extracted features:

- Top holder concentration and holder distribution skew.
- Liquidity depth and effective slippage risk markers.
- LP ownership concentration and lock visibility where available.

### Unlock and Supply Pressure Inputs

- Primary: on-chain lock/vesting data where observable.
- Secondary: curated unlock event registry with source attribution.

Required extracted features:

- Upcoming unlock ratio vs circulating supply.
- Proximity and magnitude of unlock pressure events.
- Confidence flag for incomplete unlock data coverage.

### Wallet Behavior Inputs

- Primary: internal heuristics from transaction graph patterns.

Required extracted features:

- Sniper-like burst participation patterns.
- Insider-like early concentration behavior.
- Rapid inflow/outflow behavior linked to token launch windows.

## Deterministic Scoring Model (v1)

### Score Semantics

- `risk_score`: integer `0-100`, where higher means higher risk.
- `risk_level` mapping:
  - `0-24`: low
  - `25-49`: moderate
  - `50-74`: high
  - `75-100`: critical
- `confidence`: `low`, `medium`, `high` based on feature coverage and freshness.

### Factor Weights

- `contract_control_risk`: 25%
- `liquidity_exit_risk`: 25%
- `holder_concentration_risk`: 20%
- `unlock_pressure_risk`: 20%
- `wallet_behavior_risk`: 10%

Formula:

`risk_score = round(sum(factor_score * factor_weight))`

Where each `factor_score` is independently calculated in `0-100`.

### Factor Rules (Concrete)

`contract_control_risk`:

- Add risk when mint or freeze authority remains active.
- Add risk when upgrade authority is unknown or recently changed.
- Add risk when metadata/social links are missing or low quality.

`liquidity_exit_risk`:

- Add risk when pool depth is below configured minimum threshold.
- Add risk when LP ownership is highly concentrated.
- Add risk when liquidity changed sharply during short windows.

`holder_concentration_risk`:

- Add risk when top holder share (excluding known pools) exceeds threshold.
- Add risk when holder distribution is heavily skewed to small insider cluster.
- Add risk when new concentration spikes appear after launch.

`unlock_pressure_risk`:

- Add risk when near-term unlock size exceeds configured supply ratio.
- Add risk when unlock schedule confidence is low or partially known.
- Add risk when clustered unlock events are detected.

`wallet_behavior_risk`:

- Add risk for rapid coordinated buy/sell behavior in tagged cohorts.
- Add risk for repeated launch-window sniper signatures.
- Add risk when suspicious wallet cohort overlap crosses threshold.

## Explainability Payload Contract

Each score response must include:

- Factor score and weight.
- Top contributing reasons (human-readable).
- Evidence pointers (feature IDs and source timestamps).
- Data freshness and confidence flags.
- `score_version` for deterministic replay.

## API Contract Baseline

### Authentication and Quotas

- Header auth: `Authorization: Bearer <api_key>`.
- Plan tiers:
  - Free: low quota, dashboard access, delayed burst allowance.
  - Starter ($29): higher quota and faster burst handling.
  - Pro ($99): highest quota, priority queue, and webhook callbacks.

Default rate limits:

- Free: `30 req/min`, `3,000 req/day`.
- Starter: `120 req/min`, `30,000 req/day`.
- Pro: `300 req/min`, `150,000 req/day`.

### Endpoint Set

- `POST /v1/risk/score`
  - Input: token mint and optional context.
  - Output: score, level, factors, confidence, freshness metadata.
- `GET /v1/risk/score/{score_id}`
  - Output: immutable historical score payload.
- `GET /v1/token/{token_mint}/latest`
  - Output: latest score summary and factor trend delta.
- `GET /v1/health`
  - Output: service and provider dependency health.

### Error Model

- `400`: invalid input.
- `401`: invalid or missing API key.
- `403`: key disabled or plan restrictions.
- `404`: token or score record not found.
- `429`: rate limit exceeded (includes retry-after metadata).
- `503`: dependency degraded (includes fallback_state indicator).

### Example Response Shape

```json
{
  "token_mint": "So11111111111111111111111111111111111111112",
  "risk_score": 67,
  "risk_level": "high",
  "confidence": "medium",
  "score_version": "v1.0.0",
  "computed_at": "2026-03-02T18:15:00Z",
  "freshness_seconds": 42,
  "factors": [
    {
      "id": "holder_concentration_risk",
      "score": 82,
      "weight": 0.2,
      "reasons": ["top_10_non_pool_holders_above_threshold"]
    }
  ],
  "fallback_state": "none"
}
```

## Data Model (v1)

Core tables:

- `tokens`
- `token_features`
- `risk_scores`
- `factor_breakdowns`
- `provider_snapshots`
- `api_keys`
- `api_key_usage_counters`
- `plan_subscriptions`
- `score_requests`
- `manual_reviews`
- `audit_events`

Integrity rules:

- `risk_scores` are immutable after creation.
- `factor_breakdowns` always reference explicit `score_version`.
- Every request record stores key ID, plan, and quota decision.
- Manual review edits are append-only and fully audited.

## Security, Compliance, and Copy Policy

- Product copy must use "risk level", "confidence", and "factors".
- Product copy must not use "safe", "guaranteed", or equivalent certainty claims.
- Logs must redact secrets and user-identifying data where possible.
- API keys must be hashed at rest and shown in full only at creation.
- Dashboard and docs must include:
  - "Informational only. Not financial, legal, or investment advice."
  - "Scores are probabilistic and should be combined with independent review."

## Implementation Stages

### Stage 0 - Foundation

Build steps:

- Scaffold API service, worker service, and dashboard module.
- Define environment model (`.env.example`) and secret policy.
- Create baseline schema and migrations for score data and API access.
- Add CI checks (lint, test, typecheck) and baseline observability.

Done criteria:

- Services boot locally with one command each.
- Migrations run cleanly in fresh database.
- Health checks and structured logs are available.

### Stage 1 - Feature Ingestion

Build steps:

- Implement token metadata and authority extraction pipeline.
- Implement holder concentration and distribution feature jobs.
- Implement liquidity/pool feature jobs with fallback path.
- Implement unlock/supply pressure feature ingestion and confidence scoring.
- Implement wallet-behavior feature extraction heuristics.

Done criteria:

- Feature pipeline populates all five factor families for pilot token set.
- Missing provider data produces explicit fallback and confidence flags.
- Re-running same ingest input yields deterministic feature records.

### Stage 2 - Scoring Engine and Explainability

Build steps:

- Implement factor calculators with configurable threshold tables.
- Implement weighted score aggregator and level mapping.
- Implement explainability generator with evidence pointers.
- Add score versioning and replay endpoint support.

Done criteria:

- Same token + same features always yields same score payload.
- Factor breakdowns explain every score movement.
- Replay validation passes on stored fixture corpus.

### Stage 3 - API Keys, Quotas, and Entitlements

Build steps:

- Implement API key issuance, rotation, revoke, and audit trail.
- Enforce plan-based rate limits and daily quotas.
- Add request caching with freshness metadata in response.
- Add billing/subscription state synchronization.

Done criteria:

- Disabled key cannot access protected endpoints.
- Quota and rate-limit behavior matches plan rules under load.
- Cache freshness is visible and test-covered.

### Stage 4 - Dashboard and Distribution Surface

Build steps:

- Implement manual token check dashboard UI.
- Add score history view and factor delta display.
- Publish API documentation with request/response examples.
- Publish Postman workspace and marketplace listing assets.

Done criteria:

- Manual checks reproduce API payload exactly.
- External tester can generate a key and complete first successful API call.
- Public docs are sufficient to integrate without manual handholding.

### Stage 5 - Hardening and Launch

Build steps:

- Add operational dashboards and incident alert routes.
- Run load, failure-injection, and replay regression tests.
- Execute pilot with real users and capture complaint/review loop.
- Resolve launch-gate failures and lock release candidate.

Done criteria:

- All launch gates below pass with evidence.
- No unresolved Sev-1 or data-integrity blockers remain.
- Runbook and ownership are complete for ongoing operations.

## Quality and Test Strategy

- Unit tests:
  - each factor calculator and threshold branch
  - score aggregation and level mapping
  - quota and rate-limit decisions
- Integration tests:
  - ingest -> features -> scoring -> API response
  - API keys and plan enforcement
  - billing state sync to entitlement checks
- Replay fixtures:
  - known low-risk, moderate-risk, high-risk, and critical-risk tokens
  - edge cases with missing data and stale-provider fallback
- Resilience tests:
  - provider timeout and partial outage handling
  - cache miss storm and burst traffic behavior
  - idempotent re-score under duplicate requests
- Manual QA:
  - review factor explanations for top-risk tokens
  - verify dashboard/API parity for sampled requests

## Launch Gates (Must Pass)

- Reliability:
  - API success rate >=99.5% on release-candidate validation traffic.
  - p95 latency <=1.5s uncached and <=400ms cached.
- Quality:
  - Score replay determinism = 100% on fixture corpus.
  - Manual review agreement with model direction >=70%.
  - Missing-data fallback is explicit in 100% of degraded responses.
- Commercial and usability:
  - At least 10 active pilot API keys with recurring usage.
  - At least 3 external integrations complete end-to-end test calls.
  - At least 5 paying accounts before broad rollout.

If any gate fails, block broad rollout, remediate, and rerun failed gates.

## Distribution and Monetization Execution

- Direct API docs site with quick-start guide and SDK examples.
- Public Postman collection and workspace with runnable examples.
- Marketplace listing with clear pricing and response examples.
- In-product upgrade prompts from Free -> Starter -> Pro based on usage.
- Changelog and status page links included in all API docs.

## Execution Artifacts to Produce During Build

- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product2-architecture.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product2-architecture.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product2-scoring-model.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product2-scoring-model.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product2-api-contract.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product2-api-contract.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product2-runbook.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product2-runbook.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product2-launch-checklist.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product2-launch-checklist.md)

## Risks and Mitigations

- Provider outages or quota limits:
  - Mitigation: fallback providers, cached last-good responses, dependency alerts.
- False positives reduce trust:
  - Mitigation: transparent factor payloads, manual review feedback loop, threshold tuning.
- Model drift from new market behavior:
  - Mitigation: versioned scoring rules and periodic calibration fixtures.
- Abuse and scraping pressure:
  - Mitigation: API key controls, burst limits, abuse heuristics, key revocation flow.
- Compliance messaging risk:
  - Mitigation: mandatory disclaimer copy in dashboard, docs, and API examples.

## Final Completion Checklist

- All five score factors are implemented with deterministic calculators.
- API contract is stable and documented with example requests/responses.
- Key management, rate limits, and quotas pass load and abuse tests.
- Dashboard reproduces API output and supports manual verification workflow.
- Observability, runbook, and incident routing are operating-ready.
- Every launch gate passes with recorded evidence in launch checklist artifact.

## External Accuracy Notes Used in Planning

- Helius API docs for transaction and asset data behavior.
- Telegram and docs/distribution references from workspace planning baselines.
- API distribution patterns from Postman and marketplace publishing guidance.
