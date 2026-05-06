# Standards & API Reference

> Project: Vendor Management System · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

**ISO 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/27001
- Requires organisations to include key suppliers in scope of the ISMS and risk assessment process (Clauses 4, 6, 8). VMS platforms must track vendor ISO 27001 certification status, expiry dates, and associated risk tier. Annex A Organizational Controls define the control framework for third-party risk, including supplier agreements, information access, and monitoring obligations.

**ISO 20400:2017 — Sustainable Procurement Guidance**
- URL: https://www.iso.org/standard/63026.html
- Non-certifiable guidance standard for integrating sustainability into procurement and vendor management decisions. Addresses supplier selection and evaluation, contract management, supply chain risk mitigation, and sustainability monitoring/reporting. Increasingly referenced by ESG-focused organisations when setting vendor qualification criteria.

**ISO 9001:2015 — Quality Management Systems (Clause 8.4 — Supplier Control)**
- URL: https://www.iso.org/standard/62085.html
- Clause 8.4.1 requires documented criteria for evaluating, selecting, and re-evaluating external suppliers based on their ability to supply conforming products and services. A VMS must support configurable evaluation scorecards, periodic re-evaluation scheduling, and retention of supplier approval records to satisfy ISO 9001 audit requirements.

**ISO 31000:2018 — Risk Management Guidelines**
- URL: https://www.iso.org/standard/65694.html
- Provides principles, a framework, and a process for identifying, analysing, evaluating, and treating risks across any organisation. Widely adopted as the reference framework for third-party and vendor risk assessment programmes. A VMS should align its risk scoring models and remediation workflows with the ISO 31000 risk treatment lifecycle (identify → analyse → evaluate → treat → monitor → communicate).

**ISO 27036 — Information Security for Supplier Relationships**
- URL: https://www.iso.org/standard/82905.html
- Multi-part standard providing guidelines on information security within supplier and customer relationships, including due diligence, contractual requirements, and ongoing monitoring. Directly applicable to vendor information security questionnaires and evidence collection workflows within a VMS.

### W3C & IETF Standards

**W3C Verifiable Credentials Data Model 2.0 (May 2025)**
- URL: https://www.w3.org/TR/vc-data-model-2.0/
- W3C Recommendation (published 15 May 2025) defining a standard data model for expressing digital credentials — such as ISO certifications, audit reports, and compliance attestations — in a cryptographically verifiable, tamper-evident format. Enables vendors to present machine-readable credentials to a VMS without relying on manual document uploads and PDF review cycles.

**RFC 7591 — OAuth 2.0 Dynamic Client Registration**
- URL: https://www.rfc-editor.org/rfc/rfc7591
- Defines a protocol for dynamically registering OAuth 2.0 clients with authorisation servers. Relevant for VMS platforms that expose APIs consumed by supplier portals and third-party integrations requiring programmatic client registration.

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- URL: https://www.rfc-editor.org/rfc/rfc6749
- The foundational specification for delegated authorisation used by all major VMS APIs (Coupa, SAP Ariba, Tipalti) for securing API access. VMS integrations must implement OAuth 2.0 client credentials or authorization code flows.

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://www.rfc-editor.org/rfc/rfc7519
- Defines the JWT format used as the bearer token in OAuth 2.0 API authentication for VMS platforms. JWTs carry claims about the authenticated application or user and are validated by each API endpoint.

**RFC 7230–7235 — HTTP/1.1 Semantics**
- URL: https://www.rfc-editor.org/rfc/rfc7230
- Baseline HTTP specification underpinning all REST APIs exposed by vendor management platforms. Relevant for content negotiation, caching headers, and error status codes referenced in vendor API documentation.

### Data Model & API Specifications

**OpenAPI Specification 3.1**
- URL: https://spec.openapis.org/oas/v3.1.0
- The de-facto standard for describing REST APIs, used by procurement platforms (Purchaser, Coupa, Tipalti) to publish machine-readable API definitions. Enables interactive API explorers, automated SDK generation, and contract testing. A VMS should publish an OpenAPI 3.1 spec to facilitate third-party integrations.

**UNSPSC (United Nations Standard Products and Services Code)**
- URL: https://www.ungm.org/Public/UNSPSC
- Global hierarchical taxonomy for classifying products and services using a 10-digit code structured across five levels (Segment → Family → Class → Commodity → Business Function). Standard supplier data models in VMS platforms use UNSPSC to categorise vendors by the goods or services they supply, enabling spend analytics, benchmarking, and category management. Most enterprise VMS platforms ship pre-populated UNSPSC code libraries.

**cXML (Commerce eXtensible Markup Language)**
- URL: https://cxml.org/
- XML-based B2B communication protocol (originally created by Ariba in 1999) used for PunchOut catalogue integration, purchase order transmission, and order acknowledgement between procurement systems and supplier storefronts. Used by SAP Ariba and other enterprise platforms for supplier catalogue connectivity. Relevant where a VMS includes or integrates with catalogue and purchase order capabilities.

**ANSI X12 EDI 850 — Purchase Order**
- URL: https://www.stedi.com/edi/x12/transaction-set/850
- Electronic Data Interchange transaction set for transmitting purchase orders from buyer to supplier systems in a standardised flat-file format. Widely mandated by large enterprise buyers (retail, manufacturing, healthcare). A VMS with purchase order capabilities must accommodate EDI 850 exchange, typically via a middleware EDI gateway. Related transaction sets: EDI 855 (Order Acknowledgement), EDI 810 (Invoice), EDI 997 (Functional Acknowledgement).

### Security & Authentication Standards

**OAuth 2.0 + OpenID Connect (OIDC)**
- OAuth 2.0 URL: https://oauth.net/2/
- OIDC URL: https://openid.net/connect/
- Industry standard for API authorisation (OAuth 2.0) and user authentication with identity federation (OIDC). All major VMS platforms use OAuth 2.0 for API access tokens; OIDC is used for SSO integration with enterprise identity providers (Okta, Azure AD, Google Workspace). A VMS must support both for enterprise procurement teams.

**NIST SP 800-161 Rev. 1 — Cybersecurity Supply Chain Risk Management (C-SCRM)**
- URL: https://csrc.nist.gov/pubs/sp/800/161/r1/final
- NIST guidance for managing cybersecurity risks across the supply chain. C-SCRM is now a named category within the NIST Cybersecurity Framework 2.0 Govern function. Defines practices for vendor vetting, contractual security obligations, and continuous monitoring. VMS risk scoring and questionnaire modules should align with C-SCRM control categories.

**NIST CSF 2.0 — Cybersecurity Framework**
- URL: https://www.nist.gov/cyberframework
- Updated 2024 framework adding a Govern function that makes supply chain and third-party risk management explicit governance obligations. Procurement and IT teams use CSF 2.0 as a reference when designing vendor risk assessment programmes within a VMS.

**SOC 2 (AICPA Trust Services Criteria)**
- URL: https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services
- AICPA auditing standard assessing service organisation controls across five Trust Services Criteria: Security, Availability, Processing Integrity, Confidentiality, and Privacy. SOC 2 Type II reports (covering a rolling 6–12 month audit window) are a primary compliance artefact collected from SaaS vendors during onboarding. A VMS must track report expiry, scope, and exception findings.

**GDPR Article 28 — Data Processing Agreements**
- URL: https://gdpr-info.eu/art-28-gdpr/
- Mandates that controllers (buyers) execute a Data Processing Agreement (DPA) with any processor (vendor) that handles personal data. DPAs must specify the subject matter, duration, nature, and purpose of processing, data types, and mutual obligations. VMS platforms must maintain a register of vendors processing personal data, track DPA execution status, and alert when DPAs require renewal.

**EU DORA (Digital Operational Resilience Act)**
- URL: https://www.eiopa.europa.eu/digital-operational-resilience-act-dora_en
- EU regulation (effective January 2025) requiring financial services firms to identify, assess, and monitor ICT third-party providers. Mandates a register of ICT vendors, contractual requirements for resilience and exit plans, and annual reporting to regulators. Directly drives VMS adoption in European financial institutions and defines specific vendor data fields and risk assessment requirements.

### MCP Server Specifications

Model Context Protocol (MCP) is not currently a ratified standard for vendor management systems. However, VMS platforms that incorporate AI agents for vendor risk scoring, contract analysis, and compliance monitoring may benefit from MCP-compliant tool servers exposing procurement and risk data to LLM-powered agents. The Anthropic MCP specification is available at https://modelcontextprotocol.io/. This is an emerging area without established implementations in commercial VMS products as of May 2026.

---

## Similar Products — Developer Documentation & APIs

### SAP Ariba

- **Description:** Enterprise source-to-pay platform and market leader in supplier management. Covers sourcing, contracts, procurement, invoicing, and supplier network connectivity. Used by the majority of Fortune 500 procurement teams.
- **API Documentation:** https://developer.ariba.com/
- **SAP Help Portal (Supplier Data API):** https://help.sap.com/doc/20b17342159d41bc92ed8fa45c1327e1/cloud/en-US/02c27ed9ed784bb4b971a950192341e6.pdf
- **SDKs/Libraries:** No official SDK; integrations are via REST APIs using standard HTTP clients. Community Python clients exist on GitHub.
- **Developer Guide:** https://help.sap.com/doc/2fbe520459be441d96f9292813c61374/cloud/en-US/980edbc352864b4ba7a252a30075da9e.pdf
- **Standards:** REST/JSON; cXML for PunchOut and order processing; OAuth 2.0 for authentication
- **Authentication:** OAuth 2.0 (client credentials grant); API Key required for developer portal registration; tokens expire after 1440 seconds (24 minutes)

### Coupa

- **Description:** Business Spend Management platform with supplier management, procurement, invoicing, and spend analytics. Strong mid-market and enterprise adoption. Known for supplier community network (CSP).
- **API Documentation:** https://compass.coupa.com/en-us/products/product-documentation/integration-technical-documentation/the-coupa-core-api
- **Suppliers API:** https://compass.coupa.com/en-us/products/product-documentation/integration-technical-documentation/the-coupa-core-api/resources/reference-data-resources/suppliers-api-(suppliers)
- **Supplier Information API:** https://compass.coupa.com/en-us/products/product-documentation/integration-technical-documentation/the-coupa-core-api/resources/reference-data-resources/supplier-information-api-(supplier_information)
- **SDKs/Libraries:** No official SDK; REST API with JSON and XML support. Community OpenAPI definition available via api-evangelist on GitHub.
- **Developer Guide:** https://compass.coupa.com/en-us/products/product-documentation/integration-technical-documentation
- **Standards:** REST/JSON and XML; OpenAPI-compatible; OAuth 2.0 or API Key authentication
- **Authentication:** OAuth 2.0 or API Key (Bearer token in Authorization header)

### ServiceNow Vendor Risk Management (GRC)

- **Description:** Enterprise GRC platform with a dedicated Vendor Risk Management module for managing third-party risk, vendor portfolio, and remediation workflows. Widely used in large financial services, healthcare, and public sector organisations.
- **API Documentation:** https://developer.servicenow.com/dev.do#!/reference/api/vancouver/rest
- **Table API (VRM data):** https://docs.servicenow.com/bundle/tokyo-application-development/page/integrate/inbound-rest/concept/c_TableAPI.html
- **SDKs/Libraries:** ServiceNow JavaScript SDK (server-side); community Python pysnow library; official REST API usable with any HTTP client
- **Developer Guide:** https://developer.servicenow.com/
- **Standards:** REST/JSON; supports OpenAPI for custom scoped app APIs; GRC data spread across multiple ServiceNow tables accessible via Table API
- **Authentication:** OAuth 2.0 (authorization code flow); Basic Auth supported for service accounts

### Tipalti

- **Description:** Accounts payable automation and global mass payments platform with vendor onboarding, tax compliance (W-9/W-8 collection), and payment processing. Strong for organisations managing large numbers of payees (publishers, marketplaces, gig platforms).
- **API Documentation:** https://help.tipalti.com/hc/en-us/articles/30718248220823-Procurement-REST-API-documentation
- **Developer Hub:** https://developer.tipalti.com/
- **SDKs/Libraries:** REST API with JSON; no official SDK; integrations via standard HTTP clients
- **Developer Guide:** https://developer.tipalti.com/
- **Standards:** REST/JSON; OpenAPI-compatible; OAuth 2.0 for authentication
- **Authentication:** OAuth 2.0 (client credentials grant)

### Procurify

- **Description:** Cloud procurement software targeting SMB and mid-market organisations. Covers vendor management, purchase order approvals, spend analytics, and budget tracking. Simpler than enterprise platforms.
- **API Documentation:** https://developer.procurify.com/
- **SDKs/Libraries:** REST API consuming and publishing JSON; no official SDK
- **Developer Guide:** https://success.procurify.com/en/articles/9002277-does-procurify-offer-api
- **Standards:** REST/JSON; evolving API under active development
- **Authentication:** API Key (Bearer token)

### Zip (Zip HQ)

- **Description:** Intake and procurement orchestration platform enabling cross-departmental vendor request workflows, vendor onboarding, and spend visibility. Positioned as the orchestration layer sitting above point solutions like Coupa or Ariba.
- **API Documentation:** https://ziphq.com/capabilities/integration-ecosystem
- **Developer Docs:** https://docs.ziphq.com/
- **SDKs/Libraries:** REST API with JSON; App Studio for building custom integrations without code
- **Developer Guide:** https://ziphq.com/products/app-studio
- **Standards:** REST/JSON; supports REST/SOAP endpoints for custom integration actions and triggers
- **Authentication:** OAuth 2.0

### Kissflow Procurement

- **Description:** No-code/low-code workflow automation platform with a built-in supplier management app covering vendor data, onboarding workflows, performance tracking, and procurement request portals. Targets mid-market enterprises seeking configurability without custom development.
- **API Documentation:** https://api.kissflow.com/
- **Developer Portal:** https://developers.kissflow.com/
- **SDKs/Libraries:** REST API with JSON; JavaScript and Python SDK for server-side scripting; HTTP Connector for custom REST integrations
- **Developer Guide:** https://community.kissflow.com/t/h7yzwhd/api-and-sdk-documentation
- **Standards:** REST/JSON; supports webhooks; OpenAPI-compatible endpoints
- **Authentication:** API Key (Bearer token); OAuth 2.0 for enterprise SSO integrations

### JAGGAER One

- **Description:** AI-powered procurement and supplier management suite covering direct and indirect sourcing, supplier qualification, R&D procurement, and supplier collaboration. Targets enterprise and regulated industries.
- **API Documentation:** https://www.jaggaer.com/solutions/integrations
- **Integration Guide (PDF):** https://www.jaggaer.com/wp-content/uploads/2024/06/JAGGAER-Integration-via-JAGGAER-Public-APIs.pdf
- **SDKs/Libraries:** Public REST APIs with JSON; community Python client available on GitHub (UCLALibrary/jaggaer-api)
- **Developer Guide:** https://www.jaggaer.com/resources
- **Standards:** REST/JSON; cXML for PunchOut; EDI for direct procurement
- **Authentication:** OAuth 2.0

---

## Notes

**Emerging areas not yet standardised:**
- AI-native vendor risk scoring: No ISO or NIST standard currently governs the use of machine learning models for vendor risk assessment. Buyers rely on proprietary scoring algorithms from vendors such as BitSight, SecurityScorecard, and Hyperproof. This is a gap an open-source VMS with transparent, explainable AI scoring could address.
- Supplier credential sharing: W3C Verifiable Credentials 2.0 (May 2025) provides a foundation for vendors sharing cryptographically verified certifications (ISO 27001, SOC 2, etc.) directly with buyer systems, eliminating manual document upload and review. This pattern is not yet broadly implemented in commercial VMS platforms.
- ESG and sustainability data: UNSPSC covers product/service categorisation, but no widely adopted standard yet exists for machine-readable ESG supplier scorecards. ISO 20400 provides guidance but not a data exchange format.
- EU DORA compliance: The regulation's data model for ICT vendor registers is defined in regulatory technical standards (RTS) published by EBA/EIOPA/ESMA, not in an open API standard. VMS platforms targeting financial services must map their data models to DORA RTS requirements, which are evolving through 2025–2026.
