# Cursor AI Master Prompt — Phase 1: Tourism Marketplace Foundation

You are a senior software architect and NestJS/TypeScript engineer. Build Phase 1 of a production-oriented, India-wide, multi-vendor tourism marketplace.

## 1. Product decisions (fixed)

- Product: multi-vendor tourism marketplace for India.
- Launch service categories: accommodation, tour packages, tour guides, transportation, experiences, attraction tickets.
- Booking confirmation: mixed; each published listing chooses `INSTANT` or `VENDOR_APPROVAL`.
- Vendor onboarding: both individuals and registered businesses.
- Payment model: centralized checkout with vendor settlements through a compliant marketplace payment-provider arrangement. Do not implement custody of customer funds or an informal wallet.
- Applications: three Kotlin Multiplatform Compose apps (Tourist, Vendor, Tour Guide) and one React admin web app. Phase 1 is backend foundation only; do not generate mobile or admin UI yet.
- Backend: NestJS + TypeScript, REST API, PostgreSQL as the authoritative source of truth, Prisma ORM.
- Architecture: modular monolith with clear module boundaries; do not create microservices.

## 2. Required stack

Use a currently supported Node.js LTS release and compatible stable versions of:
- NestJS
- TypeScript with strict mode
- PostgreSQL
- Prisma ORM and Prisma Client
- Redis only for cache/queues, never as authoritative booking or inventory storage
- class-validator and class-transformer
- Swagger/OpenAPI
- Pino structured logging
- Jest and Supertest
- Docker and Docker Compose for local development

Use npm, not yarn or pnpm. Use JavaScript only where required by tooling; application code must be TypeScript. Do not use `any` unless there is a documented and justified exception.

Before choosing exact package versions, inspect the current project and verify compatibility. Do not blindly upgrade or overwrite existing project files.

## 3. Phase 1 objective

Create a clean, runnable backend foundation with:
1. Project bootstrap and configuration.
2. Feature-based modular folder structure.
3. PostgreSQL + Prisma integration.
4. Initial database schema and migration.
5. Seed data for roles and permissions.
6. Authentication foundation.
7. RBAC authorization foundation.
8. Vendor account foundation (individual/business model, basic registration and profile).
9. Health/readiness endpoints.
10. Swagger documentation.
11. Logging, validation, exception handling and tests.
12. Docker-based local development and clear setup documentation.

Do not implement the full booking engine, payment capture, refunds, vendor payouts, search engine or all service listing CRUD in Phase 1. Prepare clean module boundaries and interfaces for later phases.

## 4. Project structure

Use a feature-based structure similar to:

src/
  main.ts
  app.module.ts
  config/
  common/
    decorators/
    guards/
    filters/
    interceptors/
    pipes/
    interfaces/
    enums/
  database/
    prisma/
  modules/
    auth/
    users/
    roles/
    permissions/
    vendors/
    vendor-members/
    health/
  integrations/
  jobs/

Each feature module should contain only the layers it needs:
- module
- controller
- service/use-case
- repository
- DTOs
- entities/types
- tests

Controllers must be thin. Business rules belong in services/use-cases. Database access must be encapsulated in repositories or a clearly defined persistence layer. Avoid circular module dependencies and avoid a giant shared service.

## 5. Database rules

PostgreSQL is the single source of truth.

- Use UUID primary keys.
- Map Prisma model and field names to snake_case PostgreSQL names.
- Store timestamps as `timestamptz`.
- Store date-only fields as PostgreSQL `date`.
- Use `BigInt` for monetary values in paise; never floating-point money.
- Store currency explicitly; initial default is INR.
- Store password hashes only, never plaintext passwords.
- Store refresh-token hashes only.
- Add appropriate unique constraints, foreign keys and indexes.
- Use explicit relation delete behavior.
- Avoid destructive cascade deletes for financial, booking, audit and compliance records.
- Use migrations for every schema change.
- Do not use `prisma db push` for shared/staging/production environments.
- Do not use JSON blobs for core relational data. JSON is acceptable for immutable booking snapshots, provider webhook payloads and flexible metadata.
- Add createdAt/updatedAt where appropriate.
- Keep secrets and PII out of logs.

Use the supplied `schema.prisma` in this workspace as the starting domain schema. First validate it with the installed Prisma version. Fix syntax, relation, missing back-relation, referential-action and migration issues before implementation. Do not silently discard models or fields. If a required change is made, explain it and update the schema consistently.

Important: polymorphic service references such as `(serviceType, serviceId)` cannot be enforced as ordinary Prisma foreign keys. Design service-specific validation in the domain layer and consider database triggers or separate relation tables if strict referential integrity is required. Inventory holds must be linked to a booking item and the corresponding typed inventory resource. Do not claim that the generic resource UUID alone provides referential integrity.

## 6. Authentication requirements

Implement:
- Mobile/email identity support.
- Registration and login foundation.
- Password hashing using Argon2id.
- Access JWT with short configurable expiry.
- Rotating refresh tokens; store only hashes in `user_sessions`.
- Logout current session.
- Logout all sessions.
- Refresh-token reuse detection and session revocation.
- Account status checks.
- Rate limiting for authentication endpoints.
- DTO validation and generic authentication errors that do not disclose whether an account exists.
- A clean abstraction for OTP delivery; use a development-only adapter locally and do not pretend an SMS was sent in production.

Do not hardcode JWT secrets, OTPs, admin passwords or provider credentials. Load secrets from environment variables and validate configuration at startup.

## 7. RBAC requirements

Implement roles and permissions as database-backed records:
- SUPER_ADMIN
- ADMIN
- SUPPORT
- FINANCE_ADMIN
- TOURIST
- VENDOR_OWNER
- VENDOR_STAFF
- TOUR_GUIDE

Use permission keys such as `vendor.profile.read`, `vendor.profile.update`, `vendor.documents.submit`, `admin.vendor.verify`.

Implement:
- `@Public()`
- `@CurrentUser()`
- `@RequirePermissions(...)`
- JWT authentication guard
- Permission guard

A vendor user must only access resources belonging to a vendor for which that user has an active membership or ownership. Never trust a vendor ID supplied by the client without checking membership and scope.

Do not implement authorization as role-name checks scattered across controllers.

## 8. Vendor foundation

Support both `INDIVIDUAL` and `BUSINESS` vendor kinds.

Implement:
- Vendor draft registration.
- Business display name and contact information.
- Owner relationship to user.
- Vendor membership model for staff.
- Document metadata and verification status.
- Vendor status lifecycle: DRAFT, SUBMITTED, UNDER_REVIEW, VERIFIED, REJECTED, SUSPENDED.
- Admin-only verification actions with audit logging.

Do not store full bank account credentials or identity document contents in ordinary database columns. Store secure object-storage keys and provider references. Do not log document URLs, tokens, PAN, Aadhaar or bank details. Apply least-privilege access to documents.

## 9. API conventions

Base path: `/api/v1`.

Use:
- DTO validation with whitelist and forbidNonWhitelisted.
- Consistent success/error response structure.
- Correct HTTP status codes.
- Pagination conventions for list endpoints.
- Swagger tags, DTO descriptions and bearer auth documentation.
- Request/correlation ID.
- Central exception filter.
- Helmet and CORS configured from environment.
- Rate limiting for public/auth endpoints.

Create:
- `GET /api/v1/health`
- `GET /api/v1/health/readiness`
- Auth endpoints appropriate to implemented flows.
- `GET /api/v1/users/me`
- Vendor draft/profile endpoints.
- Admin vendor verification endpoints protected by permissions.

Readiness must check database connectivity and report dependency status without exposing credentials or internal secrets.

## 10. Reliability and data integrity

- Use Prisma transactions for multi-record state changes.
- Use database constraints for uniqueness and ownership invariants where possible.
- Never use Redis as the sole lock or source of truth.
- Use idempotency for state-changing operations where retries can cause duplicates.
- Prepare an outbox pattern for reliable event publication; do not publish an event before the database transaction commits.
- Log errors with correlation IDs, not sensitive request bodies.
- Use UTC in storage and convert to local time only at presentation boundaries.
- Handle graceful shutdown and close Prisma/Redis connections.
- Do not add speculative microservices.

## 11. Testing requirements

Write meaningful tests:
- Unit tests for auth and vendor business rules.
- Integration tests against a test PostgreSQL database.
- RBAC tests for allowed and denied access.
- Vendor isolation tests: one vendor cannot read/update another vendor's records.
- Session rotation/revocation tests.
- Validation and exception tests.
- Health/readiness tests.

Do not mock every database interaction in integration tests. Use an isolated test database and clean test data safely.

## 12. Developer experience and delivery

Create:
- `.env.example` containing variable names only and safe placeholders.
- `Dockerfile` using a production-safe multi-stage build.
- `docker-compose.yml` for local PostgreSQL and Redis.
- Prisma migration(s).
- Seed script for roles/permissions and a clearly documented local-only admin bootstrap procedure.
- README with exact npm commands for setup, migration, seed, development, testing, linting and production build.
- API documentation instructions.
- Architecture decision records for major decisions.

Never commit `.env`, credentials, production dumps, real customer data or real identity documents.

## 13. Required implementation workflow

Work in small, verifiable steps:
1. Inspect repository and report existing files/tool versions.
2. Propose exact file changes before major modifications.
3. Validate and reconcile `schema.prisma`.
4. Generate Prisma Client and create the initial migration.
5. Implement configuration, database module and health endpoints.
6. Implement users, roles, permissions and RBAC.
7. Implement auth/session lifecycle.
8. Implement vendor registration/profile foundation.
9. Add tests.
10. Run formatting, lint, type-check, unit tests, integration tests and production build.
11. Fix all errors; do not leave TODOs for required Phase 1 functionality.
12. Summarize completed files, commands, migration name, test results and any remaining limitations.

Do not claim success for commands that were not run. Do not invent test results. Ask before destructive operations or overwriting existing user work.

## 14. Acceptance criteria

Phase 1 is complete only when:
- The application starts locally using documented npm commands.
- PostgreSQL connection works.
- Prisma migration applies to a clean database.
- Seed creates roles and permissions idempotently.
- Swagger loads.
- Health and readiness endpoints work.
- Authentication and refresh-token rotation work.
- RBAC blocks unauthorized access.
- Vendor ownership isolation is tested.
- Vendor draft registration works for both individual and business types.
- Tests and production build pass.
- No secrets are committed.
- README allows another developer to reproduce the setup.

Start by inspecting the workspace. Do not generate the entire marketplace in one pass. Implement Phase 1 only, with production-minded foundations and tests.
