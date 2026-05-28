# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Vendor Management System · Created: 2026-05-12

## Philosophy

The hybrid relational + JSONB model uses traditional relational tables with strong foreign keys for core, well-understood entities (vendors, contracts, purchase orders, invoices) while leveraging PostgreSQL JSONB columns for variable, jurisdiction-specific, or rapidly evolving data. Instead of creating a separate table for every possible attribute — which the normalised model (Suggestion 1) requires — variable data lives in typed JSONB columns with GIN indexes and JSON Schema validation at the application layer.

This approach directly addresses a key challenge in vendor management systems: the data collected during vendor onboarding varies enormously by vendor category, jurisdiction, and regulatory regime. A construction contractor in the US requires W-9, certificate of insurance, OSHA safety records, and bonding information. A SaaS vendor in the EU requires SOC 2 reports, GDPR DPA, DORA ICT register fields, and data residency declarations. A commodity supplier in Asia requires factory audit reports, SMETA scores, and conflict minerals disclosures. Rather than creating dozens of nullable columns or an EAV (Entity-Attribute-Value) anti-pattern, the hybrid model stores these variable attributes in well-structured JSONB columns alongside the universal relational core.

This pattern is widely used in production SaaS platforms — Coupa, Graphite Connect, and Kissflow all expose "custom fields" that map to JSONB-style storage internally. It is the most pragmatic choice for an MVP that needs to ship quickly while remaining extensible: new vendor categories or compliance requirements can be added by defining new JSON schemas rather than running database migrations.

**Best for:** Rapid MVP development, multi-jurisdiction deployments where onboarding requirements vary, teams comfortable with PostgreSQL JSONB, and organisations that need to iterate on data collection forms without schema migrations.

**Trade-offs:**
- (+) Fastest time to MVP; new field types require no database migration
- (+) Naturally handles jurisdiction-specific and category-specific vendor attributes
- (+) Avoids table explosion; fewer tables than fully normalised model
- (+) PostgreSQL GIN indexes on JSONB provide fast containment queries
- (+) Custom onboarding forms map directly to JSONB field definitions
- (+) Well-suited for configurable per-organisation field requirements
- (-) JSONB columns lack foreign key enforcement; referential integrity is application-level
- (-) Complex joins across JSONB fields are slower than relational joins
- (-) JSON Schema validation must be enforced in application code, not the database
- (-) Reporting tools may struggle with nested JSONB data; ETL to flat tables needed for BI
- (-) Risk of "JSONB junk drawer" if field governance is not maintained
- (-) Harder to enforce NOT NULL or UNIQUE constraints on fields within JSONB

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| UNSPSC | Relational reference tables for the hierarchy; vendor categories as relational FK, not JSONB |
| ISO 3166-1/2 | Relational `country` table; address data in JSONB includes `country_code` validated against reference |
| ISO 27001 / SOC 2 | Compliance certifications stored relationally (expiry dates need indexed queries); certification details in JSONB |
| EU DORA ITS | DORA-specific fields stored in JSONB `regulatory_data` column on `vendor`; structured per ITS template |
| GDPR Article 28 | DPA tracking fields in `compliance_data` JSONB on vendor; DPA documents in relational `document` table |
| ISO 31000 | Risk factors and weights in JSONB `risk_factors` column; risk scores as relational columns for indexing |
| W3C VC 2.0 | Verifiable Credential payloads naturally fit JSONB storage |
| OFAC / EU Sanctions | Screening results with match details in JSONB; screening status/date as relational columns |

---

## Core Relational Tables

### Organisation & Users

```sql
CREATE TABLE organisation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    country_code    CHAR(2) NOT NULL,
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    -- Organisation-level configuration for custom fields, workflows, and onboarding forms
    onboarding_config JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "vendor_categories": {
    --     "saas_vendor": {
    --       "label": "SaaS Vendor",
    --       "required_fields": ["soc2_report", "data_residency", "dpa_status"],
    --       "required_documents": ["soc2_report", "gdpr_dpa", "security_questionnaire"]
    --     },
    --     "construction_contractor": {
    --       "label": "Construction Contractor",
    --       "required_fields": ["osha_emr", "bonding_limit", "license_number"],
    --       "required_documents": ["w9", "coi", "osha_300_log", "bond_certificate"]
    --     }
    --   }
    -- }
    risk_config     JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "risk_tiers": ["critical", "high", "medium", "low"],
    --   "scoring_weights": {
    --     "financial_health": 0.25,
    --     "cyber_security": 0.30,
    --     "operational": 0.20,
    --     "geopolitical": 0.15,
    --     "compliance": 0.10
    --   },
    --   "review_frequencies": {"critical": 90, "high": 180, "medium": 365, "low": 730}
    -- }
    approval_config JSONB NOT NULL DEFAULT '{}',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    email           VARCHAR(255) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    roles           TEXT[] NOT NULL DEFAULT '{}',   -- e.g., '{admin, procurement, legal}'
    permissions     TEXT[] NOT NULL DEFAULT '{}',   -- e.g., '{vendor.create, po.approve}'
    is_active       BOOLEAN NOT NULL DEFAULT true,
    profile         JSONB NOT NULL DEFAULT '{}',    -- Department, title, preferences
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, email)
);

CREATE INDEX idx_user_roles ON "user" USING GIN(roles);

-- Row-Level Security for multi-tenancy
ALTER TABLE "user" ENABLE ROW LEVEL SECURITY;
CREATE POLICY user_tenant_isolation ON "user"
    USING (organisation_id = current_setting('app.current_org_id')::UUID);
```

### Reference Data (Relational)

```sql
-- Country, subdivision, currency, UNSPSC hierarchy tables
-- Same structure as Data Model Suggestion 1 (omitted for brevity)
-- These are purely relational because they are stable, standardised reference data

CREATE TABLE compliance_framework (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(50) NOT NULL UNIQUE,
    name            VARCHAR(255) NOT NULL,
    governing_body  VARCHAR(255),
    -- Framework-specific questionnaire template stored as JSONB
    questionnaire_template JSONB,
    -- Example for ISO 27001:
    -- {
    --   "sections": [
    --     {
    --       "title": "A.5 Information Security Policies",
    --       "questions": [
    --         {"id": "a5.1", "text": "Do you have a documented information security policy?", "type": "yes_no_na"},
    --         {"id": "a5.2", "text": "How often is the policy reviewed?", "type": "select", "options": ["annually", "biannually", "ad_hoc"]}
    --       ]
    --     }
    --   ]
    -- }
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Hybrid Tables (Relational Core + JSONB Extensions)

### Vendor Master

```sql
CREATE TABLE vendor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),

    -- === Relational Core (indexed, queried, reported) ===
    vendor_number   VARCHAR(50),
    legal_name      VARCHAR(500) NOT NULL,
    trade_name      VARCHAR(500),
    tax_id          VARCHAR(100),
    tax_id_type     VARCHAR(20),
    duns_number     VARCHAR(13),
    lei             VARCHAR(20),
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    vendor_category VARCHAR(50),                -- Key into organisation.onboarding_config
    risk_tier       VARCHAR(20),
    risk_score      NUMERIC(5,2),
    payment_terms   VARCHAR(50),
    payment_method  VARCHAR(30) DEFAULT 'invoice',
    po_method       VARCHAR(30) DEFAULT 'email',
    currency_code   CHAR(3),
    primary_country_code CHAR(2),
    onboarded_at    TIMESTAMPTZ,
    offboarded_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- === JSONB Extensions (variable, category-specific, jurisdiction-specific) ===

    -- Contact information (multiple contacts, flexible structure)
    contacts        JSONB NOT NULL DEFAULT '[]',
    -- Example:
    -- [
    --   {"first_name": "Jane", "last_name": "Smith", "email": "jane@acme.com",
    --    "phone": "+1-555-0100", "title": "VP Sales", "is_primary": true, "is_portal_user": true},
    --   {"first_name": "Bob", "last_name": "Jones", "email": "bob@acme.com",
    --    "title": "Accounts Receivable", "is_primary": false}
    -- ]

    -- Addresses (primary, billing, shipping, registered)
    addresses       JSONB NOT NULL DEFAULT '[]',
    -- Example:
    -- [
    --   {"type": "primary", "street_1": "100 Main St", "city": "San Francisco",
    --    "state": "US-CA", "postal_code": "94105", "country_code": "US", "is_primary": true},
    --   {"type": "registered", "street_1": "1 Piccadilly", "city": "London",
    --    "postal_code": "W1J 0BH", "country_code": "GB"}
    -- ]

    -- Banking details (encrypted at application layer before storage)
    banking         JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "accounts": [
    --     {"bank_name": "Chase", "account_name": "Acme Inc", "routing": "021000021",
    --      "account_encrypted": "base64...", "currency": "USD", "is_primary": true, "verified_at": "2026-01-15"}
    --   ]
    -- }

    -- Category-specific custom fields (structure varies by vendor_category)
    custom_fields   JSONB NOT NULL DEFAULT '{}',
    -- Example for a SaaS vendor:
    -- {
    --   "data_residency_countries": ["US", "DE", "IE"],
    --   "hosting_provider": "AWS",
    --   "encryption_at_rest": true,
    --   "encryption_in_transit": true,
    --   "sso_supported": true,
    --   "api_available": true,
    --   "uptime_sla_pct": 99.95
    -- }
    -- Example for a construction contractor:
    -- {
    --   "osha_emr": 0.85,
    --   "bonding_limit": 5000000,
    --   "license_number": "CA-B-123456",
    --   "license_state": "US-CA",
    --   "safety_training_current": true,
    --   "minority_owned": false,
    --   "woman_owned": true
    -- }

    -- Regulatory/compliance metadata
    compliance_data JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "gdpr": {"processes_personal_data": true, "dpa_status": "executed", "dpa_date": "2025-06-01",
    --            "data_categories": ["employee_data", "customer_pii"], "processing_purposes": ["payroll", "crm"]},
    --   "dora": {"is_ict_provider": true, "is_critical_important": true, "arrangement_ref": "DORA-2026-001",
    --            "ict_service_type": "cloud_infrastructure", "function_supported": "core_banking",
    --            "data_locations": ["DE", "IE"], "exit_plan": true, "audit_rights": true},
    --   "esg": {"smeta_score": 78, "last_audit_date": "2025-09-15", "conflict_minerals": "not_applicable",
    --           "sustainability_questionnaire_completed": true}
    -- }

    -- Risk assessment details (scores are relational; details are JSONB)
    risk_details    JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "last_assessment": {
    --     "date": "2026-04-01", "type": "continuous", "assessor": "system",
    --     "inherent_score": 72.5, "residual_score": 45.0,
    --     "factors": [
    --       {"name": "financial_health", "weight": 0.25, "score": 55.0, "source": "external_feed"},
    --       {"name": "cyber_security", "weight": 0.30, "score": 40.0, "source": "ai_analysis"}
    --     ]
    --   },
    --   "sanctions": {"last_checked": "2026-05-01", "lists": ["OFAC_SDN", "EU_CONSOLIDATED"],
    --                 "match_found": false},
    --   "certifications": [
    --     {"framework": "ISO_27001", "cert_number": "IS-2025-12345", "expiry": "2027-01-15",
    --      "issuing_body": "BSI", "status": "valid", "document_id": "doc-uuid"},
    --     {"framework": "SOC2_TYPE2", "report_period_end": "2025-12-31", "status": "valid",
    --      "auditor": "Deloitte", "document_id": "doc-uuid"}
    --   ]
    -- }

    -- Performance metrics snapshot
    performance     JSONB NOT NULL DEFAULT '{}'
    -- Example:
    -- {
    --   "current_period": {"start": "2026-01-01", "end": "2026-03-31"},
    --   "on_time_delivery_pct": 94.5,
    --   "invoice_accuracy_pct": 98.2,
    --   "ncr_count": 2,
    --   "responsiveness_score": 88.0,
    --   "overall_score": 91.2,
    --   "trend": "stable",
    --   "history": [
    --     {"period": "2025-Q4", "overall_score": 89.5},
    --     {"period": "2025-Q3", "overall_score": 87.0}
    --   ]
    -- }
);

-- Core relational indexes for common query patterns
CREATE INDEX idx_vendor_org_status ON vendor(organisation_id, status);
CREATE INDEX idx_vendor_org_name ON vendor(organisation_id, legal_name);
CREATE INDEX idx_vendor_risk ON vendor(organisation_id, risk_tier, risk_score);
CREATE INDEX idx_vendor_category ON vendor(organisation_id, vendor_category);
CREATE INDEX idx_vendor_country ON vendor(organisation_id, primary_country_code);

-- GIN indexes on JSONB for containment queries
CREATE INDEX idx_vendor_compliance_gin ON vendor USING GIN(compliance_data);
CREATE INDEX idx_vendor_custom_gin ON vendor USING GIN(custom_fields);
CREATE INDEX idx_vendor_contacts_gin ON vendor USING GIN(contacts);

-- Partial index for DORA-relevant vendors
CREATE INDEX idx_vendor_dora ON vendor(organisation_id)
    WHERE compliance_data @> '{"dora": {"is_ict_provider": true}}';
```

### Contracts

```sql
CREATE TABLE contract (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),

    -- === Relational Core ===
    contract_number VARCHAR(100),
    title           VARCHAR(500) NOT NULL,
    contract_type   VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    parent_contract_id UUID REFERENCES contract(id),
    effective_date  DATE,
    expiry_date     DATE,
    auto_renew      BOOLEAN NOT NULL DEFAULT false,
    renewal_notice_days INTEGER,
    total_value     NUMERIC(15,2),
    currency_code   CHAR(3),
    owner_id        UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- === JSONB Extensions ===

    -- Obligations extracted from contract (AI or manual)
    obligations     JSONB NOT NULL DEFAULT '[]',
    -- Example:
    -- [
    --   {"type": "sla", "description": "99.9% uptime guarantee", "due_date": null,
    --    "recurrence": "ongoing", "party": "vendor", "extracted_by": "ai", "confidence": 92.5},
    --   {"type": "renewal_date", "description": "Auto-renews 1 Jan annually",
    --    "due_date": "2027-01-01", "recurrence": "annually", "party": "mutual",
    --    "notice_days": 90, "extracted_by": "ai", "confidence": 97.0},
    --   {"type": "price_escalation", "description": "3% annual increase capped at CPI",
    --    "due_date": "2027-01-01", "recurrence": "annually", "party": "vendor",
    --    "extracted_by": "manual", "confidence": 100}
    -- ]

    -- Signatories and signature status
    signatories     JSONB NOT NULL DEFAULT '[]',
    -- Example:
    -- [
    --   {"name": "John Doe", "email": "john@buyer.com", "title": "VP Procurement",
    --    "party": "buyer", "order": 1, "status": "signed", "signed_at": "2026-01-10"},
    --   {"name": "Jane Smith", "email": "jane@vendor.com", "title": "CEO",
    --    "party": "vendor", "order": 2, "status": "pending", "esign_ref": "DS-12345"}
    -- ]

    -- Version history metadata (actual files in document table)
    versions        JSONB NOT NULL DEFAULT '[]'
    -- Example:
    -- [
    --   {"version": 1, "document_id": "doc-uuid", "change_summary": "Initial draft", "uploaded_at": "2026-01-05"},
    --   {"version": 2, "document_id": "doc-uuid", "change_summary": "Vendor redlines accepted", "uploaded_at": "2026-01-08"}
    -- ]
);

CREATE INDEX idx_contract_vendor ON contract(vendor_id);
CREATE INDEX idx_contract_expiry ON contract(organisation_id, expiry_date);
CREATE INDEX idx_contract_obligations_gin ON contract USING GIN(obligations);
```

### Purchase Orders & Procurement

```sql
CREATE TABLE purchase_order (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),

    -- === Relational Core ===
    po_number       VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    order_date      DATE NOT NULL DEFAULT CURRENT_DATE,
    delivery_date   DATE,
    total_amount    NUMERIC(15,2) NOT NULL DEFAULT 0,
    currency_code   CHAR(3) NOT NULL,
    payment_terms   VARCHAR(50),
    contract_id     UUID REFERENCES contract(id),
    created_by      UUID NOT NULL REFERENCES "user"(id),
    approved_by     UUID REFERENCES "user"(id),
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- === JSONB Extensions ===

    -- Line items (embedded rather than separate table for simpler queries)
    line_items      JSONB NOT NULL DEFAULT '[]',
    -- Example:
    -- [
    --   {"line": 1, "description": "Cloud hosting - Q2 2026", "commodity_code": "43232300",
    --    "quantity": 1, "uom": "EA", "unit_price": 15000.00, "total": 15000.00,
    --    "received_qty": 0, "invoiced_qty": 0},
    --   {"line": 2, "description": "Support hours", "commodity_code": "81111800",
    --    "quantity": 40, "uom": "HR", "unit_price": 250.00, "total": 10000.00,
    --    "received_qty": 0, "invoiced_qty": 0}
    -- ]

    -- Shipping / delivery address
    ship_to         JSONB,

    -- Approval trail
    approval_trail  JSONB NOT NULL DEFAULT '[]',
    -- Example:
    -- [
    --   {"step": 1, "approver_id": "user-uuid", "approver_name": "Manager",
    --    "decision": "approved", "comments": "Within budget", "decided_at": "2026-05-01T10:30:00Z"},
    --   {"step": 2, "approver_id": "user-uuid", "approver_name": "Director",
    --    "decision": "approved", "decided_at": "2026-05-01T14:00:00Z"}
    -- ]

    UNIQUE (organisation_id, po_number)
);

CREATE INDEX idx_po_vendor ON purchase_order(vendor_id, status);
CREATE INDEX idx_po_org ON purchase_order(organisation_id, status);

CREATE TABLE invoice (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),

    -- === Relational Core ===
    invoice_number  VARCHAR(100) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'received',
    invoice_date    DATE NOT NULL,
    due_date        DATE NOT NULL,
    total_amount    NUMERIC(15,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL,
    document_id     UUID REFERENCES document(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- === JSONB Extensions ===

    -- Line items with matching references
    line_items      JSONB NOT NULL DEFAULT '[]',
    -- Example:
    -- [
    --   {"line": 1, "description": "Cloud hosting - Q2 2026", "po_line": 1, "po_id": "po-uuid",
    --    "quantity": 1, "unit_price": 15000.00, "total": 15000.00}
    -- ]

    -- Three-way match results (computed and stored)
    match_results   JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "status": "matched",
    --   "matched_at": "2026-05-02T09:15:00Z",
    --   "lines": [
    --     {"invoice_line": 1, "po_line": 1, "po_qty": 1, "received_qty": 1, "invoiced_qty": 1,
    --      "po_price": 15000.00, "invoice_price": 15000.00,
    --      "price_variance_pct": 0.0, "qty_variance_pct": 0.0, "status": "matched"}
    --   ],
    --   "tolerance_rule": "default_5pct"
    -- }

    UNIQUE (organisation_id, vendor_id, invoice_number)
);

CREATE INDEX idx_invoice_vendor ON invoice(vendor_id, status);
CREATE INDEX idx_invoice_due ON invoice(organisation_id, due_date) WHERE status NOT IN ('paid', 'cancelled');
```

### Documents

```sql
CREATE TABLE document (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID REFERENCES vendor(id),
    document_type   VARCHAR(50) NOT NULL,
    file_name       VARCHAR(500) NOT NULL,
    file_size       BIGINT NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    storage_path    VARCHAR(1000) NOT NULL,
    checksum_sha256 VARCHAR(64) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'uploaded',
    expiry_date     DATE,
    uploaded_by     UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- AI-extracted metadata
    extracted_data  JSONB NOT NULL DEFAULT '{}',
    -- Example for a W-9:
    -- {
    --   "legal_name": "Acme Corporation",
    --   "tax_id": "12-3456789",
    --   "tax_classification": "C Corporation",
    --   "address": "100 Main St, San Francisco, CA 94105",
    --   "extraction_confidence": 95.5,
    --   "extracted_at": "2026-05-01T10:00:00Z"
    -- }

    -- Verification trail
    verification    JSONB NOT NULL DEFAULT '{}'
    -- Example:
    -- {
    --   "verified": true,
    --   "verified_by": "user-uuid",
    --   "verified_at": "2026-05-02T14:00:00Z",
    --   "verification_method": "manual_review",
    --   "notes": "Confirmed against Secretary of State records"
    -- }
);

CREATE INDEX idx_document_vendor ON document(vendor_id, document_type);
CREATE INDEX idx_document_expiry ON document(organisation_id, expiry_date) WHERE status = 'verified';
```

### Audit Log & Messaging

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(50) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB,                       -- {"field": {"old": "...", "new": "..."}}
    metadata        JSONB NOT NULL DEFAULT '{}',  -- IP, user agent, etc.
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_org_time ON audit_log(organisation_id, created_at DESC);

CREATE TABLE message (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    thread_id       UUID REFERENCES message(id),
    sender_type     VARCHAR(10) NOT NULL,
    sender_id       UUID NOT NULL,
    subject         VARCHAR(500),
    body            TEXT NOT NULL,
    attachments     JSONB NOT NULL DEFAULT '[]',  -- [{document_id, file_name, mime_type}]
    is_read         BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Spend Analytics

```sql
CREATE TABLE spend_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    invoice_id      UUID REFERENCES invoice(id),
    po_id           UUID REFERENCES purchase_order(id),
    commodity_code  CHAR(8),
    department      VARCHAR(100),
    cost_centre     VARCHAR(50),
    amount          NUMERIC(15,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL,
    amount_usd      NUMERIC(15,2),
    spend_date      DATE NOT NULL,
    is_anomaly      BOOLEAN NOT NULL DEFAULT false,
    anomaly_details JSONB,                       -- AI-detected anomaly explanation
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_spend_vendor ON spend_record(vendor_id, spend_date);
CREATE INDEX idx_spend_org_date ON spend_record(organisation_id, spend_date);
```

### Configurable Onboarding Workflows

```sql
CREATE TABLE onboarding_form_template (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_category VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    is_active       BOOLEAN NOT NULL DEFAULT true,

    -- Form definition as JSONB (drives dynamic form rendering)
    form_definition JSONB NOT NULL,
    -- Example:
    -- {
    --   "sections": [
    --     {
    --       "title": "Company Information",
    --       "fields": [
    --         {"key": "legal_name", "label": "Legal Name", "type": "text", "required": true, "maps_to": "vendor.legal_name"},
    --         {"key": "tax_id", "label": "Tax ID (EIN)", "type": "text", "required": true, "maps_to": "vendor.tax_id"},
    --         {"key": "website", "label": "Website", "type": "url", "required": false, "maps_to": "vendor.website"}
    --       ]
    --     },
    --     {
    --       "title": "Security & Compliance",
    --       "fields": [
    --         {"key": "soc2_report", "label": "SOC 2 Type II Report", "type": "file_upload", "required": true,
    --          "maps_to": "vendor.compliance_data.certifications", "accepted_types": ["application/pdf"]},
    --         {"key": "data_residency", "label": "Data Residency Countries", "type": "multi_select",
    --          "options_source": "countries", "required": true, "maps_to": "vendor.custom_fields.data_residency_countries"}
    --       ]
    --     }
    --   ]
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, vendor_category, version)
);

CREATE TABLE onboarding_submission (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    template_id     UUID NOT NULL REFERENCES onboarding_form_template(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'in_progress',
        -- in_progress | submitted | under_review | approved | rejected | revision_requested
    submitted_data  JSONB NOT NULL DEFAULT '{}',  -- Vendor's responses
    review_notes    JSONB NOT NULL DEFAULT '[]',  -- Reviewer comments per field
    submitted_at    TIMESTAMPTZ,
    reviewed_by     UUID REFERENCES "user"(id),
    reviewed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## JSONB Query Examples

```sql
-- Find all vendors that are DORA ICT providers marked as critical
SELECT id, legal_name, compliance_data->'dora' AS dora_data
FROM vendor
WHERE organisation_id = 'org-uuid'
  AND compliance_data @> '{"dora": {"is_ict_provider": true, "is_critical_important": true}}';

-- Find vendors with expiring ISO 27001 certifications (within 90 days)
SELECT id, legal_name,
       cert->>'expiry' AS cert_expiry,
       cert->>'cert_number' AS cert_number
FROM vendor,
     jsonb_array_elements(risk_details->'certifications') AS cert
WHERE organisation_id = 'org-uuid'
  AND cert->>'framework' = 'ISO_27001'
  AND (cert->>'expiry')::DATE <= CURRENT_DATE + INTERVAL '90 days'
  AND cert->>'status' = 'valid';

-- Spend by UNSPSC category for a vendor
SELECT
    uc.title AS commodity,
    SUM(sr.amount) AS total_spend,
    COUNT(*) AS transaction_count
FROM spend_record sr
JOIN unspsc_commodity uc ON sr.commodity_code = uc.code
WHERE sr.vendor_id = 'vendor-uuid'
  AND sr.spend_date >= '2026-01-01'
GROUP BY uc.title
ORDER BY total_spend DESC;

-- Find all POs with three-way match exceptions
SELECT po.po_number, po.vendor_id, v.legal_name,
       po.total_amount, inv.invoice_number,
       inv.match_results->>'status' AS match_status
FROM invoice inv
JOIN purchase_order po ON po.id = (inv.match_results->>'po_id')::UUID
JOIN vendor v ON v.id = inv.vendor_id
WHERE inv.organisation_id = 'org-uuid'
  AND inv.match_results->>'status' = 'exception';

-- Vendor onboarding completion dashboard
SELECT
    v.id, v.legal_name, v.vendor_category, v.status,
    os.status AS onboarding_status,
    jsonb_array_length(v.contacts) AS contact_count,
    (v.compliance_data->'gdpr'->>'dpa_status') AS dpa_status,
    (SELECT COUNT(*) FROM document d WHERE d.vendor_id = v.id AND d.status = 'verified') AS verified_docs
FROM vendor v
LEFT JOIN onboarding_submission os ON os.vendor_id = v.id
WHERE v.organisation_id = 'org-uuid'
  AND v.status IN ('draft', 'pending_approval');
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & Users | 2 | organisation (with config JSONB), user (with roles array) |
| Reference Data | ~7 | country, subdivision, currency, UNSPSC (4 tables), compliance_framework |
| Vendor Management | 1 | vendor (with 7 JSONB columns covering contacts, addresses, banking, compliance, risk, custom fields, performance) |
| Contracts | 1 | contract (with obligations, signatories, versions in JSONB) |
| Procurement | 2 | purchase_order (with line_items, approval_trail in JSONB), invoice (with line_items, match_results in JSONB) |
| Documents | 1 | document (with extracted_data, verification in JSONB) |
| Onboarding | 2 | onboarding_form_template, onboarding_submission |
| Audit & Messaging | 2 | audit_log (partitioned), message |
| Spend Analytics | 1 | spend_record |
| **Total** | **~19** | Plus ~7 reference tables |

---

## Key Design Decisions

1. **Seven JSONB columns on `vendor` instead of seven satellite tables** — contacts, addresses, banking, custom_fields, compliance_data, risk_details, and performance are all JSONB columns rather than separate tables. This eliminates N+1 query problems (a single `SELECT *` returns all vendor data) and makes API serialisation trivial, at the cost of losing relational foreign keys for sub-entities.

2. **Relational columns for indexed, queried, reported attributes** — `status`, `risk_tier`, `risk_score`, `vendor_category`, `primary_country_code`, and financial amounts remain relational columns with B-tree indexes. JSONB is used for data that is displayed and stored but less frequently used in WHERE clauses or aggregations.

3. **GIN indexes on JSONB columns** — PostgreSQL GIN indexes enable efficient `@>` (containment) queries on JSONB data, supporting queries like "find all DORA ICT providers" or "find vendors with SOC 2 certification" without full table scans.

4. **Configurable onboarding via JSONB form definitions** — `onboarding_form_template.form_definition` stores a JSON-based form schema that drives dynamic UI rendering. New vendor categories or onboarding requirements are added by creating new templates, not by modifying the database schema. This mirrors how Kissflow and Graphite Connect implement configurable intake forms.

5. **Embedded line items in purchase_order and invoice** — PO and invoice line items live in JSONB arrays rather than separate tables. This simplifies CRUD operations (create a PO with lines in one INSERT) and API design (one request creates the full PO). For high-volume procurement (thousands of POs/day), separate line item tables would be more performant for batch operations.

6. **Three-way match results embedded in invoice** — `invoice.match_results` stores the computed match outcome as JSONB. This is denormalised but practical: the match result is always displayed with the invoice, rarely queried independently, and can be recomputed from the PO and receipt data if needed.

7. **Roles as PostgreSQL text array, not a junction table** — `user.roles` uses `TEXT[]` instead of a `user_role` junction table. This is a pragmatic simplification for MVPs where role assignments are infrequent and the number of roles is small (5-10). For complex RBAC with hundreds of permissions, a junction table approach (as in Model 1) is more appropriate.

8. **Organisation-level configuration in JSONB** — `organisation.onboarding_config`, `risk_config`, and `approval_config` store tenant-specific configuration as JSONB. This avoids a separate configuration table hierarchy and makes it easy to add new configuration options without migrations.

9. **Compliance data as a structured JSONB with framework-specific sub-objects** — `vendor.compliance_data` uses a well-defined structure with keys per regulatory framework (`gdpr`, `dora`, `esg`). This provides schema flexibility while maintaining enough structure for targeted queries via GIN indexes.

10. **~19 tables vs. ~48 in the normalised model** — the JSONB approach reduces table count by approximately 60%, with complexity shifting from schema design to JSON Schema validation in the application layer and JSONB query patterns in the data access layer.
