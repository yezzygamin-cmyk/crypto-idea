---
name: Product1 Execution Plan
overview: Build and launch Product 1 (Meme Intel Alerts Hub) as a Telegram-first Solana alert product with a lightweight web surface, using the baselines already defined in the portfolio docs and validated against current provider/platform documentation.
todos:
  - id: p1-phase0-foundation
    content: Set up Product 1 codebase scaffold, env model, CI, and initial DB schema.
    status: pending
  - id: p1-phase1-ingestion
    content: Implement webhook ingestion with auth checks, idempotency, and normalized event storage.
    status: pending
  - id: p1-phase2-rules
    content: Build deterministic alert rule engine with confidence/severity and suppression controls.
    status: pending
  - id: p1-phase3-delivery
    content: Implement Telegram publisher and web alert history with free/pro gating.
    status: pending
  - id: p1-phase4-monetization-ops
    content: Add billing, onboarding funnel, observability dashboards, and incident runbook.
    status: pending
  - id: p1-phase5-softlaunch
    content: Run controlled soft launch, gather feedback, and iterate based on measured quality.
    status: pending
  - id: p1-testing
    content: Execute unit, integration, resilience, and UAT test suites for MVP readiness.
    status: pending
  - id: p1-launch-gates
    content: Validate reliability, quality, and commercial launch gates before public rollout.
    status: pending
isProject: false
---

# Product 1 Execution Plan

## Scope Lock

Use these documents as fixed inputs:

- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/products.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/products.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/planning-readiness.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/planning-readiness.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/promotion-playbook.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/promotion-playbook.md)

In-scope MVP capabilities:

- Whale wallet movement alerts
- Launch/listing alerts
- Unlock/vesting shock alerts
- Telegram delivery + simple web history page
- Free tier + paid tier gating

Out of scope for this first plan:

- Auto trading/execution
- Portfolio accounting/tax logic
- Heavy ML ranking

## Architecture Blueprint

```mermaid
flowchart LR
trackedWallets[TrackedWallets] --> heliusWebhook[HeliusWebhooks]
heliusWebhook --> ingestApi[IngestAPI]
ingestApi --> rawEvents[(raw_events)]
ingestApi --> dedupeStore[(event_dedupe)]
rawEvents --> ruleEngine[RuleEngine]
ruleEngine --> scoredAlerts[(scored_alerts)]
scoredAlerts --> telegramPublisher[TelegramPublisher]
scoredAlerts --> webApi[WebDashboardAPI]
telegramPublisher --> telegramUsers[TelegramUsers]
webApi --> webUsers[WebUsers]
```



Design constraints for implementation:

- Ingestion must be idempotent (Helius retries/duplicates expected).
- Delivery must respect Telegram throughput limits and include backoff/retry behavior.
- Alert generation and delivery metrics must be observable from day 1.

## Implementation Stages

### Stage 0 - Foundation

Build steps:

- Create minimal monorepo scaffold for API/worker/bot/web and shared packages.
- Define environment model (`.env.example`) and secret handling policy.
- Set up CI checks (lint, test, typecheck) and baseline structured logging.
- Create DB schema for watchlists, events, alerts, subscriptions, delivery logs.

Done criteria:

- Repo boots locally with one command per service.
- DB migrations run cleanly in a fresh environment.
- Health endpoints for API and worker return expected status.

### Stage 1 - Ingestion and Normalization

Build steps:

- Implement webhook endpoint and verification header checks.
- Build idempotency guard keyed by transaction signature + event type.
- Normalize incoming events to canonical schema (`raw_events` + parsed fields).
- Add reconciliation job for missed/late provider events.
- Route malformed payloads to a dead-letter path with operator visibility.

Done criteria:

- Duplicate webhook replay does not create duplicate alerts.
- Ingest pipeline handles malformed payloads without process crashes.
- End-to-end ingest latency and failure counters are visible in metrics.

### Stage 2 - Rules and Scoring

Build steps:

- Implement deterministic rule engine for:
  - whale movement
  - launch/listing
  - unlock shock
- Add confidence and severity labels to each alert.
- Add suppression controls (cooldowns, repeated-wallet spam, low-signal filters).
- Add rule versioning so score/output changes are auditable.

Done criteria:

- Rules produce stable outputs on fixture test set.
- Manual quality review queue exists for high-impact alerts.
- Actionable-rate tracking is available for each alert family.

### Stage 3 - Delivery Surfaces and Entitlements

Build steps:

- Implement Telegram publisher with queue, retry, and flood-limit handling.
- Implement web read API and simple alert history/watchlist UI.
- Add user plan gating (free delay vs pro immediacy and premium channels).
- Add audit logging for send attempts and final delivery status.

Done criteria:

- Same alert appears in Telegram and web history from one source event.
- Delivery retries recover transient failures without duplicate sends.
- Free/pro gating is enforced and integration-test covered.

### Stage 4 - Monetization and Operations Hardening

Build steps:

- Add billing integration and subscription-state synchronization.
- Add onboarding funnel: waitlist/signup -> trial -> paid.
- Add incident runbook, alert routing, and primary/secondary operator ownership.
- Add recurring QA checklist for feed health and false-positive review.

Done criteria:

- Paid upgrade flow works in sandbox and production-like environment.
- Sev-1 alerting routes to operator channels with escalation metadata.
- Uptime and delivery dashboards support go/no-go decisions.

### Stage 5 - Launch Readiness and Rollout

Build steps:

- Launch to controlled cohort (first users + partner groups).
- Run promotion loops from playbook (X proof posts, Telegram proof posts, referrals).
- Collect structured feedback and prioritize by impact and recurrence.
- Execute all launch gates below and resolve any failed gate before GA.

Done criteria:

- No open Sev-1/Sev-2 defects in release candidate.
- Quality and conversion metrics meet launch minimums.
- Documented go/no-go decision is approved by both owners.

## Launch Gates (Must Pass)

- Reliability:
  - API/web availability >=99.0% during release-candidate soak validation.
  - Alert delivery success >=98.0% across validation sample.
- Product quality:
  - Actionable-rate from manual review >=70%.
  - p95 alert latency <=20s for primary feed path.
- Commercial:
  - At least 10 paid users from soft-launch cohort.
  - Trial-to-paid conversion measured and non-zero.

If any gate fails, run a stabilization backlog, re-test failed gates, and block public rollout until all gates pass.

## Testing Strategy

- Unit tests:
  - parser normalization
  - rule evaluation
  - plan gating
- Integration tests:
  - webhook ingest -> dedupe -> rule engine -> Telegram send
- Resilience tests:
  - duplicate events
  - provider timeout
  - Telegram 429 handling
- UAT checklist:
  - operator creates watchlist
  - event triggered
  - alert appears correctly in Telegram and web

## Metrics Dashboard (first version)

- Acquisition: signups/day, source channel
- Activation: time-to-first-alert
- Engagement: weekly active users, alert click-through
- Monetization: trial starts, free->paid, churn
- Reliability: delivery success %, p95 latency, ingestion failures
- Quality: actionable-rate, suppressed-noise ratio

## Risks and Mitigations

- Provider outages or quota limits:
  - Mitigation: dual-provider fallback + usage alarms + graceful degradation.
- Duplicate/out-of-order events:
  - Mitigation: idempotency keying and reconciliation jobs.
- Telegram flood limits:
  - Mitigation: queue-based publisher, throttling, retry-after handling.
- Signal noise reducing trust:
  - Mitigation: strict suppression, confidence labels, weekly rule tuning.

## Execution Artifacts to Produce During Build

- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product1-architecture.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product1-architecture.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product1-runbook.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product1-runbook.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product1-metrics.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product1-metrics.md)
- [c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product1-launch-checklist.md](c:/Users/Justas/Desktop/Docs/Python/crypto/crypto-idea/docs/product1-launch-checklist.md)

## Final Completion Checklist

- Ingestion, rule engine, and delivery flows pass end-to-end integration tests.
- Telegram + web surfaces show identical alert payloads for the same source event.
- Free/pro entitlement checks are enforced in API, worker, and UI flows.
- Billing lifecycle (trial, upgrade, renewal, cancellation) updates access correctly.
- Dashboards and runbooks are complete and usable by the operating team.
- All launch gates pass with evidence attached in launch checklist artifact.

## External Accuracy Notes Used in Planning

- Helius webhooks: retries/duplicates, 100k addresses via API, and credit model.
- Telegram bot FAQ: bulk messaging constraints and anti-flood behavior.
- Cloudflare Workers docs: cron trigger behavior, propagation timing, and account limits.

