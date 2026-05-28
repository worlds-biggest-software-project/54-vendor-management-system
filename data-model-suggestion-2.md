# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Vendor Management System · Created: 2026-05-12

## Philosophy

The event-sourced model treats the complete history of every change as the primary source of truth. Instead of storing the current state of a vendor, contract, or purchase order in mutable rows, the system records an immutable, append-only stream of domain events: `VendorOnboardingInitiated`, `ComplianceCertificationUploaded`, `RiskScoreUpdated`, `PurchaseOrderApproved`, `ContractObligationExtracted`. The current state of any entity is derived by replaying its event stream. Read-optimised projections (materialised views) serve the UI and API queries, following the CQRS (Command Query Responsibility Segregation) pattern.

This architecture is directly motivated by EU DORA, GDPR, and ISO 31000 requirements that demand complete audit trails showing not just what the current vendor status is, but what it was at any point in time, who changed it, and why. Financial services firms subject to DORA must demonstrate continuous monitoring of ICT third-party risk with a full change history. The event-sourced model provides this natively: regulatory auditors can query "what was this vendor's risk tier on 15 March 2025?" by replaying events up to that timestamp, without maintaining a separate audit log table that might drift from the operational data.

The pattern is used in production at financial institutions (event-sourced ledgers), supply chain platforms (shipment tracking), and compliance systems (Chiron by Yields.io uses event sourcing for audit trails). It naturally supports the AI-native features in the project specification: continuous risk monitoring events, automated document verification events, and AI-extracted contract obligations all fit cleanly as domain events that update materialised risk scores and compliance dashboards.

**Best for:** Deployments in regulated industries (financial services, healthcare, defence) where complete audit trails are non-negotiable, temporal queries are required, and the organisation values being able to reconstruct the exact state of any entity at any historical point in time.

**Trade-offs:**
- (+) Complete, immutable audit trail is a first-class architectural feature, not a bolted-on log
- (+) Temporal queries ("what was vendor X's risk score on date Y?") are trivial
- (+) Natural fit for DORA, GDPR Article 28, and ISO 31000 compliance evidence
- (+) Event replay enables powerful analytics and AI training on change patterns
- (+) Write path is simple: validate command, emit event, done
- (+) Supports retroactive corrections without data loss (compensating events)
- (-) Read path requires materialised projections; stale reads possible during replay lag
- (-) Higher storage requirements (all events retained forever)
- (-) Event schema evolution is complex; requires versioning strategy from day one
- (-) Debugging requires event replay tools; standard SQL debugging is harder
- (-) ORM support is limited; most frameworks assume mutable rows
- (-) Team must learn event sourcing patterns; steeper onboarding curve

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 31000 | Risk lifecycle (identify/analyse/evaluate/treat/monitor) modeled as event types; full risk history available via replay |
| EU DORA | ICT arrangement events create complete change audit for regulatory reporting; temporal queries support point-in-time register snapshots |
| GDPR Article 28 | DPA lifecycle events (created/executed/renewed/terminated) provide provable compliance history |
| ISO 27001 | Certification events (uploaded/verified/expired/revoked) with timestamps enable audit evidence |
| SOC 2 Type II | Event-sourced control evidence — every compliance action is a timestamped, immutable event |
| UNSPSC | Category assignment events tracked as part of vendor lifecycle; category changes historically queryable |
| W3C Verifiable Credentials 2.0 | Credential presentation/verification events stored immutably |
| OFAC / EU Sanctions | Screening events with match results preserved as immutable records |

---

## Event Store (Core Infrastructure)

```sql
-- The single source of truth: an append-only event store
CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,               -- Aggregate root ID (vendor_id, contract_id, po_id, etc.)
    stream_type     VARCHAR(50) NOT NULL,         -- 'Vendor', 'Contract', 'PurchaseOrder', 'RiskAssessment'
    event_type      VARCHAR(100) NOT NULL,        -- e.g., 'VendorOnboardingInitiated', 'PurchaseOrderApproved'
    event_version   INTEGER NOT NULL,             -- Version within the stream (for optimistic concurrency)
    event_data      JSONB NOT NULL,               -- Event payload
    metadata        JSONB NOT NULL DEFAULT '{}',  -- Correlation ID, causation ID, user agent, IP
    organisation_id UUID NOT NULL,                -- Tenant isolation
    actor_id        UUID,                         -- User or system that caused the event
    actor_type      VARCHAR(20) NOT NULL DEFAULT 'user',  -- 'user', 'system', 'ai_agent', 'api_client'
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),  -- When the event happened in the real world
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),  -- When the event was stored (wall clock)
    UNIQUE (stream_id, event_version)            -- Optimistic concurrency control
) PARTITION BY RANGE (recorded_at);

-- Partition by month for performance
CREATE TABLE event_store_2026_01 PARTITION OF event_store
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE event_store_2026_02 PARTITION OF event_store
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... (auto-create partitions via pg_partman or similar)

CREATE INDEX idx_event_stream ON event_store(stream_id, event_version);
CREATE INDEX idx_event_org_type ON event_store(organisation_id, stream_type, occurred_at);
CREATE INDEX idx_event_type ON event_store(event_type, occurred_at);
CREATE INDEX idx_event_actor ON event_store(actor_id, occurred_at);

-- Snapshot table for performance: avoids replaying entire stream for long-lived aggregates
CREATE TABLE event_snapshot (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(50) NOT NULL,
    snapshot_version INTEGER NOT NULL,            -- Event version at snapshot time
    state_data      JSONB NOT NULL,               -- Serialised aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, snapshot_version)
);
```

### Event Type Catalogue

```sql
-- Registry of all known event types with their JSON schemas
CREATE TABLE event_type_registry (
    event_type      VARCHAR(100) PRIMARY KEY,
    stream_type     VARCHAR(50) NOT NULL,
    description     TEXT NOT NULL,
    schema_version  INTEGER NOT NULL DEFAULT 1,
    json_schema     JSONB NOT NULL,              -- JSON Schema for event_data validation
    is_deprecated   BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Example event types:
-- Vendor lifecycle:     VendorCreated, VendorUpdated, VendorApproved, VendorSuspended, VendorOffboarded
-- Onboarding:           OnboardingInitiated, DocumentRequested, DocumentUploaded, DocumentVerified, DocumentRejected
-- Risk:                 RiskAssessmentStarted, RiskFactorScored, RiskScoreCalculated, RiskTierChanged, SanctionsScreened
-- Compliance:           CertificationUploaded, CertificationVerified, CertificationExpired, DPAExecuted, DPAExpired
-- Contracts:            ContractDrafted, ContractSentForReview, ContractNegotiated, ContractSigned, ContractActivated,
--                       ObligationExtracted, ObligationDue, ObligationFulfilled, ContractExpired, ContractTerminated
-- Procurement:          POCreated, POSubmittedForApproval, POApproved, POSentToVendor, POAcknowledged,
--                       GoodsReceived, InvoiceReceived, ThreeWayMatchCompleted, ThreeWayMatchException, InvoicePaid
-- Performance:          ScorecardGenerated, NCRCreated, NCRResolved, PerformanceReviewCompleted
-- DORA:                 ICTArrangementRegistered, ICTArrangementUpdated, ICTArrangementReportedToAuthority
```

### Example Event Payloads

```sql
-- VendorCreated event_data example:
-- {
--   "legal_name": "Acme Cloud Services Ltd",
--   "trade_name": "Acme Cloud",
--   "tax_id": "GB123456789",
--   "tax_id_type": "VAT",
--   "country_code": "GB",
--   "payment_terms": "NET30",
--   "primary_contact": {
--     "first_name": "Jane",
--     "last_name": "Smith",
--     "email": "jane.smith@acmecloud.com"
--   }
-- }

-- RiskScoreCalculated event_data example:
-- {
--   "assessment_type": "continuous",
--   "inherent_risk_score": 72.5,
--   "residual_risk_score": 45.0,
--   "previous_residual_score": 38.0,
--   "risk_tier": "medium",
--   "factors": [
--     {"name": "financial_health", "weight": 0.25, "score": 55.0, "source": "external_feed"},
--     {"name": "cyber_security", "weight": 0.30, "score": 40.0, "source": "ai_analysis"},
--     {"name": "operational", "weight": 0.20, "score": 50.0, "source": "questionnaire"},
--     {"name": "geopolitical", "weight": 0.15, "score": 30.0, "source": "external_feed"},
--     {"name": "compliance", "weight": 0.10, "score": 45.0, "source": "certification_check"}
--   ],
--   "data_sources": ["bitsight", "news_feed", "financial_filings", "vendor_questionnaire"]
-- }

-- ThreeWayMatchCompleted event_data example:
-- {
--   "invoice_id": "inv-uuid",
--   "po_id": "po-uuid",
--   "receipt_id": "gr-uuid",
--   "match_result": "matched",
--   "lines": [
--     {
--       "po_line": 1, "po_qty": 100, "received_qty": 100, "invoiced_qty": 100,
--       "po_price": 25.00, "invoice_price": 25.00,
--       "price_variance_pct": 0.0, "qty_variance_pct": 0.0
--     }
--   ]
-- }
```

---

## Read-Side Projections (Materialised Views)

The command side writes events to `event_store`. The query side maintains denormalised projections optimised for specific read patterns. Projections are rebuilt by replaying events — they are disposable and can be reconstructed at any time.

### Projection Infrastructure

```sql
-- Tracks the position of each projection in the event stream
CREATE TABLE projection_checkpoint (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    status          VARCHAR(20) NOT NULL DEFAULT 'running',  -- 'running', 'rebuilding', 'paused', 'error'
    error_message   TEXT
);
```

### Vendor Current State Projection

```sql
CREATE TABLE v_vendor (
    id              UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    vendor_number   VARCHAR(50),
    legal_name      VARCHAR(500) NOT NULL,
    trade_name      VARCHAR(500),
    tax_id          VARCHAR(100),
    tax_id_type     VARCHAR(20),
    duns_number     VARCHAR(13),
    lei             VARCHAR(20),
    website         VARCHAR(500),
    status          VARCHAR(30) NOT NULL,
    risk_tier       VARCHAR(20),
    current_risk_score NUMERIC(5,2),
    payment_terms   VARCHAR(50),
    payment_method  VARCHAR(30),
    po_method       VARCHAR(30),
    currency_code   CHAR(3),
    primary_country_code CHAR(2),
    primary_contact_name VARCHAR(255),
    primary_contact_email VARCHAR(255),
    active_contracts_count INTEGER NOT NULL DEFAULT 0,
    open_pos_count  INTEGER NOT NULL DEFAULT 0,
    total_spend_ytd NUMERIC(15,2) DEFAULT 0,
    onboarded_at    TIMESTAMPTZ,
    last_risk_assessment_at TIMESTAMPTZ,
    last_event_at   TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_v_vendor_org ON v_vendor(organisation_id, status);
CREATE INDEX idx_v_vendor_name ON v_vendor(organisation_id, legal_name);
CREATE INDEX idx_v_vendor_risk ON v_vendor(organisation_id, risk_tier);
```

### Contract Current State Projection

```sql
CREATE TABLE v_contract (
    id              UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    vendor_id       UUID NOT NULL,
    vendor_name     VARCHAR(500),
    contract_number VARCHAR(100),
    title           VARCHAR(500) NOT NULL,
    contract_type   VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL,
    parent_contract_id UUID,
    effective_date  DATE,
    expiry_date     DATE,
    auto_renew      BOOLEAN,
    renewal_notice_days INTEGER,
    total_value     NUMERIC(15,2),
    currency_code   CHAR(3),
    owner_name      VARCHAR(255),
    obligations_count INTEGER NOT NULL DEFAULT 0,
    overdue_obligations_count INTEGER NOT NULL DEFAULT 0,
    versions_count  INTEGER NOT NULL DEFAULT 0,
    signatories_signed INTEGER NOT NULL DEFAULT 0,
    signatories_total INTEGER NOT NULL DEFAULT 0,
    last_event_at   TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_v_contract_vendor ON v_contract(vendor_id);
CREATE INDEX idx_v_contract_expiry ON v_contract(organisation_id, expiry_date);
```

### Purchase Order Current State Projection

```sql
CREATE TABLE v_purchase_order (
    id              UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    vendor_id       UUID NOT NULL,
    vendor_name     VARCHAR(500),
    po_number       VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL,
    order_date      DATE NOT NULL,
    delivery_date   DATE,
    total_amount    NUMERIC(15,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL,
    line_items_count INTEGER NOT NULL DEFAULT 0,
    received_pct    NUMERIC(5,2) DEFAULT 0,
    invoiced_pct    NUMERIC(5,2) DEFAULT 0,
    matched_pct     NUMERIC(5,2) DEFAULT 0,
    has_exceptions  BOOLEAN NOT NULL DEFAULT false,
    approved_by_name VARCHAR(255),
    approved_at     TIMESTAMPTZ,
    last_event_at   TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_v_po_vendor ON v_purchase_order(vendor_id, status);
CREATE INDEX idx_v_po_org ON v_purchase_order(organisation_id, status);
```

### Risk Dashboard Projection

```sql
CREATE TABLE v_risk_dashboard (
    vendor_id           UUID NOT NULL,
    organisation_id     UUID NOT NULL,
    vendor_name         VARCHAR(500) NOT NULL,
    current_risk_tier   VARCHAR(20),
    inherent_risk_score NUMERIC(5,2),
    residual_risk_score NUMERIC(5,2),
    risk_trend          VARCHAR(10),             -- 'improving', 'stable', 'deteriorating'
    score_30d_ago       NUMERIC(5,2),
    score_90d_ago       NUMERIC(5,2),
    last_assessment_date DATE,
    next_review_date    DATE,
    certifications_valid INTEGER DEFAULT 0,
    certifications_expiring_30d INTEGER DEFAULT 0,
    certifications_expired INTEGER DEFAULT 0,
    sanctions_clear     BOOLEAN,
    last_sanctions_check TIMESTAMPTZ,
    dpa_status          VARCHAR(20),
    open_ncr_count      INTEGER DEFAULT 0,
    is_critical_ict     BOOLEAN DEFAULT false,   -- DORA: critical or important function
    last_event_at       TIMESTAMPTZ NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (vendor_id, organisation_id)
);

CREATE INDEX idx_v_risk_tier ON v_risk_dashboard(organisation_id, current_risk_tier);
```

### Compliance Timeline Projection

```sql
CREATE TABLE v_compliance_timeline (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    vendor_id       UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    event_summary   TEXT NOT NULL,
    framework_code  VARCHAR(50),
    severity        VARCHAR(10),                 -- 'info', 'warning', 'critical'
    occurred_at     TIMESTAMPTZ NOT NULL,
    source_event_id UUID NOT NULL                -- Reference back to event_store
);

CREATE INDEX idx_v_compliance_vendor ON v_compliance_timeline(vendor_id, occurred_at DESC);
CREATE INDEX idx_v_compliance_org ON v_compliance_timeline(organisation_id, occurred_at DESC);
```

### Spend Analytics Projection

```sql
CREATE TABLE v_spend_by_vendor_month (
    organisation_id UUID NOT NULL,
    vendor_id       UUID NOT NULL,
    vendor_name     VARCHAR(500),
    year_month      CHAR(7) NOT NULL,            -- e.g., '2026-05'
    commodity_code  CHAR(8),
    commodity_title VARCHAR(255),
    total_amount    NUMERIC(15,2) NOT NULL DEFAULT 0,
    total_amount_usd NUMERIC(15,2),
    invoice_count   INTEGER NOT NULL DEFAULT 0,
    po_count        INTEGER NOT NULL DEFAULT 0,
    avg_invoice_accuracy_pct NUMERIC(5,2),
    anomaly_count   INTEGER NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (organisation_id, vendor_id, year_month, commodity_code)
);
```

---

## Supporting Tables (Shared Infrastructure)

```sql
-- Reference data tables are shared between command and query sides
-- These are standard relational tables, not event-sourced

CREATE TABLE organisation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    country_code    CHAR(2) NOT NULL,
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    email           VARCHAR(255) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, email)
);

-- UNSPSC, country, currency, compliance_framework reference tables
-- (same as Data Model Suggestion 1 — omitted for brevity)

-- Idempotency table for command deduplication
CREATE TABLE command_idempotency (
    command_id      UUID PRIMARY KEY,            -- Client-generated idempotency key
    stream_id       UUID NOT NULL,
    event_id        UUID NOT NULL,               -- The event that was produced
    processed_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_idempotency_ttl ON command_idempotency(processed_at);
-- Periodically clean entries older than 7 days

-- Dead letter queue for failed event processing
CREATE TABLE dead_letter_event (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id        UUID NOT NULL,
    projection_name VARCHAR(100) NOT NULL,
    error_message   TEXT NOT NULL,
    retry_count     INTEGER NOT NULL DEFAULT 0,
    max_retries     INTEGER NOT NULL DEFAULT 5,
    next_retry_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Temporal Query Examples

```sql
-- What was vendor X's status on 1 March 2026?
-- Replay events for that vendor up to the target date
SELECT event_type, event_data, occurred_at
FROM event_store
WHERE stream_id = 'vendor-uuid-here'
  AND stream_type = 'Vendor'
  AND occurred_at <= '2026-03-01T23:59:59Z'
ORDER BY event_version ASC;

-- All risk score changes for a vendor in the past 90 days
SELECT
    event_data->>'residual_risk_score' AS risk_score,
    event_data->>'risk_tier' AS tier,
    event_data->>'assessment_type' AS type,
    occurred_at
FROM event_store
WHERE stream_id = 'vendor-uuid-here'
  AND event_type = 'RiskScoreCalculated'
  AND occurred_at >= now() - INTERVAL '90 days'
ORDER BY occurred_at ASC;

-- DORA: reconstruct the ICT register as it was on the reporting date
SELECT DISTINCT ON (stream_id)
    stream_id,
    event_data
FROM event_store
WHERE organisation_id = 'org-uuid-here'
  AND stream_type = 'ICTArrangement'
  AND occurred_at <= '2026-04-30T23:59:59Z'
ORDER BY stream_id, event_version DESC;

-- Find all vendors whose risk tier changed in the last 30 days
SELECT
    stream_id AS vendor_id,
    event_data->>'previous_tier' AS old_tier,
    event_data->>'new_tier' AS new_tier,
    event_data->>'reason' AS reason,
    occurred_at
FROM event_store
WHERE organisation_id = 'org-uuid-here'
  AND event_type = 'RiskTierChanged'
  AND occurred_at >= now() - INTERVAL '30 days'
ORDER BY occurred_at DESC;

-- Compliance audit: all document verification events for a vendor
SELECT
    event_type,
    event_data->>'document_type' AS doc_type,
    event_data->>'verification_result' AS result,
    event_data->>'verified_by' AS verifier,
    occurred_at
FROM event_store
WHERE stream_id = 'vendor-uuid-here'
  AND event_type IN ('DocumentVerified', 'DocumentRejected', 'CertificationVerified', 'CertificationExpired')
ORDER BY occurred_at ASC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store Infrastructure | 4 | event_store (partitioned), event_snapshot, event_type_registry, projection_checkpoint |
| Read-Side Projections | 6 | v_vendor, v_contract, v_purchase_order, v_risk_dashboard, v_compliance_timeline, v_spend_by_vendor_month |
| Shared Infrastructure | 3 | organisation, user, command_idempotency |
| Error Handling | 1 | dead_letter_event |
| Reference Data | ~8 | country, subdivision, currency, UNSPSC (4 tables), compliance_framework (same as Model 1) |
| **Total** | **~22** | Plus ~8 reference tables shared with other models |

---

## Key Design Decisions

1. **Single event store table, partitioned by month** — all domain events (vendor, contract, PO, risk, compliance) share one `event_store` table partitioned by `recorded_at`. This simplifies infrastructure (one table to back up, monitor, and index) while partitioning prevents table bloat. Streams are separated by `stream_type` and `stream_id`.

2. **Optimistic concurrency via `(stream_id, event_version)` uniqueness** — concurrent commands targeting the same aggregate will conflict at the database level, preventing lost updates without distributed locking.

3. **Bi-temporal timestamps: `occurred_at` vs. `recorded_at`** — `occurred_at` is when the real-world event happened (e.g., when a certification was actually issued), while `recorded_at` is when the system stored it. This bi-temporal design supports both business queries ("when did this happen?") and infrastructure queries ("when did we learn about it?").

4. **Projections are disposable and rebuildable** — every projection table (prefixed `v_`) can be dropped and reconstructed by replaying events from `event_store`. The `projection_checkpoint` table tracks each projection's position in the event stream, enabling incremental updates and rebuilds.

5. **Event snapshots for performance** — long-lived aggregates (vendors with thousands of events over years) use periodic snapshots to avoid replaying the full history on every command. Snapshots are taken every N events (e.g., every 100) and store the serialised aggregate state at that point.

6. **Event type registry with JSON Schema validation** — every event type has a registered JSON Schema, enabling compile-time and runtime validation of event payloads. Schema versioning supports backwards-compatible evolution (new optional fields) and explicit deprecation.

7. **Actor tracking with type discrimination** — every event records who caused it (`actor_id`, `actor_type`). The `actor_type` distinguishes between human users, system processes, AI agents, and API clients, which is essential for AI-native features where automated risk scoring and document verification produce events without human involvement.

8. **Command idempotency** — the `command_idempotency` table prevents duplicate event production from network retries or client-side bugs, critical for financial operations like PO approvals and invoice matching.

9. **Dead letter queue for projection failures** — if an event fails to project (malformed data, projection bug), it goes to `dead_letter_event` with retry logic rather than blocking the entire projection pipeline.

10. **Far fewer tables than the normalised model (22 vs. 48)** — complexity shifts from schema breadth to event processing logic. The write side is simpler (one table), but the read side requires projection maintenance code that doesn't exist in a traditional CRUD architecture.
