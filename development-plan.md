# Vendor Management System -- Development Plan

> Project: Vendor Management System (Candidate #54)
> Created: 2026-05-25
> Based on: research.md, features.md, standards.md, README.md, data-model-suggestion-1..4.md

---

## Table of Contents

1. [Technology Decisions](#1-technology-decisions)
2. [Project Structure](#2-project-structure)
3. [Data Model Selection](#3-data-model-selection)
4. [Phase Dependency Graph](#4-phase-dependency-graph)
5. [Phase 1 -- Foundation & Core Infrastructure](#phase-1--foundation--core-infrastructure)
6. [Phase 2 -- Vendor Master & Onboarding Portal](#phase-2--vendor-master--onboarding-portal)
7. [Phase 3 -- Document Management & Compliance Tracking](#phase-3--document-management--compliance-tracking)
8. [Phase 4 -- Procurement Workflow & Three-Way Matching](#phase-4--procurement-workflow--three-way-matching)
9. [Phase 5 -- Contract Lifecycle Management](#phase-5--contract-lifecycle-management)
10. [Phase 6 -- Risk Scoring & Sanctions Screening](#phase-6--risk-scoring--sanctions-screening)
11. [Phase 7 -- Vendor Performance Scorecards](#phase-7--vendor-performance-scorecards)
12. [Phase 8 -- Spend Analytics & Reporting](#phase-8--spend-analytics--reporting)
13. [Phase 9 -- AI-Powered Contract Extraction](#phase-9--ai-powered-contract-extraction)
14. [Phase 10 -- Continuous Risk Monitoring & External Data Feeds](#phase-10--continuous-risk-monitoring--external-data-feeds)
15. [Phase 11 -- DORA, ESG & Regulatory Modules](#phase-11--dora-esg--regulatory-modules)
16. [Phase 12 -- ERP Integrations, API Platform & Ecosystem](#phase-12--erp-integrations-api-platform--ecosystem)
17. [Definition of Done](#definition-of-done)

---

## 1. Technology Decisions

### Backend

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Language | **TypeScript (Node.js 22 LTS)** | Shared language with frontend reduces context-switching; strong type safety; largest npm ecosystem for integrations (QuickBooks, Xero, NetSuite connectors); excellent PostgreSQL driver support (pg, Drizzle ORM); first-class support from all major cloud providers. |
| Framework | **NestJS 11** | Enterprise-grade structure with dependency injection, modules, guards, and interceptors; built-in OpenAPI/Swagger generation (critical -- standards.md mandates OpenAPI 3.1 publication); first-class support for GraphQL alongside REST; well-suited for the multi-module architecture (vendor, procurement, risk, contract modules map to NestJS modules). |
| ORM / Query Builder | **Drizzle ORM** | Type-safe SQL with full control over generated queries; supports PostgreSQL JSONB, arrays, and RLS natively; lightweight compared to Prisma/TypeORM; schema-as-code with migration generation; better JSONB support than TypeORM for the hybrid data model. |
| API Style | **REST (primary) + GraphQL (secondary)** | REST for all CRUD and integration endpoints (aligns with Coupa, Ariba, Tipalti API patterns from standards.md); GraphQL for complex dashboard queries that would otherwise require many REST round-trips (risk dashboard, spend analytics, vendor detail aggregation). |
| Authentication | **OAuth 2.0 + OIDC via Passport.js** | Standards.md mandates OAuth 2.0 / OIDC for enterprise SSO (Okta, Azure AD, Google Workspace); Passport.js has mature strategies for all providers; JWT (RFC 7519) bearer tokens for API authentication. |
| Job Queue | **BullMQ (Redis-backed)** | Required for background processing: sanctions screening, risk score calculation, document AI extraction, three-way matching, report generation, email notifications. BullMQ provides retry, rate limiting, priority queues, and cron scheduling. |
| File Storage | **S3-compatible (MinIO for self-hosted, AWS S3 for cloud)** | Documents (W-9s, COIs, contracts, invoices) require durable object storage; MinIO enables self-hosted deployments without AWS dependency; same S3 API for both environments. |

### Database

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Primary Database | **PostgreSQL 16** | All four data model suggestions are built on PostgreSQL; supports JSONB with GIN indexes, Row-Level Security for multi-tenancy, ltree for hierarchies, table partitioning for audit logs, and UUID generation. No competing database offers this combination. |
| Data Model | **Hybrid Relational + JSONB (Model 3) with selective elements from Models 1 and 4** | See Section 3 below for detailed rationale. |
| Cache | **Redis 7** | Session storage, BullMQ backend, API response caching, and rate limiting. Single dependency for all caching and queueing needs. |
| Search | **PostgreSQL full-text search (Phase 1-8); Elasticsearch (Phase 9+)** | PostgreSQL tsvector/tsquery is sufficient for contract repository search and vendor lookup through Phase 8. Elasticsearch added in Phase 9 for AI-powered contract obligation extraction and cross-document search at scale. |

### Frontend

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Framework | **Next.js 15 (App Router)** | React-based with SSR for initial page loads; server components reduce client bundle; API routes can proxy backend calls; dominant in the TypeScript ecosystem. |
| UI Library | **shadcn/ui + Tailwind CSS 4** | Accessible, composable components; no vendor lock-in (copy-paste, not npm dependency); Tailwind for consistent styling; radix-ui primitives ensure WCAG 2.1 AA compliance. |
| State Management | **TanStack Query (React Query) v5** | Server-state management with caching, optimistic updates, and background refetching; eliminates Redux boilerplate for API-driven applications. |
| Forms | **React Hook Form + Zod** | Performance-optimised form handling; Zod schemas shared between frontend validation and backend API validation; critical for dynamic onboarding forms driven by JSONB form definitions. |
| Data Tables | **TanStack Table v8** | Headless table with sorting, filtering, pagination, and column visibility; required for PO lists, vendor lists, invoice queues, and spend analytics grids. |
| Charts | **Recharts** | React-native charting for spend analytics dashboards, risk score trends, and performance scorecards. |

### DevOps & Deployment

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Containerisation | **Docker + Docker Compose** | Self-hosted deployment target; single `docker compose up` to run the full stack (API, frontend, PostgreSQL, Redis, MinIO). |
| CI/CD | **GitHub Actions** | Automated testing, linting, build, and container image publishing on every PR and merge to main. |
| IaC (optional) | **Terraform modules for AWS/GCP** | For organisations deploying to cloud; optional -- Docker Compose is the primary deployment method. |
| Monitoring | **OpenTelemetry + Prometheus + Grafana** | Distributed tracing, metrics, and dashboards; OpenTelemetry SDK in NestJS for automatic instrumentation. |
| Licence | **Apache 2.0** | Permissive licence allowing commercial use, modification, and distribution; patent grant protects contributors; preferred over MIT for enterprise adoption (explicit patent clause). |

---

## 2. Project Structure

```
vendor-management-system/
|-- apps/
|   |-- api/                          # NestJS backend
|   |   |-- src/
|   |   |   |-- modules/
|   |   |   |   |-- auth/             # Authentication, OAuth 2.0, OIDC, JWT
|   |   |   |   |-- organisation/     # Multi-tenant organisation management
|   |   |   |   |-- user/             # User management, RBAC
|   |   |   |   |-- vendor/           # Vendor CRUD, onboarding workflows
|   |   |   |   |-- document/         # Document upload, storage, AI extraction
|   |   |   |   |-- compliance/       # Certifications, frameworks, questionnaires
|   |   |   |   |-- risk/             # Risk assessment, sanctions screening
|   |   |   |   |-- contract/         # Contract lifecycle, obligations, eSignature
|   |   |   |   |-- procurement/      # PO, invoice, three-way matching, GRN
|   |   |   |   |-- performance/      # Scorecards, NCRs, automated metrics
|   |   |   |   |-- spend/            # Spend analytics, anomaly detection
|   |   |   |   |-- messaging/        # Buyer-vendor messaging
|   |   |   |   |-- notification/     # Email, in-app, webhook notifications
|   |   |   |   |-- integration/      # ERP connectors (QuickBooks, Xero, NetSuite)
|   |   |   |   |-- dora/             # DORA ICT register and reporting
|   |   |   |   |-- esg/              # ESG questionnaires, SMETA tracking
|   |   |   |   |-- audit/            # Audit log queries and exports
|   |   |   |-- common/
|   |   |   |   |-- database/         # Drizzle schema, migrations, RLS policies
|   |   |   |   |-- guards/           # Auth guards, RBAC guards, tenant guards
|   |   |   |   |-- interceptors/     # Audit logging, response transformation
|   |   |   |   |-- pipes/            # Zod validation pipes
|   |   |   |   |-- filters/          # Exception filters, error formatting
|   |   |   |-- app.module.ts
|   |   |   |-- main.ts
|   |   |-- drizzle/                  # Migration files
|   |   |-- test/                     # E2E tests
|   |-- web/                          # Next.js buyer-facing application
|   |   |-- src/
|   |   |   |-- app/                  # App Router pages
|   |   |   |   |-- (auth)/           # Login, SSO, registration
|   |   |   |   |-- (dashboard)/      # Main dashboard
|   |   |   |   |-- vendors/          # Vendor list, detail, onboarding
|   |   |   |   |-- contracts/        # Contract list, detail, obligations
|   |   |   |   |-- procurement/      # POs, invoices, matching
|   |   |   |   |-- risk/             # Risk dashboard, assessments
|   |   |   |   |-- spend/            # Spend analytics
|   |   |   |   |-- settings/         # Org settings, workflows, forms
|   |   |   |-- components/           # Shared React components
|   |   |   |-- hooks/                # Custom React hooks
|   |   |   |-- lib/                  # API client, utilities
|   |-- portal/                       # Next.js supplier-facing portal
|   |   |-- src/
|   |   |   |-- app/
|   |   |   |   |-- onboarding/       # Self-service onboarding forms
|   |   |   |   |-- documents/        # Document upload and status
|   |   |   |   |-- purchase-orders/  # PO acknowledgement
|   |   |   |   |-- invoices/         # Invoice submission
|   |   |   |   |-- messages/         # Communication with buyer
|   |   |   |   |-- profile/          # Vendor profile management
|-- packages/
|   |-- shared/                       # Shared types, Zod schemas, constants
|   |   |-- src/
|   |   |   |-- schemas/             # Zod validation schemas (used by API + frontends)
|   |   |   |-- types/               # TypeScript type definitions
|   |   |   |-- constants/           # Status enums, UNSPSC codes, risk tiers
|   |-- ui/                          # Shared UI components (shadcn/ui customisations)
|   |-- email-templates/             # React Email templates for notifications
|-- docker/
|   |-- docker-compose.yml           # Full-stack local development
|   |-- docker-compose.prod.yml      # Production deployment
|   |-- Dockerfile.api
|   |-- Dockerfile.web
|   |-- Dockerfile.portal
|-- docs/
|   |-- api/                         # OpenAPI 3.1 spec (auto-generated by NestJS)
|   |-- architecture/                # Architecture decision records
|   |-- deployment/                  # Deployment guides
|-- .github/
|   |-- workflows/
|   |   |-- ci.yml                   # Lint, test, build on PR
|   |   |-- release.yml              # Build and publish Docker images on tag
|-- turbo.json                       # Turborepo config for monorepo
|-- package.json                     # Root workspace
```

**Monorepo tooling:** Turborepo manages the workspace with three apps (`api`, `web`, `portal`) and shared packages (`shared`, `ui`, `email-templates`). This mirrors the buyer/supplier interface separation documented in features.md (SAP Ariba, Coupa, and Graphite Connect all maintain separate buyer and supplier portals).

---

## 3. Data Model Selection

**Primary choice: Hybrid Relational + JSONB (Data Model Suggestion 3)** with the following adaptations:

1. **From Model 3 (Hybrid):** JSONB columns for contacts, addresses, custom_fields, compliance_data, and risk_details on the vendor table. JSONB form definitions for configurable onboarding. Embedded line items in purchase orders and invoices for simpler CRUD. ~19 core tables for rapid MVP delivery.

2. **From Model 1 (Normalised):** Promote approval workflows to relational tables (approval_workflow, approval_step, approval_request, approval_decision) rather than embedding in JSONB. Approval workflows are queried, filtered, and reported on independently; JSONB embedding would make this difficult. Keep the polymorphic approval engine design.

3. **From Model 1 (Normalised):** Separate `contract_obligation` table rather than embedding obligations in contract JSONB. Obligations have independent lifecycle (due dates, status, recurrence) and need indexed queries for dashboard widgets ("show all obligations due in 30 days").

4. **From Model 4 (Graph):** Add `ltree` for UNSPSC hierarchy (single `unspsc_taxonomy` table with ltree path instead of four separate tables). Add beneficial_owner table for conflict-of-interest detection in Phase 11.

5. **From Model 2 (Event-Sourced):** Adopt the comprehensive audit_log with old/new value capture as in Model 1, but do NOT adopt full event sourcing. The operational complexity of event sourcing (projection management, event schema versioning, CQRS read models) is disproportionate for an MVP targeting mid-market organisations. The audit_log table provides sufficient compliance evidence for DORA, GDPR, and ISO requirements. Event sourcing can be considered for a future v2 if regulatory demand justifies it.

**Resulting table count:** ~25 core tables (19 from Model 3 + approval workflow tables + contract_obligation + unspsc ltree + beneficial_owner).

---

## 4. Phase Dependency Graph

```
Phase 1: Foundation & Core Infrastructure
   |
   v
Phase 2: Vendor Master & Onboarding Portal ----+
   |                                            |
   v                                            v
Phase 3: Document Mgmt & Compliance         Phase 4: Procurement Workflow
   |                                            |
   v                                            v
Phase 5: Contract Lifecycle Mgmt            Phase 7: Performance Scorecards
   |                                            |
   +--------+--------+                         |
            |                                   |
            v                                   |
Phase 6: Risk Scoring & Sanctions  <-----------+
            |
            v
Phase 8: Spend Analytics & Reporting
            |
            +---------------------------+---------------------------+
            |                           |                           |
            v                           v                           v
Phase 9: AI Contract Extraction   Phase 10: Continuous Risk    Phase 11: DORA, ESG
                                    Monitoring                  & Regulatory
            |                           |                           |
            +---------------------------+---------------------------+
                                        |
                                        v
                            Phase 12: ERP Integrations &
                                  API Platform
```

**Dependency rules:**
- Phase 1 is a prerequisite for all subsequent phases.
- Phase 2 is a prerequisite for Phases 3, 4, 5, 6, 7.
- Phase 3 is a prerequisite for Phase 5 (contracts reference documents).
- Phase 4 is a prerequisite for Phase 7 (performance derived from PO/delivery data) and Phase 8 (spend derived from invoices).
- Phase 5 is a prerequisite for Phase 9 (AI extraction targets contracts).
- Phase 6 is a prerequisite for Phase 10 (continuous monitoring builds on risk scoring).
- Phases 3 and 4 can run in parallel after Phase 2.
- Phases 9, 10, and 11 can run in parallel after Phase 8.
- Phase 12 runs last because it requires stable APIs from all prior phases.

---

## Phase 1 -- Foundation & Core Infrastructure

**Duration:** 4-5 weeks
**Goal:** Bootable monorepo with database, authentication, multi-tenancy, RBAC, and audit logging. No business features -- just the platform that everything else builds on.

### Task 1.1: Monorepo Scaffolding & Dev Environment

**What:** Initialise the Turborepo monorepo with three apps (api, web, portal) and shared packages. Configure TypeScript, ESLint, Prettier, and Vitest. Create Docker Compose for local development with PostgreSQL 16, Redis 7, and MinIO.

**Design:**

```typescript
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": [".next/**", "dist/**"] },
    "dev": { "cache": false, "persistent": true },
    "test": { "dependsOn": ["^build"] },
    "lint": {},
    "db:migrate": { "cache": false }
  }
}

// docker/docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: vms
      POSTGRES_USER: vms
      POSTGRES_PASSWORD: vms_dev_password
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]
    command: >
      postgres
        -c shared_preload_libraries=pg_stat_statements
        -c log_min_duration_statement=100

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports: ["9000:9000", "9001:9001"]
    volumes: ["miniodata:/data"]

volumes:
  pgdata:
  miniodata:
```

**Testing:**
- `docker compose up` starts all services without errors
- `turbo build` compiles all packages and apps without TypeScript errors
- `turbo lint` passes on all workspaces
- `turbo test` runs and passes (placeholder tests)
- Each app (api, web, portal) starts independently in dev mode

### Task 1.2: Database Schema Foundation & Migrations

**What:** Set up Drizzle ORM with the foundational schema: organisation, user, role, permission tables, reference data (country, currency, compliance_framework), UNSPSC taxonomy with ltree, and audit_log (partitioned by month). Enable Row-Level Security policies for multi-tenancy.

**Design:**

```typescript
// apps/api/src/common/database/schema/organisation.ts
import { pgTable, uuid, varchar, text, jsonb, timestamp, boolean, char } from 'drizzle-orm/pg-core';

export const organisation = pgTable('organisation', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: varchar('name', { length: 255 }).notNull(),
  slug: varchar('slug', { length: 100 }).notNull().unique(),
  countryCode: char('country_code', { length: 2 }).notNull(),
  timezone: varchar('timezone', { length: 50 }).notNull().default('UTC'),
  onboardingConfig: jsonb('onboarding_config').notNull().default({}),
  riskConfig: jsonb('risk_config').notNull().default({}),
  approvalConfig: jsonb('approval_config').notNull().default({}),
  settings: jsonb('settings').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

// apps/api/src/common/database/schema/user.ts
export const user = pgTable('user', {
  id: uuid('id').primaryKey().defaultRandom(),
  organisationId: uuid('organisation_id').notNull().references(() => organisation.id),
  email: varchar('email', { length: 255 }).notNull(),
  fullName: varchar('full_name', { length: 255 }).notNull(),
  passwordHash: varchar('password_hash', { length: 255 }),
  roles: text('roles').array().notNull().default([]),
  permissions: text('permissions').array().notNull().default([]),
  isActive: boolean('is_active').notNull().default(true),
  profile: jsonb('profile').notNull().default({}),
  lastLoginAt: timestamp('last_login_at', { withTimezone: true }),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  uniqueOrgEmail: unique().on(table.organisationId, table.email),
}));

// RLS migration (raw SQL via Drizzle custom migration)
// ALTER TABLE "user" ENABLE ROW LEVEL SECURITY;
// CREATE POLICY user_tenant_isolation ON "user"
//     USING (organisation_id = current_setting('app.current_org_id')::UUID);

// UNSPSC with ltree
// CREATE EXTENSION IF NOT EXISTS ltree;
// CREATE TABLE unspsc_taxonomy (
//     code VARCHAR(8) PRIMARY KEY,
//     title VARCHAR(255) NOT NULL,
//     level SMALLINT NOT NULL,
//     path LTREE NOT NULL,
//     parent_code VARCHAR(8)
// );
// CREATE INDEX idx_unspsc_path ON unspsc_taxonomy USING GIST(path);
```

**Testing:**
- Migration runs successfully against a fresh database
- RLS policies prevent cross-tenant data access (test with two organisations)
- UNSPSC ltree queries work: `SELECT * FROM unspsc_taxonomy WHERE path <@ '43'` returns all IT subcategories
- Audit log partitioning verified: insert into current month partition succeeds, query across partitions returns results
- Rollback migration reverses all changes cleanly

### Task 1.3: Authentication & Authorisation

**What:** Implement local email/password authentication with bcrypt hashing, JWT token issuance (access + refresh tokens), and OAuth 2.0 / OIDC integration via Passport.js for enterprise SSO (Okta, Azure AD, Google Workspace). Implement RBAC guard with permission checking.

**Design:**

```typescript
// apps/api/src/modules/auth/auth.module.ts
@Module({
  imports: [
    PassportModule.register({ defaultStrategy: 'jwt' }),
    JwtModule.registerAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        secret: config.get('JWT_SECRET'),
        signOptions: { expiresIn: '15m' },
      }),
    }),
  ],
  providers: [AuthService, LocalStrategy, JwtStrategy, OidcStrategy],
  controllers: [AuthController],
  exports: [AuthService],
})
export class AuthModule {}

// apps/api/src/common/guards/rbac.guard.ts
@Injectable()
export class RbacGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredPermissions = this.reflector.getAllAndOverride<string[]>(
      'permissions',
      [context.getHandler(), context.getClass()]
    );
    if (!requiredPermissions) return true;

    const { user } = context.switchToHttp().getRequest();
    return requiredPermissions.every(perm => user.permissions.includes(perm));
  }
}

// Usage in controllers:
@Permissions('vendor.create')
@Post()
async createVendor(@Body() dto: CreateVendorDto) { ... }
```

**Testing:**
- Register a new user with email/password; receive JWT access and refresh tokens
- Login with valid credentials returns 200 and tokens; invalid returns 401
- Access protected endpoint with valid JWT succeeds; expired JWT returns 401
- Refresh token exchange returns new access token
- RBAC guard: user with `vendor.create` permission can POST /vendors; user without it gets 403
- OIDC flow: mock Okta provider; complete authorization code flow; user created/linked in database
- Password hashing: bcrypt rounds >= 12; timing-safe comparison

### Task 1.4: Multi-Tenancy Middleware & Audit Logging

**What:** Implement tenant context middleware that sets `app.current_org_id` on every database connection for RLS enforcement. Implement audit logging interceptor that captures all mutations with old/new values.

**Design:**

```typescript
// apps/api/src/common/interceptors/tenant.interceptor.ts
@Injectable()
export class TenantInterceptor implements NestInterceptor {
  constructor(private readonly db: DrizzleService) {}

  async intercept(context: ExecutionContext, next: CallHandler) {
    const request = context.switchToHttp().getRequest();
    const orgId = request.user?.organisationId;
    if (orgId) {
      await this.db.execute(
        sql`SET LOCAL app.current_org_id = ${orgId}`
      );
    }
    return next.handle();
  }
}

// apps/api/src/common/interceptors/audit.interceptor.ts
@Injectable()
export class AuditInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler) {
    const request = context.switchToHttp().getRequest();
    return next.handle().pipe(
      tap((responseData) => {
        if (['POST', 'PUT', 'PATCH', 'DELETE'].includes(request.method)) {
          this.auditService.log({
            organisationId: request.user?.organisationId,
            userId: request.user?.id,
            action: this.mapMethodToAction(request.method),
            entityType: this.extractEntityType(request.path),
            entityId: responseData?.id || request.params?.id,
            oldValues: request.__auditOldValues,  // Set by service layer before mutation
            newValues: responseData,
            ipAddress: request.ip,
            userAgent: request.headers['user-agent'],
          });
        }
      }),
    );
  }
}
```

**Testing:**
- Request with valid JWT sets organisation_id on connection; RLS filters data to that tenant only
- Request without JWT to public endpoints does not set tenant context (no crash)
- Audit log captures CREATE with new_values, UPDATE with old_values + new_values, DELETE with old_values
- Audit log entries have correct ip_address and user_agent
- Audit log partitioned table receives inserts into correct monthly partition
- Cross-tenant query via direct SQL is blocked by RLS (test with second tenant's data)

### Task 1.5: API Scaffolding & OpenAPI Generation

**What:** Configure NestJS Swagger module to auto-generate an OpenAPI 3.1 specification. Set up global validation pipes (Zod), exception filters, and response transformation. Create health check endpoint.

**Design:**

```typescript
// apps/api/src/main.ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Global prefix
  app.setGlobalPrefix('api/v1');

  // Validation
  app.useGlobalPipes(new ZodValidationPipe());

  // OpenAPI 3.1
  const config = new DocumentBuilder()
    .setTitle('Vendor Management System API')
    .setVersion('1.0.0')
    .addBearerAuth()
    .addOAuth2()
    .build();
  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api/docs', app, document);

  // CORS for web and portal apps
  app.enableCors({
    origin: [config.get('WEB_URL'), config.get('PORTAL_URL')],
    credentials: true,
  });

  await app.listen(3000);
}
```

**Testing:**
- GET /api/docs returns Swagger UI with all registered endpoints
- GET /api/docs-json returns valid OpenAPI 3.1 JSON
- GET /api/v1/health returns `{ "status": "ok", "database": "connected", "redis": "connected" }`
- Invalid request body returns 400 with Zod error details in a consistent error format
- Unhandled exception returns 500 with correlation ID, not stack trace (production mode)

### Task 1.6: Frontend Scaffolding (Web & Portal)

**What:** Initialise Next.js 15 apps for buyer (web) and supplier (portal). Set up shadcn/ui, Tailwind CSS, TanStack Query provider, authentication context, and layout shell with sidebar navigation.

**Design:**

```typescript
// apps/web/src/app/layout.tsx
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <QueryProvider>
          <AuthProvider>
            <div className="flex h-screen">
              <Sidebar navigation={buyerNavigation} />
              <main className="flex-1 overflow-auto">{children}</main>
            </div>
          </AuthProvider>
        </QueryProvider>
      </body>
    </html>
  );
}

// apps/web/src/lib/api-client.ts
export const apiClient = {
  async get<T>(path: string): Promise<T> {
    const res = await fetch(`${API_URL}${path}`, {
      headers: { Authorization: `Bearer ${getAccessToken()}` },
    });
    if (!res.ok) throw new ApiError(res);
    return res.json();
  },
  // post, put, patch, delete...
};
```

**Testing:**
- `npm run dev` starts both web and portal apps without errors
- Login page renders and authenticates against the API
- Authenticated users see the dashboard layout with sidebar navigation
- Unauthenticated users are redirected to login
- shadcn/ui components render correctly (button, input, dialog, table)
- Mobile responsive layout: sidebar collapses on small screens

### Task 1.7: CI/CD Pipeline

**What:** GitHub Actions workflow for PR checks (lint, type-check, test, build) and release workflow for Docker image publishing.

**Design:**

```yaml
# .github/workflows/ci.yml
name: CI
on: [pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env: { POSTGRES_DB: vms_test, POSTGRES_USER: vms, POSTGRES_PASSWORD: test }
        ports: ["5432:5432"]
      redis:
        image: redis:7-alpine
        ports: ["6379:6379"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npm ci
      - run: npx turbo lint
      - run: npx turbo build
      - run: npx turbo test
```

**Testing:**
- PR with lint error fails CI with clear error message
- PR with TypeScript error fails CI
- PR with failing test fails CI
- Clean PR passes all checks and shows green status

---

## Phase 2 -- Vendor Master & Onboarding Portal

**Duration:** 5-6 weeks
**Goal:** Complete vendor lifecycle from creation through onboarding to approval, with self-service supplier portal.
**Prerequisites:** Phase 1

### Task 2.1: Vendor CRUD API

**What:** REST API for vendor creation, listing (with filtering, sorting, pagination), detail retrieval, update, and status transitions (draft -> pending_approval -> approved -> suspended -> inactive -> offboarded). All endpoints enforce RBAC and tenant isolation.

**Design:**

```typescript
// apps/api/src/modules/vendor/vendor.controller.ts
@Controller('vendors')
@UseGuards(JwtAuthGuard, RbacGuard)
export class VendorController {
  @Get()
  @Permissions('vendor.read')
  async list(@Query() query: ListVendorsQueryDto) {
    // Supports: ?status=approved&risk_tier=high&search=acme&sort=legal_name&page=1&limit=25
    return this.vendorService.list(query);
  }

  @Post()
  @Permissions('vendor.create')
  async create(@Body() dto: CreateVendorDto, @CurrentUser() user: AuthUser) {
    return this.vendorService.create(dto, user);
  }

  @Patch(':id/status')
  @Permissions('vendor.approve')
  async updateStatus(@Param('id') id: string, @Body() dto: UpdateVendorStatusDto) {
    // Validates status transition: draft->pending_approval->approved etc.
    return this.vendorService.updateStatus(id, dto);
  }
}

// packages/shared/src/schemas/vendor.ts
export const createVendorSchema = z.object({
  legalName: z.string().min(1).max(500),
  tradeName: z.string().max(500).optional(),
  taxId: z.string().max(100).optional(),
  taxIdType: z.enum(['EIN', 'VAT', 'ABN', 'GST']).optional(),
  vendorCategory: z.string().max(50).optional(),
  paymentTerms: z.enum(['NET15', 'NET30', 'NET45', 'NET60', 'NET90']).optional(),
  currencyCode: z.string().length(3).optional(),
  contacts: z.array(vendorContactSchema).optional(),
  addresses: z.array(vendorAddressSchema).optional(),
});
```

**Testing:**
- POST /vendors creates a vendor in `draft` status; returns 201 with vendor object
- GET /vendors returns paginated list filtered by organisation; default page size 25
- GET /vendors?status=approved&search=acme filters correctly; search matches legal_name and trade_name
- GET /vendors/:id returns full vendor detail including JSONB fields (contacts, addresses, compliance_data)
- PATCH /vendors/:id/status with valid transition (draft -> pending_approval) succeeds
- PATCH /vendors/:id/status with invalid transition (draft -> approved) returns 422
- User without `vendor.create` permission gets 403 on POST
- Vendor from org A is not visible to user from org B (RLS enforcement)
- Audit log entry created for every vendor mutation

### Task 2.2: Vendor Contacts & Addresses Management

**What:** API endpoints for managing vendor contacts and addresses stored as JSONB arrays on the vendor record. Validate uniqueness of primary contact and primary address.

**Design:**

```typescript
// Contacts stored as JSONB array on vendor.contacts
// PATCH /vendors/:id with partial update to contacts array

// packages/shared/src/schemas/vendor-contact.ts
export const vendorContactSchema = z.object({
  firstName: z.string().min(1).max(100),
  lastName: z.string().min(1).max(100),
  email: z.string().email().max(255),
  phone: z.string().max(50).optional(),
  title: z.string().max(100).optional(),
  department: z.string().max(100).optional(),
  isPrimary: z.boolean().default(false),
  isPortalUser: z.boolean().default(false),
});

// Business rule: exactly one contact must be isPrimary=true when vendor has contacts
```

**Testing:**
- Add a contact to a vendor; JSONB array updated correctly
- Remove a contact; array element removed
- Set a contact as primary; previous primary contact unflagged
- Attempt to add contact with invalid email returns 422
- Vendor with zero contacts allowed (draft status)
- Vendor in pending_approval status requires at least one primary contact (validation)

### Task 2.3: Configurable Onboarding Form Templates

**What:** Admin interface for creating onboarding form templates per vendor category. Templates define required fields, document types, and approval steps using JSONB form definitions (as specified in Data Model Suggestion 3).

**Design:**

```typescript
// apps/api/src/modules/vendor/onboarding-template.controller.ts
@Controller('onboarding-templates')
@Permissions('admin.onboarding')
export class OnboardingTemplateController {
  @Post()
  async create(@Body() dto: CreateOnboardingTemplateDto) {
    // Validates form_definition JSON Schema structure
    return this.service.create(dto);
  }
}

// Form definition schema validation
export const formFieldSchema = z.object({
  key: z.string(),
  label: z.string(),
  type: z.enum(['text', 'number', 'email', 'url', 'select', 'multi_select',
                'yes_no', 'date', 'file_upload', 'textarea']),
  required: z.boolean().default(false),
  mapsTo: z.string().optional(),  // e.g., 'vendor.tax_id', 'vendor.custom_fields.osha_emr'
  options: z.array(z.string()).optional(),
  optionsSource: z.enum(['countries', 'currencies', 'unspsc']).optional(),
  acceptedFileTypes: z.array(z.string()).optional(),
  validationRules: z.record(z.any()).optional(),
});
```

**Testing:**
- Admin creates a "SaaS Vendor" onboarding template with security fields
- Admin creates a "Construction Contractor" template with safety fields
- Template versioning: editing a template creates version 2; version 1 remains for in-progress submissions
- Invalid form definition (missing required key field) returns 422
- Template list endpoint returns all active templates for the organisation
- Deleting a template with active submissions returns 409 Conflict

### Task 2.4: Supplier Self-Service Portal -- Onboarding Flow

**What:** Supplier-facing portal (apps/portal) where invited vendors complete onboarding. Renders dynamic forms from JSONB templates. Supports save-and-resume, file uploads, and final submission for buyer review.

**Design:**

```typescript
// apps/portal/src/app/onboarding/[token]/page.tsx
export default async function OnboardingPage({ params }: { params: { token: string } }) {
  const submission = await getOnboardingSubmission(params.token);
  const template = await getOnboardingTemplate(submission.templateId);

  return (
    <OnboardingWizard
      template={template.formDefinition}
      savedData={submission.submittedData}
      onSave={(data) => saveProgress(submission.id, data)}
      onSubmit={(data) => submitOnboarding(submission.id, data)}
    />
  );
}

// apps/portal/src/components/onboarding-wizard.tsx
// Dynamic form renderer that interprets JSONB form definition
// Each field type maps to a shadcn/ui component
// File upload fields use presigned S3 URLs
```

**Testing:**
- Vendor receives invitation email with unique onboarding link
- Portal renders correct form fields based on vendor category template
- Vendor fills out partial form; clicks "Save"; returns later and data is preserved
- File upload (PDF, JPG) stores file in S3/MinIO; document record created
- Vendor submits completed form; status changes to `submitted`; buyer notified
- Incomplete required fields prevent submission (client + server validation)
- Expired invitation token returns 410 Gone
- Form renders correctly on mobile (responsive layout)

### Task 2.5: Vendor Approval Workflow

**What:** Configurable multi-level approval workflow for vendor onboarding. Supports approval by role (e.g., "procurement manager") or by specific user. Supports threshold-based routing (vendors above $100K annual spend require director approval).

**Design:**

```typescript
// Approval workflow tables (relational, from Model 1 adaptation)
// approval_workflow -> approval_step -> approval_request -> approval_decision

// apps/api/src/modules/vendor/approval.service.ts
@Injectable()
export class ApprovalService {
  async initiateApproval(vendorId: string, userId: string): Promise<ApprovalRequest> {
    const vendor = await this.vendorService.findById(vendorId);
    const workflow = await this.findApplicableWorkflow('vendor', vendor);
    const request = await this.createApprovalRequest(workflow, 'vendor', vendorId, userId);
    await this.notifyNextApprover(request);
    return request;
  }

  async decide(requestId: string, decision: 'approved' | 'rejected', userId: string, comments?: string) {
    // Record decision, advance to next step or complete
    // If all steps approved: update vendor status to 'approved', set onboarded_at
    // If rejected: update vendor status to 'draft', notify requester
  }
}
```

**Testing:**
- Single-step workflow: submit vendor for approval; approver approves; vendor status becomes `approved`
- Multi-step workflow: step 1 approver approves; notification sent to step 2 approver; step 2 approves; vendor approved
- Rejection at any step: vendor returns to `draft`; requester notified with rejection comments
- Threshold routing: vendor with estimated spend > $100K triggers additional director approval step
- Email notification sent to approver on each step
- Approver without the required role cannot approve (403)
- Audit log captures each approval decision with comments

### Task 2.6: Vendor Banking Details (Encrypted)

**What:** Encrypted storage and management of vendor banking details. Account numbers encrypted at the application layer before database storage. Banking details viewable only by users with `vendor.banking.read` permission.

**Design:**

```typescript
// apps/api/src/modules/vendor/banking.service.ts
@Injectable()
export class BankingService {
  constructor(
    private readonly encryption: EncryptionService,  // AES-256-GCM
  ) {}

  async addBankAccount(vendorId: string, dto: AddBankAccountDto) {
    const encrypted = this.encryption.encrypt(dto.accountNumber);
    // Store encrypted value in vendor.banking JSONB
    // { accounts: [{ bank_name, account_name, account_encrypted: "base64...",
    //   routing, swift_bic, iban, currency, is_primary, verified_at }] }
  }

  async getBankAccounts(vendorId: string) {
    // Returns bank accounts with account_number masked (last 4 digits only)
    // Full decryption only via separate endpoint with additional auth
  }
}
```

**Testing:**
- Add bank account; stored value is encrypted (not readable in raw database query)
- Retrieve bank accounts; account numbers masked as `****1234`
- User with `vendor.banking.read` can view masked accounts; user without permission gets 403
- Separate "reveal account number" endpoint requires re-authentication and logs access
- Primary bank account designation; only one primary at a time
- SWIFT/BIC validation (8 or 11 characters); IBAN validation (mod-97 check)

---

## Phase 3 -- Document Management & Compliance Tracking

**Duration:** 4-5 weeks
**Goal:** Upload, store, verify, and track expiry of vendor compliance documents. Track certifications against compliance frameworks.
**Prerequisites:** Phase 2

### Task 3.1: Document Upload & Storage

**What:** Document upload API with presigned S3 URLs for direct upload, SHA-256 checksum verification, virus scanning (ClamAV), and metadata extraction. Support for PDF, DOCX, JPG, PNG up to 25MB.

**Design:**

```typescript
// Upload flow:
// 1. Client requests presigned URL: POST /documents/presign
// 2. Client uploads directly to S3/MinIO using presigned URL
// 3. Client confirms upload: POST /documents/confirm
// 4. Server verifies checksum, scans for viruses, creates document record

// apps/api/src/modules/document/document.service.ts
async confirmUpload(dto: ConfirmUploadDto): Promise<Document> {
  const metadata = await this.s3.headObject(dto.storagePath);
  if (metadata.ContentLength > MAX_FILE_SIZE) throw new PayloadTooLargeException();

  const checksum = await this.calculateSha256(dto.storagePath);
  if (checksum !== dto.checksum) throw new BadRequestException('Checksum mismatch');

  // Queue virus scan
  await this.scanQueue.add('virus-scan', { storagePath: dto.storagePath, documentId });

  return this.documentRepository.create({ ...dto, checksum, status: 'uploaded' });
}
```

**Testing:**
- Request presigned URL; upload file directly to MinIO; confirm upload creates document record
- SHA-256 checksum mismatch between declared and actual: returns 400
- File exceeding 25MB rejected at presign stage
- Unsupported file type (e.g., .exe) rejected
- Document metadata (file_name, file_size, mime_type, storage_path, checksum) stored correctly
- Duplicate file detection via checksum (warn but allow)
- Documents are associated with correct vendor and organisation

### Task 3.2: Document Verification Workflow

**What:** Manual verification workflow where compliance/legal team members review uploaded documents, mark them as verified or rejected with notes, and track document expiry dates.

**Design:**

```typescript
// PATCH /documents/:id/verify
// Body: { status: 'verified' | 'rejected', notes?: string }

// Automated expiry tracking via BullMQ cron job
// Runs daily: find all verified documents expiring within 30 days
// Send notification to vendor (via portal) and buyer (via email/in-app)
// On expiry date: update status to 'expired'; trigger re-request workflow
```

**Testing:**
- Verifier marks document as verified; status updated; verified_at and verified_by set
- Verifier rejects document with reason; vendor notified via portal and email
- Document with expiry_date in 30 days triggers "expiring soon" notification
- Document past expiry_date auto-transitions to `expired` status via cron job
- Re-request workflow: expired document triggers automated email to vendor requesting updated document
- Only users with `document.verify` permission can verify (403 for others)

### Task 3.3: Compliance Framework & Certification Tracking

**What:** Manage compliance frameworks (ISO 27001, SOC 2, GDPR, NIST CSF) as reference data. Track vendor certifications against frameworks with certificate numbers, expiry dates, issuing bodies, and linked documents.

**Design:**

```typescript
// Certifications stored in vendor.risk_details.certifications JSONB array
// Each certification links to a document via document_id

// Certification schema
export const certificationSchema = z.object({
  framework: z.string(),  // References compliance_framework.code
  certNumber: z.string().optional(),
  issuedDate: z.string().date().optional(),
  expiryDate: z.string().date().optional(),
  issuingBody: z.string().optional(),
  scope: z.string().optional(),
  status: z.enum(['pending', 'valid', 'expired', 'revoked']),
  documentId: z.string().uuid().optional(),
});

// Dashboard widget: certifications expiring within 30/60/90 days
// GET /compliance/expiring?days=30
```

**Testing:**
- Add ISO 27001 certification to a vendor with certificate number, expiry date, and linked document
- Query vendors with expiring certifications within 30 days returns correct results
- Certification status auto-updates to `expired` when expiry_date passes
- Dashboard widget shows count of valid/expiring/expired certifications per vendor
- Compliance framework list endpoint returns all configured frameworks
- Vendor detail page shows certification status matrix (framework vs. status)

### Task 3.4: GDPR Data Processing Agreement Tracking

**What:** Track which vendors process personal data, DPA execution status, data categories, processing purposes, and data residency countries. Implements GDPR Article 28 requirements documented in standards.md.

**Design:**

```typescript
// Stored in vendor.compliance_data.gdpr JSONB
// {
//   processes_personal_data: boolean,
//   dpa_status: 'not_required' | 'pending' | 'sent' | 'executed' | 'expired',
//   dpa_date: string (ISO date),
//   data_categories: string[],
//   processing_purposes: string[],
//   data_residency_countries: string[],  // ISO 3166-1 alpha-2 codes
//   document_id: string (UUID of DPA document)
// }

// Alert when DPA approaches renewal
// Report: all vendors processing personal data without an executed DPA
```

**Testing:**
- Mark a vendor as processing personal data; set DPA status to `executed` with date and document link
- Report of vendors processing personal data without executed DPA returns correct results
- DPA expiry alerting triggers notification 30 days before expiry
- Data residency countries validated against ISO 3166-1 reference table
- GDPR compliance dashboard shows: total vendors with personal data, DPA coverage percentage

---

## Phase 4 -- Procurement Workflow & Three-Way Matching

**Duration:** 5-6 weeks
**Goal:** End-to-end purchase order lifecycle from creation through receipt and invoice matching.
**Prerequisites:** Phase 2

### Task 4.1: Purchase Order CRUD & Approval

**What:** Purchase order creation with line items (embedded JSONB), multi-level approval workflow (reusing the approval engine from Phase 2), and vendor notification on approval.

**Design:**

```typescript
// POST /purchase-orders
// Body includes line_items as array
export const createPurchaseOrderSchema = z.object({
  vendorId: z.string().uuid(),
  deliveryDate: z.string().date().optional(),
  currencyCode: z.string().length(3),
  paymentTerms: z.string().optional(),
  contractId: z.string().uuid().optional(),
  notes: z.string().optional(),
  lineItems: z.array(z.object({
    description: z.string().min(1).max(500),
    commodityCode: z.string().length(8).optional(),
    quantity: z.number().positive(),
    unitOfMeasure: z.string().default('EA'),
    unitPrice: z.number().nonnegative(),
  })).min(1),
});

// Total calculated server-side from line items
// PO number auto-generated: ORG-PREFIX-YYYY-NNNNN
// Approval triggered on status change to 'pending_approval'
// On final approval: status -> 'approved'; email sent to vendor
```

**Testing:**
- Create PO with 3 line items; total calculated correctly (sum of qty * unit_price per line)
- PO number auto-generated in sequence (PO-2026-00001, PO-2026-00002, ...)
- Submit PO for approval; approval workflow triggered; approved PO transitions to `approved` status
- Vendor receives email notification with PO details (PDF attachment)
- Edit PO in `draft` status succeeds; edit PO in `approved` status returns 422
- Cancel PO in `approved` status; status transitions to `cancelled`
- PO list with filters: status, vendor, date range, amount range
- UNSPSC commodity codes on line items validated against unspsc_taxonomy reference

### Task 4.2: Supplier PO Acknowledgement (Portal)

**What:** Vendor portal displays approved POs. Vendors can acknowledge receipt, confirm delivery dates, or flag issues. Acknowledgement status visible to buyers.

**Design:**

```typescript
// apps/portal/src/app/purchase-orders/page.tsx
// List of POs sent to this vendor (status: 'sent')
// Vendor can: Acknowledge, Request Change, Reject

// PATCH /portal/purchase-orders/:id/acknowledge
// Body: { action: 'acknowledge' | 'request_change' | 'reject', notes?: string,
//         confirmedDeliveryDate?: string }
```

**Testing:**
- Vendor logs into portal; sees list of POs awaiting acknowledgement
- Vendor acknowledges PO; status changes to `acknowledged`; buyer notified
- Vendor requests change with notes; buyer notified; PO status unchanged (manual resolution)
- Vendor rejects PO with reason; buyer notified
- PO not acknowledged within 5 days triggers reminder notification to vendor

### Task 4.3: Goods Receipt

**What:** Record goods/services received against PO line items. Partial receipts supported. Receipt triggers three-way matching process.

**Design:**

```typescript
// POST /goods-receipts
export const createGoodsReceiptSchema = z.object({
  poId: z.string().uuid(),
  receiptDate: z.string().date().optional(),
  lines: z.array(z.object({
    poLineNumber: z.number().int().positive(),
    quantityReceived: z.number().nonnegative(),
    quantityRejected: z.number().nonnegative().default(0),
    rejectionReason: z.string().optional(),
  })).min(1),
  notes: z.string().optional(),
});

// GRN number auto-generated: GRN-2026-NNNNN
// Updates po_line_item received_qty in PO JSONB
// PO status transitions: approved -> partially_received -> received
```

**Testing:**
- Create goods receipt for 50 of 100 units on PO line 1; PO status -> `partially_received`
- Create second receipt for remaining 50 units; PO status -> `received`
- Reject 10 units with reason; rejected quantity tracked; NCR auto-created for major rejections
- Receipt quantity exceeding PO quantity returns 422
- GRN linked to PO; viewable from PO detail page
- Audit trail of all receipts visible on PO detail

### Task 4.4: Invoice Processing & Three-Way Matching

**What:** Invoice creation (manual entry or supplier portal submission), automatic three-way matching against PO and goods receipt, configurable tolerance rules, and exception handling queue.

**Design:**

```typescript
// Three-way matching logic
// For each invoice line:
// 1. Find matching PO line (by po_line reference)
// 2. Find matching GR line (by po_line_id)
// 3. Compare: invoice_qty vs received_qty, invoice_price vs po_price
// 4. Apply tolerance rules: if variance < tolerance -> matched, else -> exception

// match_tolerance_rule table (relational)
// Default: 5% price tolerance, 5% quantity tolerance
// Can be configured per UNSPSC category or per vendor

// Invoice status flow: received -> matching -> matched | exception -> approved -> paid

// Exception queue: GET /invoices?status=exception
// Each exception shows: which lines failed, variance percentages, tolerance applied
// AP user can: override and approve, reject, or hold for investigation
```

**Testing:**
- Invoice with matching PO and GR; all quantities and prices match within tolerance -> status: `matched`
- Invoice with 3% price variance on $1000 line item (within 5% default tolerance) -> `matched`
- Invoice with 8% price variance (exceeds 5% tolerance) -> `exception`; appears in exception queue
- Invoice with quantity variance (invoiced 100, received 90) -> `exception`
- AP user overrides exception with justification; invoice -> `approved`; override logged in audit
- Invoice without PO reference -> non-PO invoice path (direct approval required)
- Custom tolerance rule per UNSPSC category: services (no qty matching, 10% price tolerance)
- Three-way match results stored in invoice.match_results JSONB with full detail
- Dashboard widget: invoices by status (matched, exception, pending, approved, paid)

### Task 4.5: Invoice Submission via Supplier Portal

**What:** Vendors submit invoices through the portal with line-item detail, PO references, and supporting documents. Submitted invoices enter the matching queue.

**Design:**

```typescript
// apps/portal/src/app/invoices/new/page.tsx
// Vendor selects PO to invoice against; line items pre-populated from PO
// Vendor adjusts quantities and enters invoice number and dates
// Vendor attaches invoice PDF

// POST /portal/invoices
// Validates: invoice number unique per vendor, PO belongs to this vendor,
// quantities don't exceed PO quantities minus already-invoiced quantities
```

**Testing:**
- Vendor creates invoice referencing PO; line items pre-populated correctly
- Vendor submits invoice; enters three-way matching queue automatically
- Duplicate invoice number for same vendor returns 422
- Invoicing more than PO quantity minus already-invoiced quantity returns 422
- Invoice PDF attached as document linked to invoice record
- Buyer sees submitted invoice in their invoice list immediately

---

## Phase 5 -- Contract Lifecycle Management

**Duration:** 4-5 weeks
**Goal:** Contract repository with metadata, obligation tracking, version management, renewal alerting, and eSignature integration.
**Prerequisites:** Phase 3

### Task 5.1: Contract Repository & CRUD

**What:** Contract creation, upload, metadata tagging, full-text search, and status management. Contracts linked to vendors with parent-child relationships (master agreement -> SOW -> amendment).

**Design:**

```typescript
// POST /contracts
export const createContractSchema = z.object({
  vendorId: z.string().uuid(),
  title: z.string().min(1).max(500),
  contractType: z.enum(['master_agreement', 'sow', 'nda', 'sla', 'amendment', 'dpa']),
  parentContractId: z.string().uuid().optional(),
  effectiveDate: z.string().date().optional(),
  expiryDate: z.string().date().optional(),
  autoRenew: z.boolean().default(false),
  renewalNoticeDays: z.number().int().positive().optional(),
  totalValue: z.number().nonnegative().optional(),
  currencyCode: z.string().length(3).optional(),
});

// Full-text search on contract title, content (extracted from uploaded PDF)
// PostgreSQL tsvector index on contract title + extracted text
```

**Testing:**
- Create master agreement; create SOW under it (parentContractId set); hierarchy correct
- Upload contract document (PDF); linked to contract record
- Search contracts by title keyword; returns matching results ranked by relevance
- Contract status transitions enforced: draft -> in_review -> negotiation -> pending_signature -> executed -> active
- Contract list filtered by: vendor, type, status, expiry date range
- Contract detail shows linked POs, obligations, and version history

### Task 5.2: Contract Obligation Tracking

**What:** Manual entry and tracking of contract obligations (SLAs, renewal dates, price escalation clauses, liability caps, termination provisions). Obligations stored in relational table with due dates, recurrence, status, and responsible party.

**Design:**

```typescript
// contract_obligation table (relational, per data model decision)
// POST /contracts/:id/obligations
export const createObligationSchema = z.object({
  obligationType: z.enum(['sla', 'renewal_date', 'price_escalation', 'liability_cap',
                          'termination_clause', 'payment_terms', 'insurance_requirement', 'other']),
  description: z.string().min(1),
  dueDate: z.string().date().optional(),
  recurrence: z.enum(['one_time', 'monthly', 'quarterly', 'annually']).optional(),
  responsibleParty: z.enum(['buyer', 'vendor', 'mutual']),
  extractedBy: z.enum(['manual', 'ai']).default('manual'),
});

// BullMQ cron: check for obligations due within 30/14/7/1 days
// Notify contract owner and responsible party
```

**Testing:**
- Add SLA obligation with monthly recurrence; appears in obligation list
- Add renewal date obligation for 2027-01-01; reminder sent 90 days before (per renewalNoticeDays)
- Obligation status: active -> fulfilled | breached | waived
- Dashboard widget: "Obligations due in 30 days" with count and details
- Overdue obligations highlighted; notification escalation to contract owner's manager
- Filter obligations by: contract, vendor, type, due date range, status

### Task 5.3: Contract Version Management

**What:** Track multiple versions of a contract document (initial draft, vendor redlines, final executed version). Version comparison metadata (change summary, uploaded by, date).

**Design:**

```typescript
// Contract versions stored in contract.versions JSONB array
// Each version links to a document record
// POST /contracts/:id/versions
// Body: { documentId: string, changeSummary: string }

// Version number auto-incremented
// Latest version displayed by default on contract detail page
```

**Testing:**
- Upload version 1 (initial draft); version 2 (vendor redlines); version 3 (executed)
- Contract detail shows version history with change summaries and dates
- Download any historical version by version number
- Latest version prominently displayed; older versions accessible via history tab
- Version number auto-incremented correctly (no gaps, no duplicates)

### Task 5.4: Renewal Alerting Engine

**What:** Automated alerting for contracts approaching renewal dates. Configurable notification schedule (90, 60, 30, 14, 7 days before expiry). Auto-renewal flagging.

**Design:**

```typescript
// BullMQ repeatable job: runs daily at 06:00 UTC
// Queries: SELECT * FROM contract
//   WHERE expiry_date BETWEEN now() AND now() + INTERVAL '90 days'
//   AND status = 'active'

// For each matching contract, check if notification already sent for this threshold
// Send email to contract owner; in-app notification; dashboard alert
// Auto-renewing contracts: separate notification ("This contract will auto-renew on X unless notice given by Y")
```

**Testing:**
- Contract expiring in 89 days: 90-day notification sent to contract owner
- Same contract at 60 days: 60-day notification sent (not duplicate 90-day)
- Auto-renewing contract: notification includes "will auto-renew" warning with notice deadline
- Contract already renewed/terminated: no notification sent
- Notification log prevents duplicate sends on re-run
- Dashboard shows "Contracts expiring this month" widget with action links

---

## Phase 6 -- Risk Scoring & Sanctions Screening

**Duration:** 4-5 weeks
**Goal:** Vendor risk assessment with configurable scoring, sanctions screening against OFAC/EU/UN watchlists, and risk dashboard.
**Prerequisites:** Phase 2, Phase 3

### Task 6.1: Risk Assessment Framework

**What:** Configurable risk scoring model based on ISO 31000 lifecycle (identify, analyse, evaluate, treat, monitor). Organisation-configurable risk factors with weights. Risk tier assignment (Critical, High, Medium, Low) with configurable thresholds and review frequencies.

**Design:**

```typescript
// Risk configuration stored in organisation.risk_config JSONB
// {
//   risk_tiers: [
//     { name: 'critical', threshold: 75, review_frequency_days: 90 },
//     { name: 'high', threshold: 50, review_frequency_days: 180 },
//     { name: 'medium', threshold: 25, review_frequency_days: 365 },
//     { name: 'low', threshold: 0, review_frequency_days: 730 }
//   ],
//   scoring_weights: {
//     financial_health: 0.25,
//     cyber_security: 0.30,
//     operational: 0.20,
//     geopolitical: 0.15,
//     compliance: 0.10
//   }
// }

// POST /risk-assessments
// Body: { vendorId, assessmentType: 'onboarding' | 'periodic' | 'triggered',
//         factors: [{ name, rawScore, dataSource, evidenceNotes }] }
// Server calculates weighted scores and assigns risk tier
```

**Testing:**
- Create risk assessment with 5 factors; weighted score calculated correctly
- Risk tier assigned based on residual_risk_score and organisation threshold configuration
- Vendor's risk_tier and risk_score updated on vendor record after assessment completion
- Assessment history: GET /vendors/:id/risk-assessments returns all assessments ordered by date
- Risk dashboard: vendor count per tier, average score, trend arrows (comparing to previous assessment)
- Next review date calculated from risk tier review_frequency_days
- Assessment workflow: draft -> in_progress -> completed -> approved

### Task 6.2: Sanctions Screening

**What:** Screen vendor legal names, trade names, and beneficial owners against OFAC SDN, EU Consolidated Sanctions, and UN Sanctions lists. Screening at onboarding and on configurable refresh schedule.

**Design:**

```typescript
// Sanctions list data: downloaded and cached locally (refreshed daily via BullMQ cron)
// OFAC SDN: https://sanctionslist.ofac.treas.gov/api/
// EU Consolidated: https://webgate.ec.europa.eu/fsd/fsf/public/files/xmlFullSanctionsList/content
// UN: https://scsanctions.un.org/resources/xml/en/consolidated.xml

// Fuzzy matching: Levenshtein distance + phonetic matching (Soundex/Metaphone)
// Match confidence score: 0-100

// POST /sanctions-screenings
// Body: { vendorId, screeningType: 'onboarding' | 'periodic' | 'triggered' }
// Returns: { matchFound: boolean, matches: [{ listName, matchedName, confidence, details }] }

// Match resolution workflow:
// If match found: vendor status -> 'suspended'; manual review required
// Reviewer marks: 'false_positive' (with justification) or 'confirmed_match'
// Confirmed match: vendor permanently blocked; audit trail preserved
```

**Testing:**
- Screen a clean vendor name; no match; result stored with lists_checked and screened_at
- Screen a name matching OFAC SDN entry; match returned with confidence score
- Fuzzy matching: "ACME Corp" matches "Acme Corporation" with high confidence
- False positive resolution: reviewer marks false positive; vendor un-suspended; audit logged
- Confirmed match: vendor blocked; cannot be approved; cannot create POs against this vendor
- Scheduled re-screening: BullMQ cron screens all approved vendors monthly; new matches flagged
- Sanctions list refresh: daily job downloads latest lists; stale lists trigger alert to admin

### Task 6.3: Risk Dashboard

**What:** Visual dashboard showing risk portfolio overview: vendors by risk tier (donut chart), risk score distribution (histogram), recently changed risk tiers, upcoming reviews, and expiring certifications.

**Design:**

```typescript
// apps/web/src/app/risk/page.tsx
// Dashboard components:
// 1. Risk tier donut chart (Critical: 5, High: 12, Medium: 35, Low: 48)
// 2. Risk score trend chart (average score over last 12 months)
// 3. Table: vendors with risk tier changes in last 30 days
// 4. Table: vendors with upcoming risk reviews (next 30 days)
// 5. Table: vendors with expiring certifications (next 90 days)
// 6. Sanctions screening summary: last screened date, pending reviews

// API: GET /risk/dashboard
// Returns aggregated data in a single response for the dashboard
```

**Testing:**
- Dashboard loads with correct vendor counts per risk tier
- Donut chart renders with correct proportions
- "Risk tier changes" table shows vendors that moved tiers in the last 30 days with direction arrows
- "Upcoming reviews" table shows vendors due for re-assessment
- "Expiring certifications" links to vendor detail with certification tab open
- Dashboard respects organisation filter (multi-tenancy)
- Dashboard loads in under 2 seconds (performance target)

---

## Phase 7 -- Vendor Performance Scorecards

**Duration:** 3-4 weeks
**Goal:** Automated and manual vendor performance scoring based on delivery, invoicing, quality, and responsiveness metrics.
**Prerequisites:** Phase 4

### Task 7.1: Automated Performance Metrics Collection

**What:** Background job that automatically calculates vendor performance metrics from operational data: on-time delivery percentage (from PO delivery date vs. GR receipt date), invoice accuracy percentage (from three-way match results), and NCR count.

**Design:**

```typescript
// BullMQ repeatable job: runs weekly (configurable)
// For each vendor with activity in the period:

// on_time_delivery_pct:
//   COUNT(GRs where receipt_date <= PO delivery_date) / COUNT(all GRs) * 100

// invoice_accuracy_pct:
//   COUNT(invoices with match_status = 'matched') / COUNT(all invoices) * 100

// quality_ncr_count:
//   COUNT(NCRs created in period)

// responsiveness_score:
//   AVG days between PO sent and PO acknowledged (lower is better, normalised to 0-100)

// overall_score: weighted average of all factors (configurable weights)

// Results stored in vendor.performance JSONB with history
```

**Testing:**
- Vendor with 10 deliveries, 9 on-time: on_time_delivery_pct = 90.0
- Vendor with 5 invoices, 4 matched: invoice_accuracy_pct = 80.0
- Vendor with 2 NCRs in period: quality_ncr_count = 2
- Overall score calculated with default weights; matches manual calculation
- Score trend: current period vs. previous periods stored in history array
- Vendor with no activity in period: no scorecard generated (skip, don't create zero scores)

### Task 7.2: Manual Scorecard Adjustments

**What:** Allow procurement users to manually adjust scores, add qualitative notes, and override automated metrics when the data doesn't tell the full story.

**Design:**

```typescript
// PATCH /vendors/:id/scorecard
// Body: { period: '2026-Q2', adjustments: { responsiveness_score: 95 },
//         notes: 'Vendor was exceptionally responsive during outage' }

// Manual adjustments flagged in scorecard (is_auto_generated: false)
// Original automated values preserved alongside manual overrides
```

**Testing:**
- Manual score override recorded; both automated and manual values visible
- Review by manager required for manual overrides exceeding 20 points from automated score
- Scorecard history shows both automated and manually adjusted entries
- Audit log captures who made the adjustment and when

### Task 7.3: Non-Conformance Reports (NCRs)

**What:** Create, track, and resolve non-conformance reports for quality, delivery, documentation, or compliance issues. NCRs linked to vendors and optionally to specific POs. NCR count feeds into performance scoring.

**Design:**

```typescript
// POST /ncrs
export const createNcrSchema = z.object({
  vendorId: z.string().uuid(),
  poId: z.string().uuid().optional(),
  severity: z.enum(['minor', 'major', 'critical']),
  category: z.enum(['quality', 'delivery', 'documentation', 'compliance']),
  description: z.string().min(10),
});

// NCR lifecycle: open -> investigating -> corrective_action -> closed
// Vendor notified of NCR; can respond via portal with corrective action plan
// Critical NCRs trigger risk assessment re-evaluation
```

**Testing:**
- Create NCR with severity `critical`; vendor notified; risk assessment triggered
- NCR status transitions enforced (open -> investigating, not open -> closed)
- Corrective action recorded; vendor submits response via portal
- NCR closed; close date recorded; feeds into performance scorecard
- NCR list filtered by vendor, severity, category, status
- Dashboard widget: open NCRs by severity

### Task 7.4: Performance Scorecard UI

**What:** Vendor performance scorecard page showing current scores, historical trends (line chart), comparison to category average, and NCR summary.

**Design:**

```typescript
// apps/web/src/app/vendors/[id]/performance/page.tsx
// Components:
// 1. Score cards: OTD, Invoice Accuracy, Quality, Responsiveness, Overall (gauge charts)
// 2. Trend chart: overall score over last 8 quarters (line chart)
// 3. Comparison: vendor score vs. category average
// 4. NCR table: recent NCRs with status
// 5. Action: Generate report (PDF export)
```

**Testing:**
- Scorecard page loads with correct metrics for selected vendor
- Trend chart shows 8 quarters of data with correct values
- Category average calculated correctly (average of all vendors in same UNSPSC category)
- PDF export generates downloadable report with all scorecard data
- Empty state: vendor with no operational data shows "No performance data available"

---

## Phase 8 -- Spend Analytics & Reporting

**Duration:** 3-4 weeks
**Goal:** Spend analytics dashboard with drill-down by vendor, UNSPSC category, business unit, and time period. Anomaly flagging.
**Prerequisites:** Phase 4

### Task 8.1: Spend Record Generation

**What:** Background job that generates normalised spend records from approved/paid invoices. Records include vendor, UNSPSC category, department, cost centre, amount, and USD-normalised amount for cross-currency analytics.

**Design:**

```typescript
// BullMQ job triggered when invoice status changes to 'approved' or 'paid'
// Creates spend_record entries from invoice line items
// Currency conversion using daily exchange rates (fetched from ECB API or similar)

// spend_record table:
// organisation_id, vendor_id, invoice_id, po_id, commodity_code,
// department, cost_centre, amount, currency_code, amount_usd, spend_date
```

**Testing:**
- Invoice approved: spend records created for each line item
- Multi-currency: GBP invoice converted to USD using correct exchange rate
- Spend records linked to correct vendor, invoice, and PO
- Duplicate prevention: same invoice doesn't create duplicate spend records on re-processing
- Spend totals reconcile with invoice totals (no rounding errors beyond 1 cent)

### Task 8.2: Spend Analytics Dashboard

**What:** Interactive dashboard with spend visualisations: spend by vendor (bar chart), spend by UNSPSC category (treemap), spend over time (area chart), top 10 vendors table, and spend concentration metrics.

**Design:**

```typescript
// apps/web/src/app/spend/page.tsx
// Date range selector (default: current year)
// Filters: vendor, UNSPSC category, department, cost centre

// API endpoints:
// GET /spend/by-vendor?from=2026-01-01&to=2026-12-31&limit=10
// GET /spend/by-category?from=...&to=...&level=2 (UNSPSC family level)
// GET /spend/over-time?from=...&to=...&granularity=month
// GET /spend/summary (total spend, vendor count, avg per vendor, concentration HHI)

// UNSPSC hierarchy drill-down using ltree:
// Click on "IT/Telecom" segment -> shows families -> click "Software" -> shows classes
```

**Testing:**
- Dashboard loads with correct totals matching sum of spend_records in date range
- Bar chart shows top 10 vendors by spend with correct amounts
- UNSPSC treemap renders with correct hierarchy; clicking drills down to next level
- Time series chart shows monthly spend trend
- Date range filter updates all visualisations
- Export to CSV: downloads tabular spend data for selected filters
- Performance: dashboard loads in under 3 seconds with 100K spend records

### Task 8.3: Spend Anomaly Detection

**What:** Rule-based anomaly detection for spend patterns: invoice amount significantly higher than historical average for this vendor, spike in spend for a category, vendor with no PO (maverick spend), and duplicate invoices.

**Design:**

```typescript
// BullMQ job runs after each spend record creation
// Anomaly rules:
// 1. Invoice amount > 3x rolling 12-month average for this vendor -> flag
// 2. Monthly category spend > 2x previous month for same category -> flag
// 3. Invoice without PO reference (non-PO invoice) -> flag as maverick spend
// 4. Invoice with same amount, vendor, and date as another invoice -> flag as potential duplicate

// Flagged spend records: is_anomaly = true, anomaly_details JSONB with explanation
// Dashboard widget: "Anomalies requiring review" with dismiss/investigate actions
```

**Testing:**
- Vendor averaging $10K/month invoices; $35K invoice flagged as anomaly (3.5x average)
- New vendor (no history): no anomaly flag (insufficient data)
- Non-PO invoice flagged as maverick spend with explanation
- Potential duplicate detected: same vendor, same amount, same date
- Anomaly dismissed by user: audit logged; not re-flagged
- Anomaly investigated: linked to investigation notes

---

## Phase 9 -- AI-Powered Contract Extraction

**Duration:** 4-5 weeks
**Goal:** Use LLMs to extract obligations, key dates, and clauses from uploaded contract PDFs. Extracted data populates contract_obligation records with confidence scores.
**Prerequisites:** Phase 5

### Task 9.1: PDF Text Extraction Pipeline

**What:** Extract text content from uploaded contract PDFs using a robust pipeline: PDF.js for digital PDFs, Tesseract OCR for scanned documents. Store extracted text alongside the document for search indexing.

**Design:**

```typescript
// BullMQ job triggered on contract document upload
// Pipeline:
// 1. Download PDF from S3
// 2. Extract text via pdf-parse (PDF.js wrapper)
// 3. If text extraction yields < 100 characters (likely scanned), run Tesseract OCR
// 4. Store extracted text in document.extracted_data.full_text
// 5. Index for full-text search (PostgreSQL tsvector)

// apps/api/src/modules/document/extraction.worker.ts
@Processor('document-extraction')
export class ExtractionWorker {
  @Process()
  async extract(job: Job<{ documentId: string }>) {
    const doc = await this.documentService.findById(job.data.documentId);
    const buffer = await this.s3.getObject(doc.storagePath);
    let text = await pdfParse(buffer);
    if (text.length < 100) {
      text = await this.ocr.recognize(buffer);
    }
    await this.documentService.updateExtractedData(doc.id, { fullText: text });
  }
}
```

**Testing:**
- Digital PDF: text extracted correctly; matches content visible in PDF viewer
- Scanned PDF: OCR produces readable text (acceptable error rate < 5%)
- Large PDF (100+ pages): extraction completes within 60 seconds
- Extracted text searchable via full-text search endpoint
- Non-PDF document types (DOCX): handled by appropriate parser
- Corrupt/empty PDF: job fails gracefully; document status set to `extraction_failed`

### Task 9.2: LLM-Based Obligation Extraction

**What:** Use Claude API to analyse extracted contract text and identify obligations: renewal dates, SLAs, liability caps, price escalation clauses, termination provisions, insurance requirements, and data processing terms. Create contract_obligation records with confidence scores.

**Design:**

```typescript
// apps/api/src/modules/contract/ai-extraction.service.ts
@Injectable()
export class AiExtractionService {
  constructor(private readonly anthropic: Anthropic) {}

  async extractObligations(contractId: string): Promise<ExtractedObligation[]> {
    const contract = await this.contractService.findById(contractId);
    const documentText = contract.document.extractedData.fullText;

    const response = await this.anthropic.messages.create({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 4096,
      messages: [{
        role: 'user',
        content: `Analyse this vendor contract and extract all obligations, commitments, and key terms.
For each obligation found, provide:
- type: one of [sla, renewal_date, price_escalation, liability_cap, termination_clause, payment_terms, insurance_requirement, data_processing, confidentiality, other]
- description: plain language description of the obligation
- due_date: specific date if mentioned (ISO 8601 format) or null
- recurrence: one_time | monthly | quarterly | annually | ongoing
- responsible_party: buyer | vendor | mutual
- confidence: 0-100 score indicating extraction confidence
- source_text: exact quote from the contract supporting this extraction

Contract text:
${documentText}`
      }],
    });

    const obligations = this.parseResponse(response);

    // Create contract_obligation records with extracted_by='ai'
    for (const obligation of obligations) {
      await this.obligationService.create(contractId, {
        ...obligation,
        extractedBy: 'ai',
        confidence: obligation.confidence,
      });
    }

    return obligations;
  }
}
```

**Testing:**
- Extract obligations from a sample master services agreement; identify at least: renewal date, payment terms, liability cap, termination clause
- Each extracted obligation has a confidence score; scores above 80% are reasonably accurate
- Source text quotes match actual contract content
- Obligations created with `extracted_by: 'ai'` and appropriate confidence scores
- User can review AI-extracted obligations: confirm, edit, or delete each one
- Confirmed obligations promoted to `status: 'active'`; unconfirmed remain in `status: 'pending_review'`
- Re-extraction on same contract does not create duplicates (idempotency check)
- API rate limiting: max 10 extraction requests per minute to manage LLM API costs

### Task 9.3: Bulk Contract Import & Analysis

**What:** Upload a ZIP archive of contract PDFs for bulk extraction. Each PDF is processed through the extraction pipeline and AI obligation extraction. Progress tracking and results summary.

**Design:**

```typescript
// POST /contracts/bulk-import
// Multipart upload: ZIP file containing PDFs
// 1. Extract ZIP to temp directory
// 2. Create contract + document record for each PDF
// 3. Queue each for text extraction and AI obligation extraction
// 4. Return bulk import job ID for progress tracking

// GET /contracts/bulk-import/:jobId/status
// Returns: { total: 50, processed: 35, succeeded: 33, failed: 2, errors: [...] }
```

**Testing:**
- Upload ZIP with 10 PDFs; all 10 processed; contracts and obligations created
- Progress endpoint shows real-time status updates
- Failed extraction (corrupt PDF) recorded in errors; other files continue processing
- Duplicate detection: same PDF (by SHA-256) already uploaded; skip with warning
- Large batch (100 PDFs): processes without timeout; completes within 30 minutes

---

## Phase 10 -- Continuous Risk Monitoring & External Data Feeds

**Duration:** 4-5 weeks
**Goal:** Real-time vendor risk monitoring from external news, financial, and cybersecurity data feeds. Automated risk score updates between formal review cycles.
**Prerequisites:** Phase 6

### Task 10.1: External Data Feed Integration

**What:** Integrate with external data sources for continuous vendor monitoring: news feeds (for adverse media), financial health signals, and cybersecurity breach databases. Configurable per-vendor monitoring based on risk tier.

**Design:**

```typescript
// Data feed connectors (pluggable architecture):
// 1. News feed: RSS/API integration with Google News, NewsAPI, or GDELT
//    - Monitor vendor legal name and trade name for adverse mentions
//    - NLP sentiment analysis to filter noise (only negative/critical articles)
// 2. Financial health: D&B Direct API, OpenCorporates API
//    - Company status, credit risk indicators, filing delays
// 3. Cybersecurity: Have I Been Pwned enterprise API, SecurityScorecard API
//    - Data breach notifications, security posture changes

// BullMQ repeatable jobs by risk tier:
// Critical vendors: monitor every 6 hours
// High: daily
// Medium: weekly
// Low: monthly

// Results stored in vendor.risk_details.monitoring JSONB
// Significant changes trigger: risk score recalculation, notification to risk owner
```

**Testing:**
- News feed returns adverse article about a vendor; risk event created; risk owner notified
- Financial health signal (credit downgrade) triggers risk score update
- Cybersecurity breach detected; vendor risk tier escalated if score exceeds threshold
- Monitoring frequency respects risk tier configuration
- Feed failure (API down): job retried with backoff; admin alerted after 3 failures
- Feed results deduplicated (same article/event not processed twice)

### Task 10.2: Automated Risk Score Recalculation

**What:** When external data feed detects a significant event, automatically recalculate the vendor's risk score incorporating the new data. Update risk tier if thresholds crossed. Create a new risk assessment record of type `continuous`.

**Design:**

```typescript
// Triggered by external feed events
// 1. Load vendor's current risk assessment and factor scores
// 2. Update relevant factor(s) based on event type:
//    - Adverse news -> increase geopolitical/operational factor
//    - Credit downgrade -> increase financial_health factor
//    - Breach detected -> increase cyber_security factor
// 3. Recalculate weighted score and compare to tier thresholds
// 4. If tier changes: create new risk_assessment record, update vendor, notify stakeholders

// Score adjustment rules (configurable):
// Minor adverse news: +5 to relevant factor
// Major adverse news: +15
// Credit downgrade: +20 to financial_health
// Data breach: +25 to cyber_security
```

**Testing:**
- Adverse news event increases vendor risk score by configured amount
- Score increase crosses tier threshold: vendor promoted from Medium to High; notification sent
- Multiple events on same vendor within 24 hours: scores aggregate correctly
- Score adjustment is reversible: when negative news is retracted, score adjusted back
- Risk assessment record created with type `continuous` and data_source `external_feed`
- Risk dashboard reflects updated scores and tier changes in real time

### Task 10.3: Risk Event Timeline

**What:** Chronological timeline view of all risk events for a vendor: assessments, sanctions screenings, external monitoring events, certification changes, and NCRs. Provides a complete risk narrative.

**Design:**

```typescript
// GET /vendors/:id/risk-timeline?from=...&to=...
// Returns unified timeline from multiple sources:
// - risk_assessment records
// - sanctions_screening records
// - external monitoring events (from risk_details.monitoring)
// - certification status changes
// - NCRs
// Sorted by timestamp descending

// apps/web/src/app/vendors/[id]/risk/timeline.tsx
// Visual timeline component with event cards
// Each card shows: event type icon, description, score impact, source, date
```

**Testing:**
- Timeline shows events from all sources in chronological order
- Each event card has appropriate icon and colour coding (red for high-impact, yellow for medium)
- Clicking an event card shows full detail (risk assessment factors, news article link, etc.)
- Date range filter works correctly
- Timeline loads with correct data for the selected vendor (tenant isolation enforced)

---

## Phase 11 -- DORA, ESG & Regulatory Modules

**Duration:** 4-5 weeks
**Goal:** Specialised modules for EU DORA ICT register compliance, ESG supply chain tracking, and regulatory reporting.
**Prerequisites:** Phase 6, Phase 8

### Task 11.1: DORA ICT Third-Party Register

**What:** Dedicated module for managing the ICT contractual arrangement register required by EU DORA (Digital Operational Resilience Act). Tracks all fields specified in DORA ITS 2024/2956 templates. Supports regulatory reporting export.

**Design:**

```typescript
// DORA data stored in vendor.compliance_data.dora JSONB
// Dedicated DORA management pages for viewing and editing DORA-specific fields
// Fields per ITS template:
// - arrangement_ref_number, ict_service_type, function_supported
// - is_critical_important, data_location_countries
// - subcontracting_allowed, exit_plan_documented, audit_rights_included
// - start_date, end_date, annual_cost, renewal_type

// API: GET /dora/register - all ICT arrangements for the organisation
// API: GET /dora/report - generate regulatory report in required format

// Subcontracting chain visibility:
// If vendor subcontracts, sub-contractor must also be registered
// Chain depth tracked for critical/important functions
```

**Testing:**
- Create ICT arrangement for a vendor; all DORA ITS fields populated
- Mark arrangement as `critical_important`; additional fields required (exit_plan, audit_rights)
- DORA register report exported in CSV/XML format matching ITS template
- Subcontracting chain: vendor A subcontracts to vendor B; both appear in register with chain reference
- Dashboard: count of ICT arrangements by criticality, missing exit plans, upcoming audits
- Data validation: arrangement_ref_number unique; dates logically consistent

### Task 11.2: ESG & Sustainability Module

**What:** ESG supply chain tracking: sustainability questionnaires per vendor, SMETA audit score tracking, UN Global Compact status, and conflict minerals reporting.

**Design:**

```typescript
// ESG data stored in vendor.compliance_data.esg JSONB
// {
//   smeta_score: number (0-100),
//   last_audit_date: string,
//   un_global_compact_signatory: boolean,
//   conflict_minerals: 'not_applicable' | 'compliant' | 'non_compliant' | 'pending',
//   sustainability_questionnaire_completed: boolean,
//   carbon_footprint_reported: boolean,
//   diversity_certifications: string[]  // e.g., ['minority_owned', 'woman_owned']
// }

// Sustainability questionnaire: configurable per organisation via onboarding_form_template
// ESG dashboard: vendor portfolio ESG summary, risk areas, trends
```

**Testing:**
- Record SMETA audit score for a vendor; displayed on vendor detail and ESG dashboard
- Sustainability questionnaire sent to vendor; vendor completes via portal; responses stored
- ESG dashboard: average SMETA score across vendor portfolio, percentage UN GC signatories
- Conflict minerals reporting: vendors in relevant UNSPSC categories prompted
- Diversity certification tracking: filter vendors by diversity certifications

### Task 11.3: Beneficial Ownership & Conflict-of-Interest Detection

**What:** Record beneficial owners of vendors (name, ownership percentage, country, PEP status). Detect conflicts of interest when multiple vendors share a beneficial owner. Supports sanctions screening propagation to beneficial owners.

**Design:**

```typescript
// beneficial_owner table (relational, per data model decision)
// POST /vendors/:id/beneficial-owners
// Body: { ownerName, ownerType: 'individual' | 'entity', ownershipPct, countryCode, isPep }

// Conflict detection: BullMQ job on owner creation
// Query: find all other vendors with a beneficial owner matching this name/tax_id
// If match found: create conflict-of-interest alert for procurement team

// Sanctions screening: screen beneficial owner names against OFAC/EU/UN lists
// PEP flagging: politically exposed persons require enhanced due diligence
```

**Testing:**
- Add beneficial owner "John Smith" at 35% to vendor A
- Add beneficial owner "John Smith" at 51% to vendor B -> conflict-of-interest alert created
- PEP-flagged owner triggers enhanced due diligence notification
- Beneficial owner screened against sanctions lists; match handled same as vendor match
- Beneficial ownership report: vendors with incomplete ownership data, PEP exposure

---

## Phase 12 -- ERP Integrations, API Platform & Ecosystem

**Duration:** 5-6 weeks
**Goal:** Pre-built ERP connectors, webhook system, public API documentation, and ecosystem tooling for third-party integration.
**Prerequisites:** All prior phases (stable API surface)

### Task 12.1: QuickBooks Integration

**What:** Bi-directional sync between VMS and QuickBooks Online: vendors synced as QB Vendors, POs synced as QB Purchase Orders, invoices synced as QB Bills. OAuth 2.0 connection flow.

**Design:**

```typescript
// apps/api/src/modules/integration/quickbooks/quickbooks.service.ts
// OAuth 2.0 connection flow via Intuit Developer API
// Sync operations:
// 1. Vendor -> QB Vendor: sync on vendor approval
// 2. PO -> QB Purchase Order: sync on PO approval (optional, configurable)
// 3. Invoice (matched) -> QB Bill: sync on invoice approval
// 4. QB Payment -> VMS Invoice status: webhook from QB on payment

// Field mapping configurable per organisation
// Conflict resolution: VMS is source of truth; QB changes flagged for review
```

**Testing:**
- OAuth flow: connect QuickBooks account; tokens stored securely
- Vendor sync: approved vendor created in QB; QB Vendor ID stored in VMS
- Invoice sync: matched invoice creates QB Bill with correct amounts and vendor reference
- Sync error handling: QB API rate limit hit; retry with exponential backoff
- Disconnect: revoke QB access; sync stops; existing records unaffected
- Duplicate prevention: same vendor not created twice in QB on re-sync

### Task 12.2: Xero Integration

**What:** Bi-directional sync with Xero accounting: vendors as Xero Contacts, invoices as Xero Bills. Similar architecture to QuickBooks integration.

**Design:**

```typescript
// Same pattern as QuickBooks integration
// Xero API uses OAuth 2.0 with tenant (organisation) selection
// Vendor -> Xero Contact, Invoice -> Xero Bill
// Xero webhook for payment status updates
```

**Testing:**
- OAuth flow with Xero tenant selection succeeds
- Vendor sync creates Xero Contact with correct details
- Invoice sync creates Xero Bill with correct line items and tax
- Multi-currency: invoice in EUR synced to Xero with correct currency

### Task 12.3: Webhook System

**What:** Outbound webhook system allowing external systems to subscribe to VMS events: vendor.approved, po.approved, invoice.matched, risk.tier_changed, contract.expiring, etc.

**Design:**

```typescript
// webhook_subscription table:
// organisation_id, event_type, target_url, secret (for HMAC signing),
// is_active, failure_count, last_triggered_at

// POST /webhooks
// Body: { eventType: 'vendor.approved', targetUrl: 'https://...', secret: 'hmac-secret' }

// Webhook delivery:
// 1. Event occurs (vendor approved)
// 2. Find all active subscriptions for this event type and organisation
// 3. POST to target_url with JSON payload signed with HMAC-SHA256
// 4. Retry on failure: 3 attempts with exponential backoff (1s, 10s, 60s)
// 5. After 10 consecutive failures: disable subscription; notify admin

// Webhook payload format:
// { event: 'vendor.approved', timestamp: '...', data: { vendorId, legalName, ... },
//   signature: 'hmac-sha256-hex' }
```

**Testing:**
- Create webhook subscription; vendor approved; POST received at target URL
- HMAC signature validation: receiver can verify payload authenticity
- Failed delivery (target returns 500): retried 3 times; failure count incremented
- 10 consecutive failures: subscription auto-disabled; admin notified
- Webhook delivery log: GET /webhooks/:id/deliveries shows all attempts with status codes
- Event types list: GET /webhooks/event-types returns all subscribable events

### Task 12.4: Public API Documentation & Developer Portal

**What:** Polish the auto-generated OpenAPI 3.1 spec with examples, descriptions, and authentication guides. Publish interactive API documentation. Provide SDKs or client generation instructions.

**Design:**

```typescript
// Enhanced Swagger decorators on all controllers
@ApiOperation({ summary: 'List vendors', description: 'Returns a paginated list...' })
@ApiQuery({ name: 'status', enum: VendorStatus, required: false })
@ApiResponse({ status: 200, description: 'Paginated vendor list', type: VendorListResponse })
@ApiResponse({ status: 401, description: 'Authentication required' })

// docs/api/ directory:
// - Authentication guide (OAuth 2.0 flows, API key generation)
// - Rate limiting documentation (100 req/min per API key)
// - Pagination conventions (cursor-based for large lists)
// - Error response format
// - Webhook integration guide
// - Changelog

// Auto-generated SDK: `npx openapi-generator-cli generate -i openapi.json -g typescript-fetch -o sdk/`
```

**Testing:**
- OpenAPI spec validates without errors (swagger-cli validate)
- All endpoints have descriptions, parameter documentation, and response examples
- Authentication guide covers: API key creation, OAuth 2.0 client credentials, OIDC SSO
- TypeScript SDK generated from spec compiles without errors
- Rate limiting: 101st request within 1 minute returns 429 with Retry-After header

### Task 12.5: NetSuite / SAP ERP Connector Framework

**What:** Pluggable connector framework for enterprise ERPs. Initial connectors for NetSuite (SuiteTalk REST API) and SAP S/4HANA (OData API). Framework allows community-contributed connectors.

**Design:**

```typescript
// apps/api/src/modules/integration/connector.interface.ts
export interface ErpConnector {
  name: string;
  connect(config: ConnectionConfig): Promise<void>;
  syncVendor(vendor: Vendor): Promise<SyncResult>;
  syncPurchaseOrder(po: PurchaseOrder): Promise<SyncResult>;
  syncInvoice(invoice: Invoice): Promise<SyncResult>;
  receivePaymentStatus(externalId: string): Promise<PaymentStatus>;
  disconnect(): Promise<void>;
}

// Connectors are NestJS dynamic modules registered at startup
// Configuration stored in organisation.settings.integrations JSONB
// Each connector handles its own authentication, field mapping, and error handling
```

**Testing:**
- Connector interface fully documented with TypeScript types
- NetSuite connector: OAuth 2.0 authentication; vendor sync creates NS Vendor record
- SAP connector: OData authentication; vendor sync creates SAP Business Partner
- Connector failure (network error): graceful handling with retry
- Connector configuration UI in settings page; test connection button
- Community connector guide: step-by-step for creating a new connector module

---

## Definition of Done

Each phase is considered done when ALL of the following are satisfied:

### Code Quality
- [ ] All TypeScript compiles without errors (`tsc --noEmit` passes)
- [ ] ESLint passes with zero warnings on all changed files
- [ ] No `any` types except where explicitly documented with justification
- [ ] All public functions and complex logic have JSDoc comments

### Testing
- [ ] Unit tests cover all service-layer business logic (minimum 80% line coverage for the phase)
- [ ] Integration tests verify database operations with a real PostgreSQL instance (not mocks)
- [ ] API endpoint tests (supertest) cover all happy paths and key error paths
- [ ] Frontend component tests (Vitest + Testing Library) cover interactive components
- [ ] E2E tests (Playwright) cover critical user flows introduced in this phase
- [ ] All existing tests continue to pass (no regressions)

### Security
- [ ] No secrets in source code; all credentials via environment variables
- [ ] Authentication required on all non-public endpoints
- [ ] RBAC enforced on all mutating operations
- [ ] Multi-tenancy isolation verified with cross-tenant test cases
- [ ] Input validation (Zod) on all API request bodies and query parameters
- [ ] SQL injection prevention verified (parameterised queries via Drizzle ORM)
- [ ] Sensitive data (bank accounts, tax IDs) encrypted at rest

### Documentation
- [ ] OpenAPI spec updated with new endpoints (auto-generated from NestJS decorators)
- [ ] Architecture Decision Records (ADRs) written for significant design choices
- [ ] Database migration files committed and tested (up and down migrations)

### Operations
- [ ] Docker images build successfully for all apps
- [ ] Docker Compose starts the full stack from scratch without manual steps
- [ ] Health check endpoints reflect the health of all dependencies
- [ ] Logging follows structured JSON format with correlation IDs
- [ ] GitHub Actions CI passes on the phase's final PR

### Review
- [ ] Code review completed by at least one other contributor
- [ ] Demo of new functionality recorded or presented to stakeholders
- [ ] Known issues and tech debt documented in GitHub issues with appropriate labels
