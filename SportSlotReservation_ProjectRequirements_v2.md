# SportSlotReservation — Project Requirements (v2.0)
#
# Version: 2.0
# Date: 20 June 2026
# This document defines WHAT we build.
# Pair with ThreeAgent_Engineering_Protocol_v2.md which defines HOW.

# ═══════════════════════════════════════════════════════════════
# PROJECT IDENTITY
# ═══════════════════════════════════════════════════════════════

- **Product:** SportSlotReservation
- **Purpose:** Multi-tenant SaaS for Indian residential community sports facility booking
- **Brand:** Chandra AI Labs (chandraailabs.com)
- **Repo:** github.com/chandranakkalakunta/sport-slot-reservation (public)
- **Local:** ~/Documents/Learning/Projects/sport-slot-reservation
- **Copyright:** Chandra AI Labs (chandraailabs.com)
- **Commit email:** chandra.n@chandraailabs.com
- **Admin email:** admin@chandraailabs.com (GCP org admin — locked away for emergencies)

# ═══════════════════════════════════════════════════════════════
# CURRENT OPERATIONAL STATE (live snapshot)
# ═══════════════════════════════════════════════════════════════

> Live infrastructure snapshot as of this revision. This reflects the running DEV
> environment, not aspirational scope. Tenant slugs are runtime data — query the
> admin UI; they are deliberately not listed here.

- **Current phase:** Phase 7 (multi-workstream feature/infra). 7.1 Notifications COMPLETE; 7.2–7.6 PENDING.
- **Backend:** Cloud Run `sport-slot-api`, asia-south1 — https://sport-slot-api-yw2l7pv63a-el.a.run.app
- **Frontend:** Firebase Hosting `sport-slot-dev.web.app` (static PWA — NOT Cloud Run + nginx; the ADR-0001 frontend line is superseded by ADR-0012)
- **Database:** Firestore Native Mode (default DB), asia-south1, deny-all rules
- **Cache / locks:** Memorystore Redis `sport-slot-redis`, 10.123.55.171:6379, READY
- **Email:** Resend, verified domain `mail.chandraailabs.com` (SPF + DKIM + feedback MX on Namecheap); async via Cloud Tasks queue `notifications`; live end-to-end email verified from no-reply@mail.chandraailabs.com
- **Cloud Tasks:** queue `notifications` (asia-south1, max_attempts=5, 5 dispatches/sec)
- **Service Accounts (5):** sa-cloud-run, sa-firebase-admin, sa-cloud-build, sa-monitoring, sa-tasks-invoker
- **Secrets (Secret Manager):** redis-auth, resend-api-key (version 4 enabled, prior versions disabled)
- **WIF:** `github-actions-pool` — principalSet holds IAM **directly** (no deploy-SA, per ADR-0018)
- **Branch protection:** main protected; requires PR + backend-gates + frontend-gates checks; strict=true; enforce_admins=false
- **GCP project:** sport-slot-dev (number 707808711911), region asia-south1; **trial credits expire 2026-09-05**
- **Tenants currently provisioned:** query the admin UI (runtime data, not part of requirements)

# ═══════════════════════════════════════════════════════════════
# DOMAIN MODEL
# ═══════════════════════════════════════════════════════════════

## Multi-Tenant Hierarchy

- **Level 1: Platform Admin** — Global parameters, metrics, tenant onboarding
- **Level 2: Tenant** — Each housing community/society, isolated with custom rules
- **Level 3: Household/Family** — Tied to a physical flat number within a tenant
- **Level 4: Resident/User** — Individual profiles tied to a household

## Tenant Identification

- URL: {tenant-slug}.sportbook.chandraailabs.com
- Wildcard DNS — zero DNS burden on tenants
- Platform admin assigns slugs during onboarding
- JWT is source of truth for tenant identity, URL is for UX

## Per-Tenant Branding

Each tenant gets: logo, favicon, primary/secondary/background colors, font family,
footer text, contact email. Applied via CSS variables based on subdomain.

## User Roles

- **platform_admin** — Full system access
- **tenant_admin** — Manages their tenant (society manager)
- **resident** — Books slots, views own bookings
- **guest** — Limited access (future)
- **tenant_facility_admin** — Manages specific facility (Phase 3+)
- **resident_household_head** — Manages household members (Phase 3+)

## Dynamic Policy Engine

Zero-code tenant onboarding. Rules resolve: Tenant Override → Global Default.

Configurable parameters:
- `max_slots_per_user_per_sport_per_day` (integer, default 1)
- `booking_horizon_days` (days in advance, default 1)
- `booking_window_open_time` (e.g., 20:00 IST)
- `cancellation_buffer_hours` (hours before slot, default 2)
- `max_sub_profiles_per_household` (cap, default 5)
- `allow_tenant_profile_bookings` (boolean for renter parity)
- `dynamic_pricing_enabled` (boolean for peak/off-peak)
- `billing_cycle_type` (MONTHLY_POSTPAID | BIWEEKLY | PREPAID)
- `billing_cycle_anchor_day` (day of month/week)
- `active_notification_gateways` (WhatsApp, SMS, Email)
- Dynamic slot durations per facility (not fixed 60 minutes)

# ═══════════════════════════════════════════════════════════════
# CORE WORKFLOWS
# ═══════════════════════════════════════════════════════════════

## User Provisioning
- CSV/API bulk upload by society management
- Self-service resident registration via invite codes
- Invite code format: TENANT-FLATID-RANDOM6 (single-use, 7-day expiry)

## Facility Grid Management
- Dynamic facilities (Badminton Court 1, Tennis Court 2, etc.)
- Custom slot increments per facility
- Profile-based operations

## Booking Engine
- Flash-traffic at booking window open (20:00 IST)
- Redis distributed lock prevents double-booking
- Per-user and per-household quotas prevent slot hoarding
- Idempotent booking creation

## Pricing Engine
- Flat rates or time-based variations
- Peak hours (weekends/mornings) vs off-peak
- Configurable per tenant

## Post-Paid Billing Ledger
- Immutable transaction ledger per household
- Flat-grouped billing (not per-user)
- Automated statement generation
- No payment gateway initially (offline settlement)

## Notifications
- WhatsApp + SMS + Email
- Event-driven: booking confirmation, cancellation, reminders
- Periodic: monthly summary statements
- Per-tenant gateway configuration

## AI Booking Agent (Phase 9 — DEFERRED)
- Natural language text/voice interface
- Human-in-the-loop interrupt for side-effectful operations
- Conversation memory (future)

# ═══════════════════════════════════════════════════════════════
# TECHNOLOGY STACK (per Phase 0 ADRs)
# ═══════════════════════════════════════════════════════════════

## ADR-0001: Tech Stack
- Backend: Python 3.12 + FastAPI
- Frontend: React 18 + Vite + TypeScript + PWA
- Containerization: Multi-stage Dockerfile on Cloud Run
- Python packages: uv
- Node packages: pnpm
- Architecture: Stateless services (mandatory)
- Mobile: PWA first, React Native Phase 9+ if needed

> **Annotation (superseded):** The frontend deployment lines above (Cloud Run + nginx
> containerised frontend) are **superseded by ADR-0012**. The frontend ships as a static
> React/Vite/TS PWA on **Firebase Hosting**, not on Cloud Run. The Cloud Run containerisation
> guidance applies to the backend service only. This annotation already exists in the repo ADR.

## ADR-0002: Database
- Cloud Firestore Native Mode (logical tenant isolation)
- Cloud Memorystore Redis (distributed locks, caching)
- Per-country deployments for data sovereignty
- BigQuery federation for cross-country reporting

## ADR-0003: Build Tooling
- Makefile (discovery layer) + bash scripts (implementation)
- Self-documenting via `make help`
- Safety guardrails: typed confirmation for destructive ops

## ADR-0004: Tenant Isolation
- 5-layer defense-in-depth:
  1. Firestore Security Rules (database level)
  2. Repository Pattern (code level — TenantContext required)
  3. Auth Middleware (JWT vs URL cross-check)
  4. Automated Tests (cross-tenant access tests)
  5. CI/CD Gates (static analysis blocks raw queries)
- Subdomain identification with wildcard DNS

## ADR-0005: Cost Baseline
- DEV ≤₹5,000/month
- PROD target ≤₹2,000/tenant/month (projected ~₹195 at 200 tenants)
- 4-tier alert thresholds (50/75/100/120%)
- Hard limits at 100%, auto-shutdown at 120%

# ═══════════════════════════════════════════════════════════════
# SECURITY POSTURE
# ═══════════════════════════════════════════════════════════════

## Investment Level: Level 3+ (match HR RAG; L4 controls planned in Phase 8 charter)

### Security Maturity Ladder (so "L3+" has explicit meaning)
- **L1 — Basic:** Auth present, secrets out of source, HTTPS. Largely reactive.
- **L2 — Managed:** Centralised secrets, least-privilege SAs, basic CI checks, structured logging.
- **L3 — Engineered:** Defense-in-depth across layers, zero static credentials (WIF + impersonation), fail-closed defaults, privacy-by-design, automated security gates in CI/CD.
- **L4 — Hardened:** CMEK everywhere, Binary Authorization, signed builds, MFA-enforced admins, VPC-SC, periodic pen testing, formal compliance audits.

**"Level 3+" = fully at L3 today, with selected L4 controls (Binary Auth, KMS-signed builds, CMEK, MFA) documented in the Phase 8 security charter but NOT yet shipped.**

## Principles (with one-line operational examples)
1. **Defense-in-Depth** — tenant isolation runs across 5 layers: Firestore rules + repository pattern + auth middleware + cross-tenant tests + CI gates (ADR-0004).
2. **Least Privilege** — `sa-tasks-invoker` holds only `run.invoker` on `sport-slot-api`.
3. **Secure by Default** — Firestore deny-all baseline; CI gates fail closed.
4. **Zero Static Credentials** — ADC locally, WIF in CI/CD, SA impersonation for OAuth2 REST (Firebase Hosting deploy). No JSON keys.
5. **Privacy by Design** — SHA-256 hashed analytics IDs; no PII in logs.
6. **Fail Closed** — the OIDC verifier raises 401/403 on any verification exception.
7. **Verify, Don't Trust** — the Coordinator validates independently; architecture tests forbid raw Firestore access in handlers.

## Security Controls — shipped vs deferred (honest reconciliation)

**Shipped (operational, L3):**
- Zero JSON keys; WIF for CI/CD; deny-all Firestore baseline (Phase 1 / Phase 6)
- Security headers, CORS, rate limiting, PII redaction (Phase 2)
- Booking quotas + anti-abuse patterns (Phase 3)
- OIDC-verified Cloud Tasks worker; least-privilege `sa-tasks-invoker` (Phase 7.1)
- Automated CI gates — static analysis blocks raw Firestore queries

**Pending in Phase 7:**
- Cloud Armor + WAF (Phase 7.6 — Load Balancer + Cloud Armor) — PENDING

**Deferred to Phase 8 — documented in the security charter, NOT shipped:**
- Binary Authorization
- KMS signing in Cloud Build
- pip-audit / dependency scanning in CI
- CMEK (Firestore / Secret Manager / GCS)
- MFA enforcement for admins
- Penetration testing
- Formal DPDP compliance review

## Compliance: DPDP Act (India)
- Data stored in India (asia-south1) for Indian residents
- No PII in analytics (SHA-256 hashed IDs only)
- Right to deletion and export
- Breach notification within 72 hours
- Formal DPDP review is deferred to Phase 8 (see deferred items above)

# ═══════════════════════════════════════════════════════════════
# GCP INFRASTRUCTURE (current state)
# ═══════════════════════════════════════════════════════════════

- **Org:** chandraailabs.com (ID: 833112493322)
- **Project:** sport-slot-dev (Number: 707808711911)
- **Billing:** 014A8C-586310-DE4575 (free trial, ₹28,710 credits; **trial credits expire 2026-09-05**)
- **Region:** asia-south1 (Mumbai)
- **State bucket:** gs://sport-slot-dev-tfstate (versioned)
- **APIs:** 18+ enabled (core + operational)
- **Service Accounts (5):** sa-cloud-run, sa-firebase-admin, sa-cloud-build, sa-monitoring, **sa-tasks-invoker** (TF-created in 7.1.2)
- **Secrets (Secret Manager):** redis-auth, resend-api-key (version 4 enabled, prior versions disabled)
- **Cache / locks:** Memorystore Redis `sport-slot-redis`, 10.123.55.171:6379, READY
- **Cloud Tasks:** queue `notifications` (asia-south1, max_attempts=5, 5 dispatches/sec)
- **WIF:** `github-actions-pool` — principalSet **holds IAM directly** (NOT "→ sa-cloud-build", per ADR-0018).
  - Project-level roles: run.admin, artifactregistry.writer, cloudbuild.builds.editor, storage.admin, firebasehosting.admin, redis.viewer, serviceusage.serviceUsageConsumer
  - SA-scoped roles: serviceAccountUser on sa-cloud-run + sa-cloud-build; serviceAccountTokenCreator on sa-firebase-admin
- **Firebase:** Enabled, Web App, Email+Google auth providers; Hosting live at sport-slot-dev.web.app
- **Firestore:** Native Mode, asia-south1, deny-all rules
- **Auth:** ADC pattern (org policy blocks JSON key creation)
- **Terraform:** Module-ready flat, google/google-beta ~>6.0, resources as data sources

# ═══════════════════════════════════════════════════════════════
# PHASE ROADMAP (actual state)
# ═══════════════════════════════════════════════════════════════

```
Phase 0: Foundation Decisions (ADRs 0001-0005)      ✓ COMPLETE
Phase 1: Workspace Bootstrap                         ✓ COMPLETE
Phase 2: Backend API Foundation (ADRs 0006-0008)    ✓ COMPLETE
Phase 3: Booking Engine (ADRs 0009-0011)            ✓ COMPLETE
Phase 4: Frontend Foundation (ADRs 0012-0013)       ✓ COMPLETE
Phase 5: Admin & Onboarding (ADRs 0014-0017)        ✓ COMPLETE
Phase 6: Keyless CI/CD via WIF (ADR-0018)           ✓ COMPLETE
Phase 7: Multi-workstream feature/infra (ADR-0019)  ← CURRENT
Phase 8: Production Readiness                         DEFERRED
Phase 9: AI Booking Agent                            DEFERRED
```

## Phase 0 — Foundation Decisions ✓ COMPLETE
Locked the five foundational ADRs: tech stack, database, build tooling, tenant isolation, cost baseline (ADRs 0001-0005).
Ref: `docs/reports/phase-0-engineering-report.pdf`

## Phase 1 — Workspace Bootstrap ✓ COMPLETE
GCP org/project bootstrap, Terraform state backend, zero-JSON-key WIF foundation, deny-all Firestore baseline.
Ref: `docs/reports/phase-1-engineering-report.pdf`

## Phase 2 — Backend API Foundation ✓ COMPLETE
FastAPI on `/api/v1` with request_id + custom error format; Firebase Auth + JWT custom claims via Admin SDK; repository pattern (handlers must not import `google.cloud.firestore`). ADRs 0006-0008.
Ref: `docs/reports/phase-2-engineering-report.pdf`

## Phase 3 — Booking Engine ✓ COMPLETE
Redis distributed lock for booking races; computed availability (no pre-materialized slots); immutable per-tenant audit log. ADRs 0009-0011.
Ref: `docs/reports/phase-3-engineering-report.pdf`

## Phase 4 — Frontend Foundation ✓ COMPLETE
React/Vite/TS/PWA on Firebase Hosting (supersedes the ADR-0001 Cloud Run + nginx frontend line); TanStack Query + pnpm and supporting libraries. ADRs 0012-0013.
Ref: `docs/reports/phase-4-engineering-report.pdf`

## Phase 5 — Admin & Onboarding ✓ COMPLETE
UserProvisioningService; 3-stage deletion (soft → hard → purge); JWT custom claims; invite-code user onboarding + tenant slug/branding shell. ADRs 0014-0017.
Ref: `docs/reports/phase-5-engineering-report.pdf`

## Phase 6 — Keyless CI/CD via WIF ✓ COMPLETE
Keyless Firebase Hosting deploy via REST API + SA impersonation; branch protection on main; `pr-gates.yml` + `deploy.yml`. ADR-0018.
Ref: `docs/reports/phase-6-engineering-report.pdf`

## Phase 7 — Multi-workstream feature/infra ← CURRENT (ADR-0019)
- **7.1 Notifications** (Resend + Cloud Tasks + OIDC worker) ✓ **COMPLETE** — live email verified from no-reply@mail.chandraailabs.com. Ref: `docs/reports/phase-7-engineering-report.pdf`
- **7.2 Self-service password reset** — PENDING (fold password-strength policy here)
- **7.3 Background-job provisioning** — PENDING
- **7.4 Retention purge** — PENDING
- **7.5 Custom domain + subdomains** — PENDING
- **7.6 Load Balancer + Cloud Armor** — PENDING

## Phase 8 — Production Readiness (DEFERRED)
Documented in the security charter but NOT shipped: Binary Auth, KMS signing in Cloud Build, pip-audit, CMEK (Firestore/Secret Manager/GCS), MFA for admins, pen testing, formal DPDP. See Security Posture for the shipped-vs-deferred reconciliation.

## Phase 9 — AI Booking Agent (DEFERRED)
Originally scoped as Phase 7; moved out. Natural-language text/voice interface, human-in-the-loop interrupt for side-effectful operations, conversation memory (future).

# ═══════════════════════════════════════════════════════════════
# ADR ROSTER (0001–0019)
# ═══════════════════════════════════════════════════════════════

- **ADR-0001:** Tech Stack (annotated — frontend Cloud Run + nginx line superseded by ADR-0012)
- **ADR-0002:** Database — Firestore Native + Memorystore Redis
- **ADR-0003:** Build Tooling — Makefile + bash scripts
- **ADR-0004:** Tenant Isolation — 5-layer defense-in-depth
- **ADR-0005:** Cost Baseline — DEV ≤₹5K/mo, PROD ≤₹2K/tenant/mo
- **ADR-0006:** API design — FastAPI, /api/v1, request_id, error format
- **ADR-0007:** Auth — Firebase Auth + JWT custom claims via Admin SDK
- **ADR-0008:** Repository pattern — handlers must not import `google.cloud.firestore` directly
- **ADR-0009:** Redis distributed lock for booking races
- **ADR-0010:** Computed availability (no pre-materialized slots)
- **ADR-0011:** Audit log (immutable, per-tenant)
- **ADR-0012:** Frontend architecture (React/Vite/TS/PWA, Firebase Hosting)
- **ADR-0013:** Frontend libraries (TanStack Query, pnpm, etc.)
- **ADR-0014:** User onboarding model (invite codes, household linkage)
- **ADR-0015:** Tenant onboarding (slug, branding shell)
- **ADR-0016:** UserProvisioningService design
- **ADR-0017:** 3-stage deletion (soft → hard → purge)
- **ADR-0018:** CI/CD security model — keyless direct WIF
- **ADR-0019:** Notification architecture — Resend + Cloud Tasks + OIDC worker

# ═══════════════════════════════════════════════════════════════
# OPEN KNOWN ISSUES / DEFERRED ITEMS
# ═══════════════════════════════════════════════════════════════

- **Deactivate-user button not working** (tenant admin UI) — Phase 7 follow-up; last open functional bug.
- **Admin CRUD for platform_admin** (scope: tenants + tenant-admins only, not a god-account) — designed, ADR pending, not built.
- **Pricing UI per sport facility** (tenant_admin) — Phase 8 feature; ADR needed (data model: facility-doc vs policy vs time-rule); ties to billing ledger.
- **Password policy / strength validation** (length, complexity, common-password blocklist) — fold into Phase 7.2 self-service reset; both client-side UX and server-side authoritative; ADR-worthy.
- **Copyright headers in source files** — small housekeeping PR, mechanically backfillable (.py/.ts/.tsx/.tf/.sh): "Copyright (c) 2026 Chandra AI Labs. All rights reserved."
- **storage.admin → bucket-scoped tightening** on WIF principalSet — Phase 9 hardening.
- **Docs-only PRs require `--admin` merge ("Fix A")** — small pr-gates workflow tweak so they don't block.
- **Node 20 → 24 action bump** in workflows — non-blocking deprecation.
- **ServiceWorker stale-bundle on PWA after deploy** — verify in incognito or via Clear Site Data.

# ═══════════════════════════════════════════════════════════════
# NON-NEGOTIABLES
# ═══════════════════════════════════════════════════════════════

- Zero manual cloud provisioning (everything scripted)
- Zero credential exposure (Secret Manager or ADC)
- Minimum 80% test coverage for merge eligibility
- ShellCheck on all bash scripts
- Discussion-first for all tech decisions (ADRs before code)
- Three environments: DEV (active), TEST (on-demand), PROD (later)
- Co-Authored-By: Claude Sonnet 4.6 trailer in commits (keeping)
