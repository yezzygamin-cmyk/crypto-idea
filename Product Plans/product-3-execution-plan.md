# Product 3 Execution Plan: Trader Ops Console (Complete, No Open Items)

## Purpose
Define a complete execution baseline for Product 3 (`Trader Ops Console`) so implementation can start without unresolved scope, architecture, or process questions.

## Context Alignment
- Portfolio sequence remains: Product 1 -> Product 2 -> Product 3.
- Product 3 starts only after Gate C conditions in `planning-readiness.md` are met.
- This plan is implementation-focused and does not provide legal, tax, or investment advice.

## Final Product Definition
Product 3 is a trader operations dashboard that combines:
- Multi-wallet transaction history and portfolio state.
- Realized and unrealized PnL (FIFO analytics model).
- Basis and funding opportunity panel.
- Tax export assistant (transaction exports plus review workflow).

The product target is active multi-wallet traders who need one operational surface for performance tracking and export-ready records.

## Locked Decisions (No Open Items)
- Runtime stack: TypeScript + Node.js + Supabase Postgres + Redis-compatible cache.
- Ingestion priority: Solana wallets first via Helius enhanced transaction history.
- CEX derivatives feed for funding/basis panel: CCXT unified endpoints.
- PnL lot method in app analytics: wallet-scoped FIFO.
- Tax feature positioning: export assistant only, not final tax liability computation.
- Data model source of truth: normalized event ledger with immutable raw transaction archive.
- UI scope: single workspace, multiple wallets, one base currency (`USD`) in v1.
- Launch scope: read-only analytics and exports, no trading execution and no key custody.
- Reliability target: `>=99.0%` monthly app/API availability.
- Support target: median first response `<12h` after launch.

## Scope for v1

### In Scope
- User auth, workspace creation, wallet linking (public wallet addresses only).
- Historical backfill for linked wallets and incremental sync.
- Normalized transaction timeline with event tags.
- FIFO realized/unrealized PnL views by wallet, token, and time range.
- Basis/funding panel with exchange-level spread snapshots and alerts.
- CSV export assistant with validation and correction flow.
- Manual correction tags for classification overrides before export.
- Activity/audit trail for user changes to classifications and overrides.

### Out of Scope
- Tax advice, jurisdiction-specific filing guarantees, auto-generated tax forms.
- Full jurisdiction-specific rules engines (for example HMRC pooled cost engine).
- Brokerage execution, copy-trading, auto-rebalancing, or order placement.
- Custodial wallet handling, private-key storage, or transaction signing.
- Mobile app native clients in v1.

## Functional Requirements

### 1) Onboarding and Wallet Import
- User signs up and creates one workspace.
- User adds one or more Solana wallet addresses.
- System validates address format and starts background backfill.
- UI shows sync state (`queued`, `syncing`, `ready`, `error`) per wallet.

Acceptance criteria:
- Wallet validation failure rate for valid addresses is `<1%`.
- 90% of wallets with <=10k tx history complete initial sync in <=20 minutes.

### 2) Normalized Event Ledger
- Every raw transaction is stored unchanged.
- Every raw transaction maps to one or more normalized events.
- Event types in v1:
  - `trade`
  - `transfer_in`
  - `transfer_out`
  - `fee`
  - `airdrop`
  - `staking_reward`
  - `nft_buy`
  - `nft_sell`
  - `unknown_review_required`
- Unknown events are surfaced for manual classification.

Acceptance criteria:
- >=98% of fixture transactions map to expected event type(s).
- Unknown event share is <=8% after first classifier pass on pilot dataset.

### 3) PnL Engine (FIFO Analytics)
- Cost basis tracked per wallet and asset using FIFO lots.
- Realized PnL generated on disposals.
- Unrealized PnL uses latest available price snapshot.
- Transfers between user wallets do not create realized PnL.

Acceptance criteria:
- Regression fixture reconciliation pass rate >=98%.
- Re-run on same dataset yields deterministic identical results.

### 4) Basis/Funding Panel
- Pull perp funding rates via CCXT for configured exchanges/symbols.
- Compute spot-perp and perp-perp spread snapshots.
- Show positive carry opportunities with risk notes.
- Alert thresholds configurable per symbol.

Acceptance criteria:
- Funding snapshots refresh every <=5 minutes in active market windows.
- Alert duplication rate <=2% per symbol per 24h.

### 5) Tax Export Assistant
- Export normalized transactions to canonical CSV.
- Include quality flags and review status for each row.
- Support pre-export correction flow and lock export version history.
- Provide guidance text clarifying export is informational assistant output.

Acceptance criteria:
- Export job success rate >=99%.
- 100% exports include metadata headers (timezone, generated_at, workspace_id).

## Data Sources and Integration Contracts

### Solana Transaction Data
- Primary: Helius Enhanced Transactions by address endpoint.
- Backfill strategy: reverse-chronological pages to completion cursor.
- Incremental sync: polling with last-seen signature cursor.
- Fallback: Helius parse endpoint for signature reprocessing when needed.

### Pricing and Valuation Inputs
- Primary token valuation feed: Birdeye market data where available.
- Secondary fallback: inferred swap-implied prices from normalized trade events.
- Final fallback: last-known price carry-forward with staleness flag.

### Funding/Basis Inputs
- CCXT unified methods:
  - `fetchFundingRate`
  - `fetchFundingRates`
  - `fetchFundingRateHistory`
- Exchange connector whitelist in v1: Binance, Bybit, OKX.

## Data Model (v1)

### Core Tables
- `users`
- `workspaces`
- `workspace_members`
- `wallets`
- `sync_jobs`
- `raw_transactions`
- `normalized_events`
- `price_points`
- `fifo_lots`
- `fifo_disposals`
- `pnl_snapshots`
- `funding_snapshots`
- `basis_snapshots`
- `manual_overrides`
- `export_jobs`
- `export_rows`
- `audit_events`

### Data Integrity Rules
- `raw_transactions` are immutable after insert.
- `normalized_events` are versioned; newer normalization does not delete history.
- Manual override requires reason code and user ID.
- Export rows are tied to explicit export job version.

## Calculation and Classification Rules

### Event Classification Priority
1. Deterministic parser rules from transaction structure.
2. Program ID and token movement heuristics.
3. Manual override path for unresolved cases.

### FIFO Rules
- FIFO is applied per `workspace_id + wallet_id + asset_mint`.
- Disposal consumes earliest open lots first.
- Acquisition fees are capitalized into lot basis where attributable.
- Disposal transaction costs reduce proceeds where attributable.
- Same-workspace wallet transfer creates lot move, not disposal event.

### PnL Formulas
- Realized PnL = disposal proceeds - allocated basis - disposal costs.
- Unrealized PnL = current mark value - remaining lot basis.
- Portfolio totals aggregate by wallet then workspace.

### Basis/Funding Signals
- Spot-perp basis (`annualized`) = `(perp_mark - spot_mark) / spot_mark * (365 / days_to_settlement_proxy)`.
- Funding carry estimate = funding_rate * expected intervals per day.
- Signal status:
  - `observe`
  - `candidate`
  - `actionable`
- Status thresholds are fixed defaults in v1 and user-adjustable within safe bounds.

## Export Specification

### Canonical CSV Schema
Columns:
- `workspace_id`
- `wallet_id`
- `tx_hash`
- `event_id`
- `event_time_utc`
- `event_type`
- `sent_amount`
- `sent_asset`
- `received_amount`
- `received_asset`
- `fee_amount`
- `fee_asset`
- `unit_price_usd`
- `gross_value_usd`
- `net_value_usd`
- `classification_status`
- `override_applied`
- `notes`

### Export Validation Rules
- Timestamps are ISO-8601 UTC.
- Numeric fields use period decimal separator.
- Empty numeric values are blank, never string placeholders.
- Every row references a source transaction hash and event ID.
- Export file includes top-of-file metadata comment rows.

## User Experience Flows

### Primary Flow A: First Value
1. User links wallet.
2. System backfills history.
3. Dashboard shows first PnL snapshot and top asset movers.
4. User opens transaction ledger and confirms classifications.
5. User exports first CSV.

### Primary Flow B: Ongoing Operations
1. Daily sync refresh runs.
2. User checks PnL change and funding panel.
3. User applies corrections on flagged rows.
4. User exports updated period CSV.

### UX Rules
- Every calculated metric has tooltip definition.
- Every risk-sensitive panel includes "not advice" inline disclosure.
- Unknown classifications are never hidden; they are always visible with resolution actions.

## Security, Compliance, and Copy Policy
- No private keys, seed phrases, or signing permissions are collected.
- Secrets stored only in environment or managed secret stores.
- Logs exclude sensitive tokens and redact identifiable fields when possible.
- Mandatory copy in app footer:
  - "Informational only. Not financial, legal, tax, or investment advice."
  - "Outputs may contain errors and require user review before filing."
- Jurisdiction note in export flow:
  - "Tax rules vary by country and may require methods other than FIFO."

## Execution Stages

### Stage 0 - Foundations
Build steps:
- Repo/module setup for Product 3 services.
- DB schema migration set v1.
- Auth/workspace/wallet CRUD.
- Initial sync job framework.

Done criteria:
- New workspace can be created and at least one wallet can be linked.
- Core schema migrations apply cleanly in a fresh environment.

### Stage 1 - Ingestion and Raw Storage
Build steps:
- Helius backfill + incremental sync workers.
- Raw transaction storage and retry policy.
- Sync state UI and error handling.

Done criteria:
- Wallet sync reaches `ready` for supported pilot wallets.
- Raw transaction archive is queryable and immutable.

### Stage 2 - Normalization Engine
Build steps:
- Deterministic classifier implementation.
- Event ledger and unknown review queue.
- First regression fixture pack.

Done criteria:
- Fixture reconciliation meets classification target defined below.
- Unknown events are visible to operators for manual review.

### Stage 3 - FIFO and PnL Core
Build steps:
- FIFO lot tracking and disposal allocator.
- Realized/unrealized PnL aggregations.
- PnL dashboard v1 views.

Done criteria:
- PnL outputs are deterministic on repeated runs of same dataset.
- Multi-wallet transfer path avoids false disposal realization.

### Stage 4 - Funding/Basis Panel
Build steps:
- CCXT connectors and symbol mapping.
- Snapshot jobs and alert engine.
- Basis/funding UI panel.

Done criteria:
- Funding snapshots update on configured interval.
- Alert dedupe behavior stays within launch threshold.

### Stage 5 - Export Assistant
Build steps:
- Canonical CSV generation and job queue.
- Validation, metadata headers, and download UX.
- Manual override workflow and audit trail.

Done criteria:
- Export outputs match schema and validation rules in this document.
- Every export includes version metadata and audit records.

### Stage 6 - Hardening and Launch
Build steps:
- Performance profiling and query optimization.
- Failure-injection tests for sync and exports.
- SLO dashboard and incident runbook.
- Closed beta and metrics review against launch gates.

Done criteria:
- All launch gates pass.
- No unresolved Sev-1 incidents or data-integrity blockers remain.

## Ownership Model (2-Person Team + Agent)
- Engineering owner:
  - Backend services, schema, reliability, deployment.
  - FIFO/PnL correctness and integration orchestration.
- Domain/distribution owner:
  - Classification QA, funding watchlists, user interviews, onboarding copy.
  - Pilot recruitment and support triage.
- Agent support:
  - Test fixture generation, docs, scripts, and implementation accelerators.

## Quality Plan

### Automated Tests
- Unit tests:
  - Classifier rules.
  - FIFO lot allocation.
  - PnL formula calculations.
- Integration tests:
  - Wallet sync pipeline.
  - Export pipeline.
  - CCXT snapshot ingestion.
- Regression fixtures:
  - At least 300 transaction cases covering swaps, transfers, NFTs, rewards, and fees.

### Manual QA Scenarios
- Multi-wallet transfer without false disposal.
- High-volume wallet import (>10k tx).
- Unknown event correction and re-export.
- Missing price fallback behavior with staleness flags.

## Operational Runbook Baseline
- Incident levels:
  - Sev-1: sync pipeline down, export corruption risk, or data loss risk.
  - Sev-2: delayed sync, partial panel outage, or repeated job retries.
  - Sev-3: UI defects with available workaround.
- Monitoring:
  - Sync lag by wallet.
  - Normalization failure rate.
  - Export success/failure rate.
  - PnL compute duration and queue depth.
- Recovery targets:
  - RPO <=24h.
  - RTO <=4h.

## Launch Gates (All Required)
- Gate 1: End-to-end sync success >=95% in pilot wallets.
- Gate 2: Regression reconciliation >=98%.
- Gate 3: Export success rate >=99% on staging and pilot.
- Gate 4: Median support first response <12h in pilot.
- Gate 5: No unresolved Sev-1 incidents in release-candidate validation run.

## Post-Launch Scale Targets (Milestone Based)
- Milestone S1: >=200 signups and >=60 weekly active users.
- Milestone S2: >=20 paying users with import success >=90% for supported flows.
- Milestone S3: >=50 paying users while support ticket load stays <=0.30 per active user per week.

## Risk Register and Mitigations
- Data provider limits or outages:
  - Mitigation: cursor checkpoints, retries, and fallback providers.
- Classification drift due to new on-chain patterns:
  - Mitigation: weekly rule review and fast override system.
- Price-feed gaps:
  - Mitigation: valuation fallback chain with staleness flags.
- User trust risk from accounting discrepancies:
  - Mitigation: transparent event ledger, audit trail, and correction tools.
- Compliance messaging risk:
  - Mitigation: mandatory disclaimers in onboarding, dashboard, and exports.

## Completion Statement
This execution plan is complete and implementation-ready. Scope, architecture, calculations, delivery cadence, quality gates, and launch criteria are all defined with no unresolved items.

## External References Used
- Helius Enhanced Transactions API:
  - `https://www.helius.dev/docs/api-reference/enhanced-transactions/overview`
- CCXT documentation:
  - `https://docs.ccxt.com/README`
  - `https://github.com/ccxt/ccxt/wiki/Manual`
- IRS digital asset FAQs:
  - `https://www.irs.gov/individuals/international-taxpayers/frequently-asked-questions-on-digital-asset-transactions`
- HMRC cryptoassets manual:
  - `https://www.gov.uk/hmrc-internal-manuals/cryptoassets-manual`
- Koinly manual CSV guidance:
  - `https://support.koinly.io/en/articles/9489976-how-to-create-a-custom-csv-file-with-your-data`
- CoinLedger manual import guidance:
  - `https://help.coinledger.io/en/articles/6028758-universal-manual-import-template-guide`
