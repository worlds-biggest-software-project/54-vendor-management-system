# Data Model Suggestion 4: Graph-Relational

> Project: Vendor Management System · Created: 2026-05-12

## Philosophy

The graph-relational model combines a traditional PostgreSQL relational layer for operational CRUD (vendor records, purchase orders, invoices, contracts) with a property graph layer for relationship-heavy queries. Vendor management is fundamentally a relationship-centric domain: vendors supply goods to business units, hold contracts that reference other contracts, employ contacts who interact with buyer contacts, present compliance certifications issued by third-party auditors, subcontract work to other vendors who may also be direct suppliers, and share beneficial ownership structures that create conflict-of-interest risks. These interconnections are precisely what graph databases excel at traversing.

The graph layer uses PostgreSQL's `ltree` extension for hierarchical data (UNSPSC taxonomy, organisational structure, contract parent-child hierarchies) and a pair of generic `graph_node` / `graph_edge` tables for arbitrary relationship traversal. This avoids requiring a separate graph database (Neo4j, Amazon Neptune) while providing graph-like query capabilities through recursive CTEs and ltree path queries. For deployments that need full graph database power, the `graph_edge` table can serve as a synchronisation source for a dedicated graph database.

This architecture is motivated by real-world VMS requirements that are poorly served by purely relational models: "show me all vendors that share a beneficial owner with any of our current vendors" (conflict of interest), "trace the subcontracting chain for this contract through all tiers" (supply chain transparency for DORA and ESG), "find all entities connected to a sanctioned entity within 2 hops" (sanctions risk propagation), and "map the complete vendor ecosystem for this business function" (concentration risk). SAP Ariba's 6M+ supplier network is fundamentally a graph; Graphite Connect's shared supplier profiles create inter-organisation edges. The graph-relational model makes these relationships queryable.

**Best for:** Organisations with complex vendor ecosystems, multi-tier supply chains, beneficial ownership analysis requirements, conflict-of-interest detection, DORA subcontracting chain visibility, and ESG supply chain traceability needs.

**Trade-offs:**
- (+) Natural representation of multi-tier supply chains and subcontracting relationships
- (+) Conflict-of-interest and beneficial ownership analysis via graph traversal
- (+) Sanctions risk propagation queries ("who is connected to this sanctioned entity?")
- (+) DORA subcontracting chain visibility without recursive self-joins
- (+) Concentration risk analysis ("how many critical functions depend on this vendor's infrastructure?")
- (+) Shared supplier network modeling (Graphite Connect-style cross-organisation profiles)
- (+) All in PostgreSQL; no separate graph database required
- (-) Graph queries via recursive CTEs are less performant than native graph databases for deep traversals (> 5 hops)
- (-) Generic `graph_edge` table can become a "relationship soup" without strong governance
- (-) Team must learn graph query patterns (recursive CTEs, ltree); less mainstream than pure relational
- (-) Dual storage (relational + graph) means some data is partially duplicated
- (-) More complex write path: operational changes must update both relational tables and graph edges
- (-) Tooling support for graph queries in ORMs is limited

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| UNSPSC | Hierarchical taxonomy stored as `ltree` paths; efficient ancestor/descendant queries for category rollups |
| ISO 3166-1/2 | Country/subdivision hierarchy as `ltree`; enables regional aggregation via path queries |
| EU DORA | Subcontracting chains modeled as graph edges (`SUBCONTRACTS_TO`); enables regulatory reporting on ICT dependency depth |
| ISO 31000 | Risk propagation through vendor relationships; graph traversal identifies cascading risk |
| GDPR Article 28 | Data processing chains through subprocessors modeled as edges; enables sub-processor disclosure tracking |
| ISO 27001 / SOC 2 | Certification relationships linking vendors to auditors to frameworks as graph paths |
| OFAC / EU Sanctions | Sanctions risk propagation: flag all entities within N hops of a sanctioned node |
| W3C VC 2.0 | Issuer-holder-verifier triangle naturally maps to graph nodes and edges |

---

## Graph Infrastructure

### Core Graph Tables

```sql
-- Enable ltree extension for hierarchical data
CREATE EXTENSION IF NOT EXISTS ltree;

-- Graph nodes: every entity that participates in relationships
CREATE TABLE graph_node (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID,                        -- NULL for cross-org nodes (shared suppliers)
    node_type       VARCHAR(50) NOT NULL,
        -- 'vendor', 'organisation', 'person', 'contract', 'business_unit',
        -- 'ict_service', 'certification_body', 'auditor', 'jurisdiction'
    entity_id       UUID NOT NULL,               -- FK to the operational table (vendor.id, contract.id, etc.)
    label           VARCHAR(500) NOT NULL,        -- Display name
    properties      JSONB NOT NULL DEFAULT '{}',  -- Additional node properties for graph queries
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (node_type, entity_id)
);

CREATE INDEX idx_gn_type ON graph_node(node_type);
CREATE INDEX idx_gn_org ON graph_node(organisation_id);
CREATE INDEX idx_gn_entity ON graph_node(entity_id);
CREATE INDEX idx_gn_props ON graph_node USING GIN(properties);

-- Graph edges: typed, directed relationships between nodes
CREATE TABLE graph_edge (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_node_id  UUID NOT NULL REFERENCES graph_node(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES graph_node(id) ON DELETE CASCADE,
    edge_type       VARCHAR(50) NOT NULL,
        -- Vendor relationships:
        --   'SUPPLIES_TO', 'SUBCONTRACTS_TO', 'PARENT_COMPANY_OF', 'SUBSIDIARY_OF',
        --   'BENEFICIAL_OWNER_OF', 'SHARES_OWNERSHIP_WITH'
        -- Contract relationships:
        --   'GOVERNED_BY', 'AMENDMENT_OF', 'SOW_UNDER', 'REFERENCES'
        -- Person relationships:
        --   'WORKS_FOR', 'PRIMARY_CONTACT_FOR', 'AUTHORIZED_SIGNATORY_FOR',
        --   'BOARD_MEMBER_OF', 'DIRECTOR_OF'
        -- Compliance relationships:
        --   'CERTIFIED_BY', 'AUDITED_BY', 'CERTIFIED_UNDER', 'SCREENS_AGAINST'
        -- Service relationships:
        --   'PROVIDES_SERVICE', 'DEPENDS_ON', 'HOSTS_DATA_IN'
    properties      JSONB NOT NULL DEFAULT '{}',  -- Edge-specific attributes
    -- Example properties for SUBCONTRACTS_TO:
    -- {"contract_ref": "SUB-2026-001", "scope": "data_hosting", "tier": 2, "percentage": 40}
    -- Example properties for BENEFICIAL_OWNER_OF:
    -- {"ownership_pct": 35.5, "verified_date": "2026-01-15", "source": "company_registry"}
    weight          NUMERIC(5,2) DEFAULT 1.0,    -- For weighted graph algorithms
    valid_from      TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_to        TIMESTAMPTZ,                 -- NULL = currently active
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ge_source ON graph_edge(source_node_id, edge_type);
CREATE INDEX idx_ge_target ON graph_edge(target_node_id, edge_type);
CREATE INDEX idx_ge_type ON graph_edge(edge_type);
CREATE INDEX idx_ge_active ON graph_edge(source_node_id, target_node_id)
    WHERE valid_to IS NULL;
CREATE INDEX idx_ge_props ON graph_edge USING GIN(properties);

-- Prevent duplicate active edges of the same type between the same nodes
CREATE UNIQUE INDEX idx_ge_unique_active
    ON graph_edge(source_node_id, target_node_id, edge_type)
    WHERE valid_to IS NULL;
```

### Hierarchical Data with ltree

```sql
-- UNSPSC hierarchy as ltree for efficient ancestor/descendant queries
CREATE TABLE unspsc_taxonomy (
    code            VARCHAR(8) PRIMARY KEY,
    title           VARCHAR(255) NOT NULL,
    level           SMALLINT NOT NULL,           -- 1=segment, 2=family, 3=class, 4=commodity
    path            LTREE NOT NULL,              -- e.g., '43.4323.432315.43231507'
    parent_code     VARCHAR(8)
);

CREATE INDEX idx_unspsc_path ON unspsc_taxonomy USING GIST(path);
CREATE INDEX idx_unspsc_path_btree ON unspsc_taxonomy USING BTREE(path);

-- Example data:
-- code='43'        title='IT/Telecom'            path='43'              level=1
-- code='4323'      title='Software'              path='43.4323'         level=2
-- code='432315'    title='Business Software'     path='43.4323.432315'  level=3
-- code='43231507'  title='ERP Software'          path='43.4323.432315.43231507' level=4

-- Organisation hierarchy as ltree
CREATE TABLE org_unit (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(50) NOT NULL,
    path            LTREE NOT NULL,              -- e.g., 'acme.engineering.platform'
    unit_type       VARCHAR(30),                 -- 'company', 'division', 'department', 'team'
    head_user_id    UUID REFERENCES "user"(id),
    cost_centre     VARCHAR(50),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_org_unit_path ON org_unit USING GIST(path);
```

---

## Operational Relational Tables

### Organisation & Users

```sql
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

-- Role and permission tables (same as Model 1, omitted for brevity)
```

### Vendor Master

```sql
CREATE TABLE vendor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_number   VARCHAR(50),
    legal_name      VARCHAR(500) NOT NULL,
    trade_name      VARCHAR(500),
    tax_id          VARCHAR(100),
    tax_id_type     VARCHAR(20),
    duns_number     VARCHAR(13),
    lei             VARCHAR(20),
    website         VARCHAR(500),
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    risk_tier       VARCHAR(20),
    risk_score      NUMERIC(5,2),
    payment_terms   VARCHAR(50),
    payment_method  VARCHAR(30) DEFAULT 'invoice',
    po_method       VARCHAR(30) DEFAULT 'email',
    currency_code   CHAR(3),
    primary_country_code CHAR(2),
    onboarded_at    TIMESTAMPTZ,
    offboarded_at   TIMESTAMPTZ,
    -- Graph reference: auto-populated trigger creates a graph_node when vendor is created
    graph_node_id   UUID REFERENCES graph_node(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_vendor_org_status ON vendor(organisation_id, status);
CREATE INDEX idx_vendor_graph ON vendor(graph_node_id);

-- Trigger: automatically create/update graph_node when vendor is created/updated
-- CREATE OR REPLACE FUNCTION sync_vendor_to_graph() RETURNS TRIGGER AS $$
-- BEGIN
--     INSERT INTO graph_node (node_type, entity_id, label, organisation_id, properties)
--     VALUES ('vendor', NEW.id, NEW.legal_name, NEW.organisation_id,
--             jsonb_build_object('status', NEW.status, 'risk_tier', NEW.risk_tier,
--                                'risk_score', NEW.risk_score, 'country', NEW.primary_country_code))
--     ON CONFLICT (node_type, entity_id) DO UPDATE
--     SET label = EXCLUDED.label, properties = EXCLUDED.properties, updated_at = now();
--     
--     NEW.graph_node_id = (SELECT id FROM graph_node WHERE node_type = 'vendor' AND entity_id = NEW.id);
--     RETURN NEW;
-- END;
-- $$ LANGUAGE plpgsql;

CREATE TABLE vendor_address (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id) ON DELETE CASCADE,
    address_type    VARCHAR(20) NOT NULL DEFAULT 'primary',
    street_line_1   VARCHAR(500) NOT NULL,
    street_line_2   VARCHAR(500),
    city            VARCHAR(255) NOT NULL,
    state_province  VARCHAR(10),
    postal_code     VARCHAR(20),
    country_code    CHAR(2) NOT NULL,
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
    -- Graph reference: contacts are nodes connected to vendor nodes
    graph_node_id   UUID REFERENCES graph_node(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE vendor_bank_account (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id) ON DELETE CASCADE,
    bank_name       VARCHAR(255) NOT NULL,
    account_name    VARCHAR(255) NOT NULL,
    account_number_encrypted BYTEA NOT NULL,
    routing_number  VARCHAR(50),
    swift_bic       VARCHAR(11),
    iban            VARCHAR(34),
    currency_code   CHAR(3),
    is_primary      BOOLEAN NOT NULL DEFAULT false,
    verified_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Compliance, Risk & Certifications

```sql
CREATE TABLE vendor_certification (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id) ON DELETE CASCADE,
    framework_code  VARCHAR(50) NOT NULL,
    certificate_number VARCHAR(100),
    issued_date     DATE,
    expiry_date     DATE,
    issuing_body    VARCHAR(255),
    scope           TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    document_id     UUID REFERENCES document(id),
    verified_at     TIMESTAMPTZ,
    verified_by     UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
-- Graph edges: vendor --CERTIFIED_BY--> auditor, vendor --CERTIFIED_UNDER--> framework

CREATE TABLE risk_assessment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    assessment_type VARCHAR(30) NOT NULL,
    inherent_risk_score  NUMERIC(5,2),
    residual_risk_score  NUMERIC(5,2),
    risk_tier       VARCHAR(20),
    assessment_date DATE NOT NULL DEFAULT CURRENT_DATE,
    next_review_date DATE,
    factors         JSONB NOT NULL DEFAULT '[]',  -- [{name, weight, score, source}]
    findings_summary TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE sanctions_screening (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    screening_type  VARCHAR(30) NOT NULL,
    lists_checked   TEXT[] NOT NULL,
    match_found     BOOLEAN NOT NULL DEFAULT false,
    match_details   JSONB,
    screened_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolution      VARCHAR(30),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Beneficial ownership (for conflict-of-interest and sanctions propagation)
CREATE TABLE beneficial_owner (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id) ON DELETE CASCADE,
    owner_name      VARCHAR(500) NOT NULL,
    owner_type      VARCHAR(20) NOT NULL,        -- 'individual', 'entity'
    ownership_pct   NUMERIC(5,2),
    country_code    CHAR(2),
    tax_id          VARCHAR(100),
    is_pep          BOOLEAN NOT NULL DEFAULT false,  -- Politically Exposed Person
    verification_source VARCHAR(100),            -- 'company_registry', 'self_declared', 'kyc_provider'
    verified_at     TIMESTAMPTZ,
    -- Graph node: connected to vendor via BENEFICIAL_OWNER_OF edge
    graph_node_id   UUID REFERENCES graph_node(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Contracts

```sql
CREATE TABLE contract (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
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
    -- Graph node: connected to vendor and parent contract via edges
    graph_node_id   UUID REFERENCES graph_node(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
-- Graph edges: contract --GOVERNED_BY--> vendor, amendment --AMENDMENT_OF--> master_contract

CREATE TABLE contract_obligation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contract(id) ON DELETE CASCADE,
    obligation_type VARCHAR(50) NOT NULL,
    description     TEXT NOT NULL,
    due_date        DATE,
    recurrence      VARCHAR(30),
    responsible_party VARCHAR(20) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    extracted_by    VARCHAR(20),
    confidence      NUMERIC(5,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Procurement (Purchase Orders, Invoices, Three-Way Matching)

```sql
-- Standard relational tables for PO, invoice, three-way matching
-- Same structure as Data Model Suggestion 1 (purchase_order, po_line_item,
-- goods_receipt, goods_receipt_line, invoice, invoice_line_item, three_way_match)
-- Omitted for brevity — graph layer does not alter procurement table design

CREATE TABLE purchase_order (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    po_number       VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    order_date      DATE NOT NULL DEFAULT CURRENT_DATE,
    delivery_date   DATE,
    total_amount    NUMERIC(15,2) NOT NULL DEFAULT 0,
    currency_code   CHAR(3) NOT NULL,
    contract_id     UUID REFERENCES contract(id),
    created_by      UUID NOT NULL REFERENCES "user"(id),
    approved_by     UUID REFERENCES "user"(id),
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, po_number)
);

CREATE TABLE po_line_item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    po_id           UUID NOT NULL REFERENCES purchase_order(id) ON DELETE CASCADE,
    line_number     SMALLINT NOT NULL,
    description     VARCHAR(500) NOT NULL,
    commodity_code  VARCHAR(8),                  -- UNSPSC code (references unspsc_taxonomy)
    quantity        NUMERIC(12,4) NOT NULL,
    unit_price      NUMERIC(15,4) NOT NULL,
    total_price     NUMERIC(15,2) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (po_id, line_number)
);

-- invoice, invoice_line_item, goods_receipt, goods_receipt_line, three_way_match
-- (same structure as Model 1; omitted for brevity)
```

### Documents, Messaging, Audit

```sql
-- Same structure as Model 1 (document, message, audit_log)
-- Omitted for brevity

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
    extracted_data  JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(50) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    old_values      JSONB,
    new_values      JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

---

## Graph Query Examples

### Subcontracting Chain Traversal (DORA Compliance)

```sql
-- Find all subcontractors in the chain for a given vendor, up to 5 tiers deep
WITH RECURSIVE subcontract_chain AS (
    -- Base: direct subcontractors of the target vendor
    SELECT
        gn_target.entity_id AS vendor_id,
        gn_target.label AS vendor_name,
        ge.properties->>'scope' AS service_scope,
        (ge.properties->>'tier')::INT AS tier,
        1 AS depth,
        ARRAY[gn_source.entity_id] AS path
    FROM graph_edge ge
    JOIN graph_node gn_source ON ge.source_node_id = gn_source.id
    JOIN graph_node gn_target ON ge.target_node_id = gn_target.id
    WHERE gn_source.entity_id = 'vendor-uuid-here'  -- Starting vendor
      AND gn_source.node_type = 'vendor'
      AND ge.edge_type = 'SUBCONTRACTS_TO'
      AND ge.valid_to IS NULL  -- Only active relationships

    UNION ALL

    -- Recurse: subcontractors of subcontractors
    SELECT
        gn_target.entity_id,
        gn_target.label,
        ge.properties->>'scope',
        (ge.properties->>'tier')::INT,
        sc.depth + 1,
        sc.path || gn_source.entity_id
    FROM subcontract_chain sc
    JOIN graph_node gn_source ON gn_source.entity_id = sc.vendor_id AND gn_source.node_type = 'vendor'
    JOIN graph_edge ge ON ge.source_node_id = gn_source.id AND ge.edge_type = 'SUBCONTRACTS_TO' AND ge.valid_to IS NULL
    JOIN graph_node gn_target ON ge.target_node_id = gn_target.id
    WHERE sc.depth < 5  -- Max depth
      AND NOT gn_target.entity_id = ANY(sc.path)  -- Prevent cycles
)
SELECT vendor_id, vendor_name, service_scope, tier, depth, path
FROM subcontract_chain
ORDER BY depth, vendor_name;
```

### Beneficial Ownership Conflict Detection

```sql
-- Find vendors that share a beneficial owner with any of our current vendors
WITH our_vendor_owners AS (
    -- All beneficial owners of our approved vendors
    SELECT DISTINCT
        ge.target_node_id AS owner_node_id,
        gn_owner.label AS owner_name,
        ge.properties->>'ownership_pct' AS ownership_pct,
        gn_vendor.entity_id AS our_vendor_id,
        gn_vendor.label AS our_vendor_name
    FROM graph_edge ge
    JOIN graph_node gn_vendor ON ge.source_node_id = gn_vendor.id
    JOIN graph_node gn_owner ON ge.target_node_id = gn_owner.id
    JOIN vendor v ON v.id = gn_vendor.entity_id
    WHERE gn_vendor.node_type = 'vendor'
      AND ge.edge_type = 'BENEFICIAL_OWNER_OF'
      AND ge.valid_to IS NULL
      AND v.organisation_id = 'org-uuid'
      AND v.status = 'approved'
),
conflicting_vendors AS (
    -- Other vendors with the same beneficial owners
    SELECT DISTINCT
        gn_other.entity_id AS conflicting_vendor_id,
        gn_other.label AS conflicting_vendor_name,
        ovo.owner_name,
        ovo.our_vendor_id,
        ovo.our_vendor_name
    FROM our_vendor_owners ovo
    JOIN graph_edge ge2 ON ge2.target_node_id = ovo.owner_node_id
      AND ge2.edge_type = 'BENEFICIAL_OWNER_OF'
      AND ge2.valid_to IS NULL
    JOIN graph_node gn_other ON ge2.source_node_id = gn_other.id
      AND gn_other.node_type = 'vendor'
      AND gn_other.entity_id != ovo.our_vendor_id
)
SELECT * FROM conflicting_vendors
ORDER BY owner_name, our_vendor_name;
```

### Sanctions Risk Propagation

```sql
-- Find all entities within 2 hops of a sanctioned vendor
WITH RECURSIVE risk_propagation AS (
    -- Base: the sanctioned vendor
    SELECT
        gn.id AS node_id,
        gn.entity_id,
        gn.node_type,
        gn.label,
        0 AS hops,
        ARRAY[gn.id] AS visited
    FROM graph_node gn
    WHERE gn.entity_id = 'sanctioned-vendor-uuid'
      AND gn.node_type = 'vendor'

    UNION ALL

    -- Recurse: entities connected to sanctioned entity
    SELECT
        gn_next.id,
        gn_next.entity_id,
        gn_next.node_type,
        gn_next.label,
        rp.hops + 1,
        rp.visited || gn_next.id
    FROM risk_propagation rp
    JOIN graph_edge ge ON (ge.source_node_id = rp.node_id OR ge.target_node_id = rp.node_id)
      AND ge.valid_to IS NULL
    JOIN graph_node gn_next ON gn_next.id = CASE
        WHEN ge.source_node_id = rp.node_id THEN ge.target_node_id
        ELSE ge.source_node_id
    END
    WHERE rp.hops < 2
      AND NOT gn_next.id = ANY(rp.visited)
)
SELECT DISTINCT entity_id, node_type, label, hops
FROM risk_propagation
WHERE hops > 0
ORDER BY hops, node_type, label;
```

### UNSPSC Hierarchical Spend Analysis with ltree

```sql
-- Total spend for all commodities under "Information Technology" segment
SELECT
    ut.code,
    ut.title,
    ut.level,
    SUM(sr.amount_usd) AS total_spend,
    COUNT(DISTINCT sr.vendor_id) AS vendor_count
FROM spend_record sr
JOIN unspsc_taxonomy ut ON sr.commodity_code = ut.code
WHERE ut.path <@ '43'  -- All descendants of segment 43 (IT/Telecom)
  AND sr.organisation_id = 'org-uuid'
  AND sr.spend_date >= '2026-01-01'
GROUP BY ut.code, ut.title, ut.level
ORDER BY total_spend DESC;

-- Roll up spend to the family level
SELECT
    ut_family.code AS family_code,
    ut_family.title AS family_title,
    SUM(sr.amount_usd) AS total_spend
FROM spend_record sr
JOIN unspsc_taxonomy ut ON sr.commodity_code = ut.code
JOIN unspsc_taxonomy ut_family ON ut.path <@ ut_family.path AND ut_family.level = 2
WHERE sr.organisation_id = 'org-uuid'
  AND sr.spend_date >= '2026-01-01'
GROUP BY ut_family.code, ut_family.title
ORDER BY total_spend DESC;
```

### Concentration Risk Analysis

```sql
-- Which ICT services have all their providers depending on the same infrastructure vendor?
SELECT
    ge_svc.properties->>'service_type' AS ict_service,
    COUNT(DISTINCT gn_provider.entity_id) AS provider_count,
    gn_infra.label AS infrastructure_dependency,
    COUNT(DISTINCT gn_provider.entity_id) FILTER (
        WHERE EXISTS (
            SELECT 1 FROM graph_edge ge_dep
            WHERE ge_dep.source_node_id = gn_provider.id
              AND ge_dep.target_node_id = gn_infra.id
              AND ge_dep.edge_type = 'DEPENDS_ON'
              AND ge_dep.valid_to IS NULL
        )
    ) AS providers_using_same_infra
FROM graph_edge ge_svc
JOIN graph_node gn_provider ON ge_svc.source_node_id = gn_provider.id AND gn_provider.node_type = 'vendor'
JOIN graph_node gn_org ON ge_svc.target_node_id = gn_org.id AND gn_org.node_type = 'organisation'
CROSS JOIN graph_node gn_infra
WHERE ge_svc.edge_type = 'PROVIDES_SERVICE'
  AND ge_svc.valid_to IS NULL
  AND gn_infra.node_type = 'vendor'
  AND gn_org.entity_id = 'org-uuid'
GROUP BY ge_svc.properties->>'service_type', gn_infra.label
HAVING COUNT(DISTINCT gn_provider.entity_id) > 1
ORDER BY providers_using_same_infra DESC;
```

---

## Spend Analytics

```sql
CREATE TABLE spend_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    invoice_id      UUID,
    po_id           UUID,
    commodity_code  VARCHAR(8),                  -- References unspsc_taxonomy
    department_path LTREE,                       -- References org_unit hierarchy
    amount          NUMERIC(15,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL,
    amount_usd      NUMERIC(15,2),
    spend_date      DATE NOT NULL,
    is_anomaly      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_spend_dept_path ON spend_record USING GIST(department_path);
CREATE INDEX idx_spend_vendor ON spend_record(vendor_id, spend_date);

-- Spend by department hierarchy (roll up from teams to divisions)
-- SELECT ... WHERE department_path <@ 'acme.engineering'
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Infrastructure | 2 | graph_node, graph_edge |
| Hierarchical Data (ltree) | 2 | unspsc_taxonomy, org_unit |
| Organisation & Users | 2+ | organisation, user (+ role tables from Model 1) |
| Vendor Management | 4 | vendor, vendor_address, vendor_contact, vendor_bank_account |
| Compliance & Risk | 4 | vendor_certification, risk_assessment, sanctions_screening, beneficial_owner |
| Contracts | 2 | contract, contract_obligation |
| Procurement | 6+ | purchase_order, po_line_item, goods_receipt, goods_receipt_line, invoice, invoice_line_item, three_way_match |
| Documents & Audit | 2 | document, audit_log |
| Spend Analytics | 1 | spend_record |
| **Total** | **~28-35** | Depending on inclusion of role/permission and matching tables |

---

## Key Design Decisions

1. **Generic graph_node / graph_edge tables rather than explicit relationship tables** — instead of creating `vendor_subcontractor`, `vendor_parent_company`, `vendor_beneficial_owner`, and `vendor_certification_issuer` as separate tables, a single pair of graph tables captures all relationship types. This makes it trivial to add new relationship types (just a new `edge_type` value) and enables generic graph traversal queries that work across all relationship types.

2. **`graph_node_id` foreign key on operational tables** — vendor, vendor_contact, contract, and beneficial_owner tables include a `graph_node_id` column linking them to their graph representation. This enables efficient traversal from graph queries back to operational data without a separate lookup.

3. **Temporal edges with `valid_from` / `valid_to`** — graph edges are temporal: a vendor-subcontractor relationship that ended in 2025 is soft-deleted (`valid_to` set) rather than hard-deleted. This supports historical graph queries ("who were this vendor's subcontractors during the 2025 audit period?") and DORA regulatory reporting on historical ICT arrangements.

4. **ltree for UNSPSC and organisational hierarchies** — PostgreSQL's ltree extension provides native ancestor/descendant queries (`<@`, `@>`) with GIST indexing, far more efficient than recursive CTEs for static hierarchies. UNSPSC codes map naturally to ltree paths, enabling hierarchical spend rollups.

5. **Beneficial ownership as a first-class entity** — `beneficial_owner` is an explicit relational table (not just a graph edge) because ownership data has regulatory significance, may require sanctions screening, and needs its own verification workflow. The graph edge (`BENEFICIAL_OWNER_OF`) enables cross-vendor conflict detection.

6. **Edge properties as JSONB** — each graph edge carries relationship-specific attributes in a JSONB `properties` column (ownership percentage, subcontracting scope, contract reference). This avoids needing different edge tables for different relationship types while preserving queryable metadata.

7. **Weight column for graph algorithms** — `graph_edge.weight` supports weighted graph algorithms (shortest path, centrality) that are useful for vendor dependency analysis and concentration risk scoring.

8. **Unique constraint on active edges** — the partial unique index `idx_ge_unique_active` prevents duplicate active relationships of the same type between the same nodes, maintaining data integrity while allowing historical (ended) duplicates.

9. **Operational tables remain relational** — procurement (PO, invoice, three-way matching), documents, and audit logs use standard relational design. The graph layer adds relationship intelligence on top of operational data; it does not replace it for CRUD operations.

10. **Designed for optional Neo4j synchronisation** — the `graph_edge` table structure maps directly to Neo4j's property graph model (nodes with labels and properties, directed edges with types and properties). For deployments requiring deep graph analytics (PageRank on vendor networks, community detection, path analysis beyond 5 hops), the graph tables can be synchronised to a dedicated graph database while PostgreSQL handles operational workloads.
