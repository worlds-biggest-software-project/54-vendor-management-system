# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Vendor Management System · Created: 2026-05-12

## Philosophy

The entity-centric normalized relational model assigns a dedicated table to every distinct business concept in the vendor management domain. Each entity — vendor, contract, purchase order, risk assessment, compliance document, performance scorecard — lives in its own table with explicit foreign keys enforcing referential integrity. Junction tables handle many-to-many relationships (vendors to UNSPSC categories, contracts to obligations, users to roles). Reference data tables store standardised taxonomies (UNSPSC codes, ISO 3166 countries, risk tiers, document types) separately from transactional data.

This approach mirrors how SAP Ariba and Ivalua structure their internal data models: a unified supplier master linked to sourcing, procurement, risk, and contract modules through well-defined foreign key relationships. It also aligns naturally with the ISO 31000 risk management lifecycle (identify, analyse, evaluate, treat, monitor) by giving each stage its own entity representation, and with EU DORA's ITS register templates (B_01.01 through B_99.01) which expect discrete, relational records for each ICT contractual arrangement.

The normalised model is best suited for deployments where data integrity is paramount, complex cross-entity reporting is a primary use case (e.g., "show all vendors with expiring ISO 27001 certifications who supply services in UNSPSC category 43 and have open POs above $50K"), and the organisation values a well-understood, auditable schema over schema flexibility.

**Best for:** Organisations with stable vendor management processes, strong compliance requirements, and teams experienced with relational databases who need robust reporting and referential integrity.

**Trade-offs:**
- (+) Maximum data integrity via foreign keys and constraints
- (+) Complex cross-entity queries are natural and performant with proper indexing
- (+) Schema is self-documenting; new developers can understand the domain from the DDL
- (+) Natural alignment with DORA ITS register templates and ISO standards
- (+) Mature tooling ecosystem (ORMs, migration tools, reporting engines)
- (-) More tables means more migration effort when requirements change
- (-) Jurisdiction-specific or vendor-category-specific fields require schema changes or EAV patterns
- (-) Onboarding form flexibility is limited without JSONB escape hatches
- (-) Higher upfront design investment; schema must be well-understood before implementation

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| UNSPSC | Dedicated `unspsc_code` reference table with 4-level hierarchy (segment/family/class/commodity); vendors linked via `vendor_category` junction table |
| ISO 3166-1/2 | `country` and `subdivision` reference tables for vendor addresses, contract jurisdictions, and data residency tracking |
| ISO 27001 / SOC 2 | Modeled as rows in `compliance_framework` reference table; vendor certifications tracked in `vendor_certification` with expiry dates |
| ISO 31000 | Risk assessment lifecycle (identify/analyse/evaluate/treat/monitor) mapped to `risk_assessment` status workflow |
| EU DORA ITS | `ict_contractual_arrangement` table mirrors DORA register template fields (contractual arrangement reference number, ICT service type, data location) |
| GDPR Article 28 | `data_processing_agreement` table tracks DPA execution status, personal data categories, and processing purposes per vendor |
| W3C Verifiable Credentials 2.0 | `vendor_credential` table stores credential metadata (issuer DID, credential type, proof, expiry) for machine-verifiable certifications |
| OAuth 2.0 / OIDC | `oauth_client` and `user_session` tables support API authentication and SSO integration |
| OFAC / EU Sanctions | `sanctions_screening` table records screening results per vendor with list references and match confidence |

---

## Core Tables

### Organisation & Multi-Tenancy

```sql
CREATE TABLE organisation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    country_code    CHAR(2) REFERENCES country(alpha2_code),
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
    password_hash   VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, email)
);

CREATE TABLE role (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(100) NOT NULL,  -- e.g., 'admin', 'procurement', 'ap', 'legal', 'read_only'
    description     TEXT,
    is_system_role  BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE permission (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(100) NOT NULL UNIQUE,  -- e.g., 'vendor.create', 'po.approve', 'contract.sign'
    description     TEXT,
    module          VARCHAR(50) NOT NULL  -- e.g., 'vendor', 'procurement', 'risk', 'contract'
);

CREATE TABLE role_permission (
    role_id         UUID NOT NULL REFERENCES role(id) ON DELETE CASCADE,
    permission_id   UUID NOT NULL REFERENCES permission(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_role (
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES role(id) ON DELETE CASCADE,
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by      UUID REFERENCES "user"(id),
    PRIMARY KEY (user_id, role_id)
);

-- Row-Level Security policy for multi-tenancy
ALTER TABLE "user" ENABLE ROW LEVEL SECURITY;
CREATE POLICY user_tenant_isolation ON "user"
    USING (organisation_id = current_setting('app.current_org_id')::UUID);
```

### Reference Data

```sql
CREATE TABLE country (
    alpha2_code     CHAR(2) PRIMARY KEY,        -- ISO 3166-1 alpha-2
    alpha3_code     CHAR(3) NOT NULL UNIQUE,     -- ISO 3166-1 alpha-3
    numeric_code    CHAR(3),                     -- ISO 3166-1 numeric
    name            VARCHAR(255) NOT NULL,
    is_eu_member    BOOLEAN NOT NULL DEFAULT false,
    is_sanctioned   BOOLEAN NOT NULL DEFAULT false
);

CREATE TABLE subdivision (
    code            VARCHAR(10) PRIMARY KEY,     -- ISO 3166-2 code (e.g., 'US-CA')
    country_code    CHAR(2) NOT NULL REFERENCES country(alpha2_code),
    name            VARCHAR(255) NOT NULL,
    type            VARCHAR(50)                  -- e.g., 'state', 'province', 'territory'
);

CREATE TABLE currency (
    code            CHAR(3) PRIMARY KEY,         -- ISO 4217
    name            VARCHAR(100) NOT NULL,
    symbol          VARCHAR(10),
    decimal_places  SMALLINT NOT NULL DEFAULT 2
);

CREATE TABLE unspsc_segment (
    code            CHAR(2) PRIMARY KEY,
    title           VARCHAR(255) NOT NULL
);

CREATE TABLE unspsc_family (
    code            CHAR(4) PRIMARY KEY,
    segment_code    CHAR(2) NOT NULL REFERENCES unspsc_segment(code),
    title           VARCHAR(255) NOT NULL
);

CREATE TABLE unspsc_class (
    code            CHAR(6) PRIMARY KEY,
    family_code     CHAR(4) NOT NULL REFERENCES unspsc_family(code),
    title           VARCHAR(255) NOT NULL
);

CREATE TABLE unspsc_commodity (
    code            CHAR(8) PRIMARY KEY,
    class_code      CHAR(6) NOT NULL REFERENCES unspsc_class(code),
    title           VARCHAR(255) NOT NULL
);

CREATE TABLE compliance_framework (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(50) NOT NULL UNIQUE,  -- e.g., 'ISO_27001', 'SOC2_TYPE2', 'GDPR', 'DORA'
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    governing_body  VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true
);

CREATE TABLE risk_tier (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(50) NOT NULL,         -- e.g., 'Critical', 'High', 'Medium', 'Low'
    level           SMALLINT NOT NULL,            -- Numeric ranking for ordering
    description     TEXT,
    review_frequency_days INTEGER NOT NULL DEFAULT 365,
    UNIQUE (organisation_id, name)
);
```

### Vendor Management

```sql
CREATE TABLE vendor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_number   VARCHAR(50),                 -- Internal vendor ID / ERP reference
    legal_name      VARCHAR(500) NOT NULL,
    trade_name      VARCHAR(500),
    tax_id          VARCHAR(100),                -- EIN, VAT number, etc.
    tax_id_type     VARCHAR(20),                 -- e.g., 'EIN', 'VAT', 'ABN'
    duns_number     VARCHAR(13),                 -- D-U-N-S number
    lei             VARCHAR(20),                 -- ISO 17442 Legal Entity Identifier
    website         VARCHAR(500),
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
        -- draft | pending_approval | approved | suspended | inactive | offboarded
    risk_tier_id    UUID REFERENCES risk_tier(id),
    payment_terms   VARCHAR(50),                 -- e.g., 'NET30', 'NET60'
    payment_method  VARCHAR(30) DEFAULT 'invoice', -- invoice | ach | wire | check
    po_method       VARCHAR(30) DEFAULT 'email',   -- email | portal | edi | cxml
    currency_code   CHAR(3) REFERENCES currency(code),
    onboarded_at    TIMESTAMPTZ,
    offboarded_at   TIMESTAMPTZ,
    approved_by     UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_vendor_org_status ON vendor(organisation_id, status);
CREATE INDEX idx_vendor_org_name ON vendor(organisation_id, legal_name);
CREATE INDEX idx_vendor_tax_id ON vendor(organisation_id, tax_id);

CREATE TABLE vendor_address (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id) ON DELETE CASCADE,
    address_type    VARCHAR(20) NOT NULL DEFAULT 'primary',
        -- primary | billing | shipping | registered
    street_line_1   VARCHAR(500) NOT NULL,
    street_line_2   VARCHAR(500),
    city            VARCHAR(255) NOT NULL,
    state_province  VARCHAR(10) REFERENCES subdivision(code),
    postal_code     VARCHAR(20),
    country_code    CHAR(2) NOT NULL REFERENCES country(alpha2_code),
    is_primary      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE vendor_contact (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id) ON DELETE CASCADE,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    email           VARCHAR(255) NOT NULL,
    phone           VARCHAR(50),
    title           VARCHAR(100),
    department      VARCHAR(100),
    is_primary      BOOLEAN NOT NULL DEFAULT false,
    is_portal_user  BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE vendor_bank_account (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id) ON DELETE CASCADE,
    bank_name       VARCHAR(255) NOT NULL,
    account_name    VARCHAR(255) NOT NULL,
    account_number_encrypted BYTEA NOT NULL,     -- Encrypted at rest
    routing_number  VARCHAR(50),
    swift_bic       VARCHAR(11),                 -- ISO 9362
    iban            VARCHAR(34),                 -- ISO 13616
    currency_code   CHAR(3) REFERENCES currency(code),
    is_primary      BOOLEAN NOT NULL DEFAULT false,
    verified_at     TIMESTAMPTZ,
    verified_by     UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE vendor_category (
    vendor_id       UUID NOT NULL REFERENCES vendor(id) ON DELETE CASCADE,
    commodity_code  CHAR(8) NOT NULL REFERENCES unspsc_commodity(code),
    is_primary      BOOLEAN NOT NULL DEFAULT false,
    PRIMARY KEY (vendor_id, commodity_code)
);
```

### Compliance & Risk

```sql
CREATE TABLE vendor_certification (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id) ON DELETE CASCADE,
    framework_id    UUID NOT NULL REFERENCES compliance_framework(id),
    certificate_number VARCHAR(100),
    issued_date     DATE,
    expiry_date     DATE,
    issuing_body    VARCHAR(255),
    scope           TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
        -- pending | valid | expired | revoked
    document_id     UUID REFERENCES document(id),  -- Link to uploaded certificate
    verified_at     TIMESTAMPTZ,
    verified_by     UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_vendor_cert_expiry ON vendor_certification(vendor_id, expiry_date);

CREATE TABLE vendor_credential (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id) ON DELETE CASCADE,
    credential_type VARCHAR(100) NOT NULL,       -- e.g., 'ISO27001Certification', 'SOC2Report'
    issuer_did      VARCHAR(500),                -- W3C VC Issuer DID
    credential_json JSONB NOT NULL,              -- W3C Verifiable Credential payload
    proof_type      VARCHAR(50),                 -- e.g., 'DataIntegrityProof', 'JwtProof2020'
    issuance_date   TIMESTAMPTZ NOT NULL,
    expiration_date TIMESTAMPTZ,
    is_verified     BOOLEAN NOT NULL DEFAULT false,
    verified_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE risk_assessment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    assessment_type VARCHAR(30) NOT NULL,        -- 'onboarding', 'periodic', 'triggered', 'continuous'
    assessor_id     UUID REFERENCES "user"(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
        -- draft | in_progress | completed | approved
    inherent_risk_score   NUMERIC(5,2),          -- Before controls (0-100)
    residual_risk_score   NUMERIC(5,2),          -- After controls (0-100)
    risk_tier_id          UUID REFERENCES risk_tier(id),
    assessment_date       DATE NOT NULL DEFAULT CURRENT_DATE,
    next_review_date      DATE,
    findings_summary      TEXT,
    completed_at          TIMESTAMPTZ,
    approved_at           TIMESTAMPTZ,
    approved_by           UUID REFERENCES "user"(id),
    created_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at            TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_risk_assessment_vendor ON risk_assessment(vendor_id, assessment_date DESC);

CREATE TABLE risk_assessment_factor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assessment_id   UUID NOT NULL REFERENCES risk_assessment(id) ON DELETE CASCADE,
    factor_name     VARCHAR(100) NOT NULL,       -- e.g., 'financial_health', 'cyber_security', 'geopolitical'
    weight          NUMERIC(3,2) NOT NULL DEFAULT 1.0,  -- 0.00 - 1.00
    raw_score       NUMERIC(5,2) NOT NULL,       -- 0 - 100
    weighted_score  NUMERIC(5,2) NOT NULL,       -- raw_score * weight
    data_source     VARCHAR(50),                 -- 'questionnaire', 'external_feed', 'manual', 'ai_analysis'
    evidence_notes  TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE sanctions_screening (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    screening_type  VARCHAR(30) NOT NULL,        -- 'onboarding', 'periodic', 'triggered'
    lists_checked   TEXT[] NOT NULL,              -- e.g., '{OFAC_SDN, EU_CONSOLIDATED, UN_SANCTIONS}'
    match_found     BOOLEAN NOT NULL DEFAULT false,
    match_details   JSONB,                       -- Details of any matches
    confidence      NUMERIC(5,2),                -- Match confidence percentage
    screened_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    screened_by     VARCHAR(50) NOT NULL,         -- 'system', 'manual', user ID
    resolved_at     TIMESTAMPTZ,
    resolution      VARCHAR(30),                 -- 'false_positive', 'confirmed_match', 'pending'
    resolved_by     UUID REFERENCES "user"(id)
);

CREATE INDEX idx_sanctions_vendor ON sanctions_screening(vendor_id, screened_at DESC);

CREATE TABLE data_processing_agreement (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
        -- draft | sent | executed | expired | terminated
    personal_data_categories TEXT[],             -- e.g., '{employee_data, customer_pii, financial_records}'
    processing_purposes     TEXT[],
    data_residency_countries CHAR(2)[],          -- ISO 3166-1 codes
    executed_date   DATE,
    expiry_date     DATE,
    contract_id     UUID REFERENCES contract(id),
    document_id     UUID REFERENCES document(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### DORA ICT Register (Financial Services)

```sql
-- Mirrors EU DORA ITS 2024/2956 register template fields
CREATE TABLE ict_contractual_arrangement (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id             UUID NOT NULL REFERENCES organisation(id),
    vendor_id                   UUID NOT NULL REFERENCES vendor(id),
    arrangement_ref_number      VARCHAR(100) NOT NULL,  -- DORA: contractual arrangement reference number
    ict_service_type            VARCHAR(100) NOT NULL,   -- DORA: type of ICT services
    function_supported          VARCHAR(255),            -- Business function supported
    is_critical_important       BOOLEAN NOT NULL DEFAULT false,  -- DORA: critical or important function
    start_date                  DATE NOT NULL,
    end_date                    DATE,
    renewal_type                VARCHAR(30),             -- 'auto_renew', 'manual_renew', 'fixed_term'
    annual_cost                 NUMERIC(15,2),
    cost_currency               CHAR(3) REFERENCES currency(code),
    data_location_countries     CHAR(2)[],               -- Where data is processed/stored
    subcontracting_allowed      BOOLEAN NOT NULL DEFAULT false,
    exit_plan_documented        BOOLEAN NOT NULL DEFAULT false,
    audit_rights_included       BOOLEAN NOT NULL DEFAULT false,
    last_audit_date             DATE,
    last_reported_date          DATE,                    -- Last reported to competent authority
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, arrangement_ref_number)
);
```

### Contract Lifecycle Management

```sql
CREATE TABLE contract (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    contract_number VARCHAR(100),
    title           VARCHAR(500) NOT NULL,
    contract_type   VARCHAR(50) NOT NULL,        -- 'master_agreement', 'sow', 'nda', 'sla', 'amendment', 'dpa'
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
        -- draft | in_review | negotiation | pending_signature | executed | active | expired | terminated
    parent_contract_id UUID REFERENCES contract(id),  -- For amendments / SOWs under a master
    effective_date  DATE,
    expiry_date     DATE,
    termination_date DATE,
    auto_renew      BOOLEAN NOT NULL DEFAULT false,
    renewal_notice_days INTEGER,                 -- Days before expiry to send notice
    total_value     NUMERIC(15,2),
    currency_code   CHAR(3) REFERENCES currency(code),
    owner_id        UUID REFERENCES "user"(id),  -- Internal contract owner
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_contract_vendor ON contract(vendor_id);
CREATE INDEX idx_contract_expiry ON contract(organisation_id, expiry_date);

CREATE TABLE contract_obligation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contract(id) ON DELETE CASCADE,
    obligation_type VARCHAR(50) NOT NULL,        -- 'sla', 'renewal_date', 'price_escalation', 'liability_cap', 'termination_clause'
    description     TEXT NOT NULL,
    due_date        DATE,
    recurrence      VARCHAR(30),                 -- 'one_time', 'monthly', 'quarterly', 'annually'
    responsible_party VARCHAR(20) NOT NULL,       -- 'buyer', 'vendor', 'mutual'
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    extracted_by    VARCHAR(20),                 -- 'manual', 'ai'
    confidence      NUMERIC(5,2),                -- AI extraction confidence (0-100)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE contract_version (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contract(id) ON DELETE CASCADE,
    version_number  INTEGER NOT NULL,
    document_id     UUID NOT NULL REFERENCES document(id),
    change_summary  TEXT,
    uploaded_by     UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (contract_id, version_number)
);

CREATE TABLE contract_signatory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contract(id) ON DELETE CASCADE,
    signer_name     VARCHAR(255) NOT NULL,
    signer_email    VARCHAR(255) NOT NULL,
    signer_title    VARCHAR(100),
    party           VARCHAR(20) NOT NULL,        -- 'buyer', 'vendor'
    sign_order      SMALLINT NOT NULL DEFAULT 1,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
        -- pending | sent | viewed | signed | declined
    signed_at       TIMESTAMPTZ,
    esignature_ref  VARCHAR(255),                -- Reference to eSignature provider envelope/transaction
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Document Management

```sql
CREATE TABLE document (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID REFERENCES vendor(id),
    document_type   VARCHAR(50) NOT NULL,
        -- 'w9', 'w8', 'coi', 'business_licence', 'certification', 'contract', 'invoice', 'bank_letter', 'other'
    file_name       VARCHAR(500) NOT NULL,
    file_size       BIGINT NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    storage_path    VARCHAR(1000) NOT NULL,       -- S3/GCS path
    checksum_sha256 VARCHAR(64) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'uploaded',
        -- uploaded | processing | verified | rejected | expired
    expiry_date     DATE,
    uploaded_by     UUID NOT NULL REFERENCES "user"(id),
    verified_by     UUID REFERENCES "user"(id),
    verified_at     TIMESTAMPTZ,
    extracted_data  JSONB,                        -- AI-extracted metadata from document
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_document_vendor ON document(vendor_id, document_type);
CREATE INDEX idx_document_expiry ON document(organisation_id, expiry_date) WHERE status = 'verified';
```

### Procurement (Purchase Orders & Three-Way Matching)

```sql
CREATE TABLE purchase_order (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    po_number       VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
        -- draft | pending_approval | approved | sent | acknowledged | partially_received | received | closed | cancelled
    order_date      DATE NOT NULL DEFAULT CURRENT_DATE,
    delivery_date   DATE,
    ship_to_address_id UUID REFERENCES vendor_address(id),
    subtotal        NUMERIC(15,2) NOT NULL DEFAULT 0,
    tax_amount      NUMERIC(15,2) NOT NULL DEFAULT 0,
    total_amount    NUMERIC(15,2) NOT NULL DEFAULT 0,
    currency_code   CHAR(3) NOT NULL REFERENCES currency(code),
    payment_terms   VARCHAR(50),
    notes           TEXT,
    contract_id     UUID REFERENCES contract(id),
    created_by      UUID NOT NULL REFERENCES "user"(id),
    approved_by     UUID REFERENCES "user"(id),
    approved_at     TIMESTAMPTZ,
    sent_at         TIMESTAMPTZ,
    acknowledged_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, po_number)
);

CREATE INDEX idx_po_vendor ON purchase_order(vendor_id, status);

CREATE TABLE po_line_item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    po_id           UUID NOT NULL REFERENCES purchase_order(id) ON DELETE CASCADE,
    line_number     SMALLINT NOT NULL,
    description     VARCHAR(500) NOT NULL,
    commodity_code  CHAR(8) REFERENCES unspsc_commodity(code),
    quantity        NUMERIC(12,4) NOT NULL,
    unit_of_measure VARCHAR(20) NOT NULL DEFAULT 'EA',
    unit_price      NUMERIC(15,4) NOT NULL,
    total_price     NUMERIC(15,2) NOT NULL,
    tax_rate        NUMERIC(5,4) DEFAULT 0,
    received_qty    NUMERIC(12,4) NOT NULL DEFAULT 0,
    invoiced_qty    NUMERIC(12,4) NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (po_id, line_number)
);

CREATE TABLE goods_receipt (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    po_id           UUID NOT NULL REFERENCES purchase_order(id),
    grn_number      VARCHAR(50) NOT NULL,
    receipt_date    DATE NOT NULL DEFAULT CURRENT_DATE,
    received_by     UUID NOT NULL REFERENCES "user"(id),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, grn_number)
);

CREATE TABLE goods_receipt_line (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    receipt_id      UUID NOT NULL REFERENCES goods_receipt(id) ON DELETE CASCADE,
    po_line_id      UUID NOT NULL REFERENCES po_line_item(id),
    quantity_received   NUMERIC(12,4) NOT NULL,
    quantity_rejected   NUMERIC(12,4) NOT NULL DEFAULT 0,
    rejection_reason    TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE invoice (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    invoice_number  VARCHAR(100) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'received',
        -- received | matching | matched | exception | approved | paid | disputed | cancelled
    invoice_date    DATE NOT NULL,
    due_date        DATE NOT NULL,
    subtotal        NUMERIC(15,2) NOT NULL,
    tax_amount      NUMERIC(15,2) NOT NULL DEFAULT 0,
    total_amount    NUMERIC(15,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL REFERENCES currency(code),
    payment_reference VARCHAR(100),
    document_id     UUID REFERENCES document(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, vendor_id, invoice_number)
);

CREATE TABLE invoice_line_item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoice(id) ON DELETE CASCADE,
    po_line_id      UUID REFERENCES po_line_item(id),  -- For three-way matching
    line_number     SMALLINT NOT NULL,
    description     VARCHAR(500) NOT NULL,
    quantity        NUMERIC(12,4) NOT NULL,
    unit_price      NUMERIC(15,4) NOT NULL,
    total_price     NUMERIC(15,2) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (invoice_id, line_number)
);

CREATE TABLE three_way_match (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    invoice_line_id UUID NOT NULL REFERENCES invoice_line_item(id),
    po_line_id      UUID NOT NULL REFERENCES po_line_item(id),
    receipt_line_id UUID REFERENCES goods_receipt_line(id),
    match_status    VARCHAR(20) NOT NULL DEFAULT 'pending',
        -- pending | matched | price_variance | quantity_variance | exception
    po_quantity     NUMERIC(12,4) NOT NULL,
    received_qty    NUMERIC(12,4),
    invoiced_qty    NUMERIC(12,4) NOT NULL,
    po_unit_price   NUMERIC(15,4) NOT NULL,
    invoice_unit_price NUMERIC(15,4) NOT NULL,
    price_variance_pct NUMERIC(5,2),
    qty_variance_pct   NUMERIC(5,2),
    tolerance_rule_id  UUID REFERENCES match_tolerance_rule(id),
    matched_at      TIMESTAMPTZ,
    exception_reason TEXT,
    resolved_by     UUID REFERENCES "user"(id),
    resolved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE match_tolerance_rule (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(100) NOT NULL,
    price_tolerance_pct NUMERIC(5,2) NOT NULL DEFAULT 0.00,
    qty_tolerance_pct   NUMERIC(5,2) NOT NULL DEFAULT 0.00,
    max_amount_tolerance NUMERIC(15,2),
    applies_to_category CHAR(8) REFERENCES unspsc_commodity(code),
    is_default      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Approval Workflows

```sql
CREATE TABLE approval_workflow (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(100) NOT NULL,
    entity_type     VARCHAR(30) NOT NULL,        -- 'purchase_order', 'vendor', 'invoice', 'contract'
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE approval_step (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES approval_workflow(id) ON DELETE CASCADE,
    step_order      SMALLINT NOT NULL,
    approver_role_id UUID REFERENCES role(id),
    approver_user_id UUID REFERENCES "user"(id),
    min_amount      NUMERIC(15,2),               -- Threshold: applies when amount >= this
    max_amount      NUMERIC(15,2),
    is_required     BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (workflow_id, step_order)
);

CREATE TABLE approval_request (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES approval_workflow(id),
    entity_type     VARCHAR(30) NOT NULL,
    entity_id       UUID NOT NULL,               -- Polymorphic reference to PO, vendor, invoice, or contract
    current_step    SMALLINT NOT NULL DEFAULT 1,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
        -- pending | in_progress | approved | rejected | cancelled
    requested_by    UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE TABLE approval_decision (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    request_id      UUID NOT NULL REFERENCES approval_request(id) ON DELETE CASCADE,
    step_id         UUID NOT NULL REFERENCES approval_step(id),
    approver_id     UUID NOT NULL REFERENCES "user"(id),
    decision        VARCHAR(10) NOT NULL,        -- 'approved', 'rejected'
    comments        TEXT,
    decided_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Performance & Scorecards

```sql
CREATE TABLE vendor_scorecard (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    overall_score   NUMERIC(5,2),                -- 0-100
    on_time_delivery_pct    NUMERIC(5,2),
    invoice_accuracy_pct    NUMERIC(5,2),
    quality_ncr_count       INTEGER DEFAULT 0,
    responsiveness_score    NUMERIC(5,2),
    is_auto_generated       BOOLEAN NOT NULL DEFAULT false,
    generated_at    TIMESTAMPTZ,
    reviewed_by     UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scorecard_vendor_period ON vendor_scorecard(vendor_id, period_start DESC);

CREATE TABLE non_conformance_report (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    po_id           UUID REFERENCES purchase_order(id),
    ncr_number      VARCHAR(50) NOT NULL,
    severity        VARCHAR(10) NOT NULL,        -- 'minor', 'major', 'critical'
    category        VARCHAR(50) NOT NULL,        -- 'quality', 'delivery', 'documentation', 'compliance'
    description     TEXT NOT NULL,
    corrective_action TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'open',
        -- open | investigating | corrective_action | closed
    reported_by     UUID NOT NULL REFERENCES "user"(id),
    closed_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, ncr_number)
);
```

### Messaging & Audit

```sql
CREATE TABLE message (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    thread_id       UUID REFERENCES message(id), -- Parent message for threading
    sender_type     VARCHAR(10) NOT NULL,         -- 'buyer', 'vendor'
    sender_id       UUID NOT NULL,                -- References user or vendor_contact
    subject         VARCHAR(500),
    body            TEXT NOT NULL,
    is_read         BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    user_id         UUID REFERENCES "user"(id),
    action          VARCHAR(50) NOT NULL,         -- 'create', 'update', 'delete', 'approve', 'reject', 'login'
    entity_type     VARCHAR(50) NOT NULL,         -- 'vendor', 'purchase_order', 'contract', etc.
    entity_id       UUID NOT NULL,
    old_values      JSONB,
    new_values      JSONB,
    ip_address      INET,
    user_agent      VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_org_time ON audit_log(organisation_id, created_at DESC);

-- Partition audit_log by month for performance
-- CREATE TABLE audit_log ... PARTITION BY RANGE (created_at);
```

### Spend Analytics

```sql
CREATE TABLE spend_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    invoice_id      UUID REFERENCES invoice(id),
    po_id           UUID REFERENCES purchase_order(id),
    commodity_code  CHAR(8) REFERENCES unspsc_commodity(code),
    department      VARCHAR(100),
    cost_centre     VARCHAR(50),
    amount          NUMERIC(15,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL REFERENCES currency(code),
    amount_usd      NUMERIC(15,2),               -- Normalised to USD for cross-currency analytics
    spend_date      DATE NOT NULL,
    is_anomaly      BOOLEAN NOT NULL DEFAULT false,
    anomaly_reason  TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_spend_vendor ON spend_record(vendor_id, spend_date);
CREATE INDEX idx_spend_org_date ON spend_record(organisation_id, spend_date);
CREATE INDEX idx_spend_category ON spend_record(commodity_code, spend_date);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & Multi-Tenancy | 6 | organisation, user, role, permission, role_permission, user_role |
| Reference Data | 8 | country, subdivision, currency, unspsc_segment/family/class/commodity, compliance_framework, risk_tier |
| Vendor Management | 5 | vendor, vendor_address, vendor_contact, vendor_bank_account, vendor_category |
| Compliance & Risk | 6 | vendor_certification, vendor_credential, risk_assessment, risk_assessment_factor, sanctions_screening, data_processing_agreement |
| DORA ICT Register | 1 | ict_contractual_arrangement |
| Contract Lifecycle | 4 | contract, contract_obligation, contract_version, contract_signatory |
| Document Management | 1 | document |
| Procurement | 8 | purchase_order, po_line_item, goods_receipt, goods_receipt_line, invoice, invoice_line_item, three_way_match, match_tolerance_rule |
| Approval Workflows | 4 | approval_workflow, approval_step, approval_request, approval_decision |
| Performance | 2 | vendor_scorecard, non_conformance_report |
| Messaging & Audit | 2 | message, audit_log |
| Spend Analytics | 1 | spend_record |
| **Total** | **48** | |

---

## Key Design Decisions

1. **UUID primary keys throughout** — enables distributed ID generation without coordination, supports future multi-region deployment, and prevents enumeration attacks on API endpoints.

2. **Explicit multi-tenancy via `organisation_id`** — every tenant-scoped table includes an `organisation_id` foreign key with PostgreSQL Row-Level Security policies, providing data isolation without schema-per-tenant complexity.

3. **UNSPSC as a first-class hierarchy** — four separate reference tables (segment/family/class/commodity) rather than a single flat table, enabling efficient hierarchical spend analytics queries and proper foreign key integrity.

4. **Separate `vendor_certification` and `vendor_credential` tables** — `vendor_certification` tracks traditional document-based certifications (uploaded PDFs, manual verification), while `vendor_credential` stores W3C Verifiable Credentials with cryptographic proofs for future-proof machine-verifiable attestations.

5. **Explicit three-way matching entity** — `three_way_match` is a first-class table (not computed on-the-fly) that records the match result, variance calculations, and exception resolution, providing a clear audit trail for AP processing.

6. **Polymorphic approval workflow** — a single approval engine (`approval_workflow` / `approval_step` / `approval_request` / `approval_decision`) handles POs, vendors, invoices, and contracts via `entity_type` + `entity_id` columns, avoiding duplicated workflow logic.

7. **DORA register as a dedicated table** — `ict_contractual_arrangement` mirrors the EU DORA ITS template structure with specific fields required by the regulation, enabling direct export to the regulatory XML/XBRL format.

8. **Encrypted bank account data** — `vendor_bank_account.account_number_encrypted` uses `BYTEA` for application-level encryption at rest, with separate key management, rather than storing sensitive financial data in cleartext.

9. **AI extraction confidence tracking** — `contract_obligation.confidence` and `document.extracted_data` support AI-powered extraction workflows while maintaining traceability of automated vs. manual data entry.

10. **Audit log with old/new value capture** — `audit_log` stores both previous and new JSON values for every mutation, providing complete change history for compliance without the complexity of event sourcing.
