# SlotSense — Project Requirements (v3.0)
#
# Version: 3.0
# Date: 28 June 2026
# This document defines WHAT we build.
# Pair with ThreeAgent_Engineering_Protocol_v3.md which defines HOW.
#
# ── CHANGELOG ─────────────────────────────────────────────────
# v3.0 (2026-06-28):
#   - Product renamed: SportSlotReservation → SlotSense
#     (repo URL retained at github.com/chandranakkalakunta/sport-slot-reservation
#     for stability)
#   - Phase 9 (AI Booking Agent) COMPLETE: agent live, 16 slices,
#     7 ADRs (0021-0027), comprehensive retrospective in
#     docs/retrospectives/phase-9.md
#   - Phase 7 audit applied: subdomain routing promoted to Phase
#     8.1; provisioning background job officially DESCOPED;
#     7.4 retention purge and 7.6 Load Balancer + Cloud Armor
#     reclassified (see Phase Roadmap)
#   - New roadmap sequencing locked: Phase 10 (UI redesign) →
#     Phase 11 (test suites) → Phase 12 (polish) → Phase 8
#     (production hardening + standup). Phase 8 deliberately
#     sequenced after polish phases for portfolio leverage; trial-
#     credits deadline accepted as Coordinator's funded constraint
#   - ADRs 0020-0027 added to roster
#   - Operational state refreshed to reflect Phase 9 reality
#     (Vertex AI Gemini 1.5 Pro, pending action store on Redis,
#     agent live at /assistant)
# v2.0 (2026-06-20): Mid-Phase-7 snapshot; pre-Phase-9.
# ──────────────────────────────────────────────────────────────

# ═══════════════════════════════════════════════════════════════
# PROJECT IDENTITY
# ═══════════════════════════════════════════════════════════════

- **Product:** SlotSense (formerly SportSlotReservation; renamed during Phase 9, slice 6.3)
- **Purpose:** Multi-tenant SaaS for Indian residential community sports facility booking, with an AI booking assistant residents talk to in natural language
- **Brand:** Chandra AI Labs (chandraailabs.com)
- **Repo:** github.com/chandranakkalakunta/sport-slot-reservation (public; repo URL retained for stability through the product rename)
- **Local:** ~/Documents/Learning/Projects/sport-slot-reservation
- **Copyright:** Chandra AI Labs (chandraailabs.com)
- **Commit email:** chandra.n@chandraailabs.com
- **Admin email:** admin@chandraailabs.com (GCP org admin — locked away for emergencies)

# ═══════════════════════════════════════════════════════════════
# CURRENT OPERATIONAL STATE (live snapshot)
# ═══════════════════════════════════════════════════════════════

> Live infrastructure snapshot as of 2026-06-28. This reflects the running DEV
> environment, not aspirational scope. Tenant slugs are runtime data — query the
> admin UI; they are deliberately not listed here.

- **Current phase:** Phase 9 COMPLETE; Phase 10 (UI redesign + PWA mobile validation) NEXT
- **Backend:** Cloud Run `sport-slot-api`, asia-south1 — https://sport-slot-api-yw2l7pv63a-el.a.run.app
- **Frontend:** Firebase Hosting `sport-slot-dev.web.app` (static PWA; ADR-0012 supersedes the ADR-0001 frontend line)
- **AI Agent:** Live at `/assistant` route; Vertex AI Gemini 1.5 Pro for intent extraction + function calling; output classifier for hallucination detection
- **Database:** Firestore Native Mode (default DB), asia-south1, deny-all rules
- **Cache / locks / pending actions:** Memorystore Redis `sport-slot-redis`, 10.123.55.171:6379, READY (extended in Phase 9 to host the pending action store with 5-min TTL semantics)
- **Email:** Resend, verified domain `mail.chandraailabs.com` (SPF + DKIM + feedback MX on Namecheap); async via Cloud Tasks queue `notifications`
- **Cloud Tasks:** queue `notifications` (asia-south1, max_attempts=5, 5 dispatches/sec)
- **Service Accounts (5):** sa-cloud-run, sa-firebase-admin, sa-cloud-build, sa-monitoring, sa-tasks-invoker
- **Secrets (Secret Manager):** redis-auth, resend-api-key (version 4 enabled, prior versions disabled)
- **WIF:** `github-actions-pool` — principalSet holds IAM **directly** (no deploy-SA, per ADR-0018)
- **Branch protection:** main protected; requires PR + backend-gates + frontend-gates checks; strict=true; enforce_admins=false
- **GCP project:** sport-slot-dev (number 707808711911), region asia-south1; **trial credits expire 2026-09-05** (Coordinator has elected to fund credits beyond expiry if needed; product quality is the priority over the timeline)
- **Test coverage:** Backend 91.12% / 364 tests (gate raised 80% → 90% during Phase 9); Frontend 107 tests
- **ADRs:** 27 total (0001–0027); 7 new in Phase 9 documenting agent safety architecture
- **Retrospectives:** phase-2.md, phase-3.md, phase-4.md, phase-5.md, phase-6.md, phase-9.md (phase-7 deferred until 7.x sub-phases close or descope formally; phase-8 will be written after Phase 8 ships)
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

> **Note:** Production subdomain routing (wildcard LB + cert) is now scoped
> as Phase 8.1 (promoted from Phase 7 audit). Dev currently uses path-based
> tenant identification with subdomain detection working only in production.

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
- `max_slots_per_user_per_sport_per_day` (integer, default 1) — enforced at both propose-time (agent + UI) AND execute-time (Firestore transaction); per-sport semantics verified in Phase 9 slice 6.6
- `booking_horizon_days` (days in advance, default 1)
- `booking_window_open_time` (e.g., 20:00 IST)
- `cancellation_buffer_hours` (hours before slot, default 2)
- `max_sub_profiles_per_household` (cap, default 5)
- `allow_tenant_profile_bookings` (boolean for renter parity)
- `dynamic_pricing_enabled` (boolean for peak/off-peak)
- `billing_cycle_type` (MONTHLY_POSTPAID | BIWEEKLY | PREPAID)
- `billing_cycle_anchor_day` (day of month/week)
- `active_notification_gateways` (WhatsApp, SMS, Email) — currently Email only via Resend; WhatsApp + SMS in backlog
- Dynamic slot durations per facility (not fixed 60 minutes)

# ═══════════════════════════════════════════════════════════════
# CORE WORKFLOWS
# ═══════════════════════════════════════════════════════════════

## User Provisioning
- CSV/API bulk upload by society management
- Self-service resident registration via invite codes
- Invite code format: TENANT-FLATID-RANDOM6 (single-use, 7-day expiry)
- Synchronous (background-job version officially descoped from Phase 7 audit)

## Facility Grid Management
- Dynamic facilities (Badminton Court 1, Tennis Court 2, etc.)
- Custom slot increments per facility
- Profile-based operations

## Booking Engine
- Flash-traffic at booking window open (20:00 IST)
- Redis distributed lock prevents double-booking
- Per-user and per-household quotas prevent slot hoarding
- Per-sport quota enforcement at execute time (Firestore transaction with per-sport counting; ADR not warranted — see protocol §7.5 — bug fix narrative in phase-9 retrospective)
- Idempotent booking creation

## AI Booking Agent (Phase 9, COMPLETE)
- Vertex AI Gemini 1.5 Pro for intent extraction via function calling
- 5 tools exposed: check_availability, book, cancel, list_my_bookings, get_my_preferences
- **Propose-confirm-execute gate** for all mutations (ADR-0023): LLM never directly mutates state; Redis-backed pending action with 5-min TTL holds the proposal; user confirms; execute consumes the pending action
- **Output classifier** for hallucination detection (ADR-0024): second Vertex call validates entity references in NL replies exist for the current tenant; fail-closed
- **Deterministic Python guards** for what LLMs do unreliably (ADR-0026): temporal reasoning (AM/PM correction), quota counting (per-sport), disambiguation matching
- **Stateful cancel disambiguation** (ADR-0027): the pending action store extended with a new action type; conservative substring matching on date+start routes selection to the cancel propose flow
- Live at `/assistant` route on the React PWA; chat thread persisted per-tab via sessionStorage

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
- Email via Resend (live; verified domain `mail.chandraailabs.com`)
- Event-driven: booking confirmation, cancellation, password reset
- WhatsApp + SMS deferred — not currently scoped to any phase; will be added if/when product usage warrants

# ═══════════════════════════════════════════════════════════════
# TECHNOLOGY STACK (per Phase 0 ADRs)
# ═══════════════════════════════════════════════════════════════

## ADR-0001: Tech Stack
- Backend: Python 3.12 + FastAPI
- Frontend: React 18 + Vite + TypeScript + PWA
- Containerization: Multi-stage Dockerfile on Cloud Run (backend only)
- Python packages: uv
- Node packages: pnpm
- Architecture: Stateless services (mandatory)
- Mobile: PWA first; Phase 10 includes mobile-device PWA validation

> **Annotation (superseded):** The frontend deployment lines above (Cloud Run + nginx
> containerised frontend) are **superseded by ADR-0012**. The frontend ships as a static
> React/Vite/TS PWA on **Firebase Hosting**, not on Cloud Run. The Cloud Run containerisation
> guidance applies to the backend service only.

## ADR-0002: Database
- Cloud Firestore Native Mode (logical tenant isolation)
- Cloud Memorystore Redis (distributed locks, caching, pending action store for the agent)
- Per-country deployments for data sovereignty
- BigQuery federation for cross-country reporting (future)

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
- Subdomain identification with wildcard DNS (production; Phase 8.1)

## ADR-0005: Cost Baseline
- DEV ≤₹5,000/month
- PROD target ≤₹2,000/tenant/month (projected ~₹195 at 200 tenants)
- 4-tier alert thresholds (50/75/100/120%)
- Hard limits at 100%, auto-shutdown at 120%

## ADR-0021/0022 (Phase 9 charter): AI Booking Agent
- Function calling architecture; 5 tools; two-turn pattern; tenant-scoped throughout
- Output classifier for fail-closed safety on natural-language replies

# ═══════════════════════════════════════════════════════════════
# SECURITY POSTURE
# ═══════════════════════════════════════════════════════════════

## Investment Level: Level 3+ (match HR RAG; L4 controls planned in Phase 8 charter)

### Security Maturity Ladder
- **L1 — Basic:** Auth present, secrets out of source, HTTPS. Largely reactive.
- **L2 — Managed:** Centralised secrets, least-privilege SAs, basic CI checks, structured logging.
- **L3 — Engineered:** Defense-in-depth across layers, zero static credentials (WIF + impersonation), fail-closed defaults, privacy-by-design, automated security gates in CI/CD.
- **L4 — Hardened:** CMEK everywhere, Binary Authorization, signed builds, MFA-enforced admins, VPC-SC, periodic pen testing, formal compliance audits.

**"Level 3+" = fully at L3 today, with selected L4 controls (Binary Auth, KMS-signed builds, CMEK, MFA) documented in the Phase 8 security charter but NOT yet shipped.**

## Principles
1. **Defense-in-Depth** — tenant isolation runs across 5 layers: Firestore rules + repository pattern + auth middleware + cross-tenant tests + CI gates (ADR-0004). Extended in Phase 9 to safety-critical checks (propose-time + execute-time quota verification).
2. **Least Privilege** — `sa-tasks-invoker` holds only `run.invoker` on `sport-slot-api`. IAM grants are *discovered* rather than pre-granted (see protocol §4.11).
3. **Secure by Default** — Firestore deny-all baseline; CI gates fail closed.
4. **Zero Static Credentials** — ADC locally, WIF in CI/CD, SA impersonation for OAuth2 REST (Firebase Hosting deploy). No JSON keys.
5. **Privacy by Design** — SHA-256 hashed analytics IDs; no PII in logs.
6. **Fail Closed** — the OIDC verifier raises 401/403 on any verification exception; the agent's output classifier rejects on hallucination detection.
7. **Verify, Don't Trust** — the Coordinator validates independently; architecture tests forbid raw Firestore access in handlers.

## Security Controls — shipped vs deferred

**Shipped (operational, L3):**
- Zero JSON keys; WIF for CI/CD; deny-all Firestore baseline (Phase 1 / Phase 6)
- Security headers, CORS, rate limiting, PII redaction (Phase 2)
- Booking quotas + anti-abuse patterns (Phase 3)
- OIDC-verified Cloud Tasks worker; least-privilege `sa-tasks-invoker` (Phase 7.1)
- Automated CI gates — static analysis blocks raw Firestore queries
- Agent safety architecture: propose-confirm-execute gate, output classifier, pending action TTL semantics (Phase 9; ADRs 0023-0027)

**Pending in Phase 8 (production hardening):**
- Subdomain routing + wildcard LB (Phase 8.1, promoted from Phase 7)
- Production environment standup (new GCP project, Terraform workspace)
- CMEK (Firestore / Secret Manager / GCS)
- VPC service controls
- MFA enforcement for admins
- Binary Authorization
- KMS signing in Cloud Build
- pip-audit / dependency scanning in CI
- Penetration testing
- Formal DPDP compliance review

## Compliance: DPDP Act (India)
- Data stored in India (asia-south1) for Indian residents
- No PII in analytics (SHA-256 hashed IDs only)
- Right to deletion and export
- Breach notification within 72 hours
- Formal DPDP review is deferred to Phase 8

# ═══════════════════════════════════════════════════════════════
# GCP INFRASTRUCTURE (current state)
# ═══════════════════════════════════════════════════════════════

- **Org:** chandraailabs.com (ID: 833112493322)
- **Project:** sport-slot-dev (Number: 707808711911)
- **Billing:** 014A8C-586310-DE4575 (free trial, ₹28,710 credits; trial credits expire 2026-09-05; Coordinator will fund beyond expiry if needed)
- **Region:** asia-south1 (Mumbai)
- **State bucket:** gs://sport-slot-dev-tfstate (versioned)
- **APIs:** 18+ enabled (core + operational + Vertex AI)
- **Service Accounts (5):** sa-cloud-run, sa-firebase-admin, sa-cloud-build, sa-monitoring, sa-tasks-invoker
- **Secrets (Secret Manager):** redis-auth, resend-api-key (version 4 enabled, prior versions disabled)
- **Cache / locks / pending actions:** Memorystore Redis `sport-slot-redis`, 10.123.55.171:6379, READY
- **Cloud Tasks:** queue `notifications` (asia-south1, max_attempts=5, 5 dispatches/sec)
- **AI:** Vertex AI Gemini 1.5 Pro enabled in project; called from backend via SA-attached identity
- **WIF:** `github-actions-pool` — principalSet **holds IAM directly** (per ADR-0018)
  - Project-level roles: run.admin, artifactregistry.writer, cloudbuild.builds.editor, storage.admin (broad; Phase 8 tightens to bucket-scoped on Cloud Build staging), firebasehosting.admin, redis.viewer, serviceusage.serviceUsageConsumer
  - SA-scoped roles: serviceAccountUser on sa-cloud-run + sa-cloud-build; serviceAccountTokenCreator on sa-firebase-admin
- **Firebase:** Enabled, Web App, Email+Google auth providers; Hosting live at sport-slot-dev.web.app
- **Firestore:** Native Mode, asia-south1, deny-all rules
- **Auth:** ADC pattern (org policy blocks JSON key creation)
- **Terraform:** Module-ready flat, google/google-beta ~>6.0, resources as data sources

# ═══════════════════════════════════════════════════════════════
# PHASE ROADMAP (actual state, sequenced)
# ═══════════════════════════════════════════════════════════════

```
Phase 0:  Foundation Decisions (ADRs 0001-0005)             ✓ COMPLETE
Phase 1:  Workspace Bootstrap                                ✓ COMPLETE
Phase 2:  Backend API Foundation (ADRs 0006-0008)            ✓ COMPLETE
Phase 3:  Booking Engine (ADRs 0009-0011)                    ✓ COMPLETE
Phase 4:  Frontend Foundation (ADRs 0012-0013)               ✓ COMPLETE
Phase 5:  Admin & Onboarding (ADRs 0014-0017)                ✓ COMPLETE
Phase 6:  Keyless CI/CD via WIF (ADR-0018)                   ✓ COMPLETE
Phase 7:  Multi-workstream feature/infra (ADR-0019)          ◐ PARTIAL
            7.1 Notifications (email)                        ✓ COMPLETE
            7.2 Self-service password reset                  ✓ COMPLETE
            7.3 Background-job provisioning                  ✗ DESCOPED
            7.4 Retention purge                              — DEFERRED
            7.5 Custom domain + subdomains                   → Promoted to 8.1
            7.6 Load Balancer + Cloud Armor                  → Folded into 8.1
Phase 9:  AI Booking Agent (ADRs 0021-0027)                  ✓ COMPLETE
Phase 10: UI Redesign + PWA Mobile Validation                ← NEXT
Phase 11: Test Suites (E2E + performance + load)              PLANNED
Phase 12: Polish + Friday-list cleanup                        PLANNED
Phase 8:  Production Hardening + Production Standup            PLANNED
```

**Sequencing notes:**

- Phases 8 and 9 are intentionally out of numerical order. Phase 9 (the AI
  agent) was prioritized over Phase 8 because the agent demonstrates more
  technical breadth and is more central to the SlotSense product story.
- Phase 10 is sequenced *before* Phase 8 (against trial-credit timeline
  pressure) because the UI redesign is the highest-leverage portfolio
  improvement. Coordinator has accepted funding credits beyond 2026-09-05
  if needed.
- Phase 8 is the deliberate culminating phase: production hardening +
  production environment standup. It now includes subdomain routing
  (8.1, promoted from Phase 7) because production deployment can't happen
  without it.

## Phase 0 — Foundation Decisions ✓ COMPLETE
Locked the five foundational ADRs: tech stack, database, build tooling, tenant isolation, cost baseline (ADRs 0001-0005).

## Phase 1 — Workspace Bootstrap ✓ COMPLETE
GCP org/project bootstrap, Terraform state backend, zero-JSON-key WIF foundation, deny-all Firestore baseline.

## Phase 2 — Backend API Foundation ✓ COMPLETE
FastAPI on `/api/v1` with request_id + custom error format; Firebase Auth + JWT custom claims via Admin SDK; repository pattern. ADRs 0006-0008.

## Phase 3 — Booking Engine ✓ COMPLETE
Redis distributed lock for booking races; computed availability (no pre-materialized slots); immutable per-tenant audit log. ADRs 0009-0011.

## Phase 4 — Frontend Foundation ✓ COMPLETE
React/Vite/TS/PWA on Firebase Hosting; TanStack Query + pnpm. ADRs 0012-0013.

## Phase 5 — Admin & Onboarding ✓ COMPLETE
UserProvisioningService; 3-stage deletion (soft → hard → purge); JWT custom claims; invite-code user onboarding + tenant slug/branding shell. ADRs 0014-0017.

## Phase 6 — Keyless CI/CD via WIF ✓ COMPLETE
Keyless Firebase Hosting deploy via REST API + SA impersonation; branch protection on main; `pr-gates.yml` + `deploy.yml`. ADR-0018. Retrospective: `docs/retrospectives/phase-6.md`.

## Phase 7 — Multi-workstream feature/infra ◐ PARTIAL (ADR-0019)
**Shipped:**
- **7.1 Notifications** (Resend + Cloud Tasks + OIDC worker) ✓ COMPLETE — live email from no-reply@mail.chandraailabs.com
- **7.2 Self-service password reset** (with password strength policy) ✓ COMPLETE — ADR-0020

**Audit verdict (2026-06-28):**
- **7.3 Background-job provisioning** — DESCOPED. Synchronous provisioning works for current and projected near-term scale. Not deferred (deferral implies eventual revisit); officially removed from scope. If usage data ever indicates need, becomes new phase work.
- **7.4 Retention purge** — DEFERRED until data accumulation warrants. No tenant has accumulated enough data to need this; production GCP project (Phase 8) will trigger reconsideration.
- **7.5 Custom domain + subdomains** — Promoted to Phase 8.1 (production blocker; can't onboard real tenants without per-tenant subdomain access)
- **7.6 Load Balancer + Cloud Armor** — Folded into Phase 8.1 (subdomain routing requires the LB; Cloud Armor configured alongside it)

Phase 7 retrospective: deferred until 7.x fully closes (either by shipping the remaining sub-phases as part of Phase 8.1, or by formal descope decision).

## Phase 9 — AI Booking Agent ✓ COMPLETE (ADRs 0021-0027)
16 slices across 19 PRs (#22-#40); 7 ADRs documenting the agent's safety architecture; 7 live-testing rounds (slices 6.1-6.7) discovering and fixing real-world bugs that hermetic tests missed; agent live at `/assistant`.

Retrospective: `docs/retrospectives/phase-9.md` (751 lines, comprehensive).

Key shipped capabilities:
- Function calling (5 tools) via Vertex AI Gemini 1.5 Pro
- Propose-confirm-execute gate for all mutations (ADR-0023)
- Output classifier for hallucination detection (ADR-0024)
- Pending action store on Redis with 5-min TTL + secondary pointer key (ADR-0025)
- Deterministic Python guards for temporal/exact/edge-case logic (ADR-0026)
- Stateful cancel disambiguation (ADR-0027)
- Chat UI with proposal cards, suggested-prompt chips, per-tab session persistence

## Phase 10 — UI Redesign + PWA Mobile Validation ← NEXT
Polish the visual design from functional-but-plain to portfolio-quality. Decisions to make at session open:
- Design direction (colors, typography, spacing, mood, reference inspirations)
- Component library posture (adopt shadcn/ui? fork? build from Radix?)
- Sub-phase sequencing (design direction → component foundation → page-by-page reimplementation → mobile validation → branding polish → accessibility audit)
- Estimated timeline (6-8 weeks for full design-first redesign)

**Strategist note:** Coordinator has zero position on UI design and explicitly delegated design taste to the Strategist. Make confident calls. Don't ask Coordinator to pick between visual options they can't evaluate. Explain reasoning and proceed.

PWA mobile validation is part of Phase 10 (1-2 days testing + fixes for issues that surface).

## Phase 11 — Test Suites (E2E + performance + load) — PLANNED
Expand from hermetic-only testing to production-grade test coverage:
- E2E browser tests (Playwright) for critical flows: book via UI, cancel via agent, multi-tenant routing, tenant-admin flows
- Performance tests: agent latency, booking transaction times, page load
- Load tests: flash-traffic at 20:00 IST booking-window-open

Estimated 1-2 weeks.

## Phase 12 — Polish + Friday-list cleanup — PLANNED
The accumulated polish backlog from Phase 9 live testing and beyond:
- ↑ arrow command history in chat
- /clear chat button
- Tappable disambiguation buttons (replaces text-based date+time matching)
- 24-hour → 12-hour in agent NL replies
- "Cancellation closed" → softer text
- Tennis Court -1 trailing-space facility name (Firestore console edit)
- Various phrasing improvements

Estimated 2-3 days.

## Phase 8 — Production Hardening + Production Standup — PLANNED (CULMINATING)
**Now scoped as the path from dev to production.**

Sub-phases:
- **8.1** Subdomain routing + wildcard LB + Cloud Armor (promoted from Phase 7)
- **8.2** Production environment standup (new GCP project, Terraform workspace, billing, DNS)
- **8.3** CMEK (Firestore / Secret Manager / GCS)
- **8.4** VPC service controls
- **8.5** MFA enforcement for admins (Binary Auth, KMS signing)
- **8.6** Penetration testing
- **8.7** DPDP Act formalization

Estimated 4-6 weeks given the standup-plus-hardening scope.

# ═══════════════════════════════════════════════════════════════
# ADR ROSTER (0001–0027)
# ═══════════════════════════════════════════════════════════════

**Foundation (Phase 0):**
- **ADR-0001:** Tech Stack (frontend Cloud Run + nginx line superseded by ADR-0012)
- **ADR-0002:** Database — Firestore Native + Memorystore Redis
- **ADR-0003:** Build Tooling — Makefile + bash scripts
- **ADR-0004:** Tenant Isolation — 5-layer defense-in-depth
- **ADR-0005:** Cost Baseline — DEV ≤₹5K/mo, PROD ≤₹2K/tenant/mo

**Backend (Phase 2):**
- **ADR-0006:** API design — FastAPI, /api/v1, request_id, error format
- **ADR-0007:** Auth — Firebase Auth + JWT custom claims via Admin SDK
- **ADR-0008:** Repository pattern — handlers must not import `google.cloud.firestore` directly

**Booking Core (Phase 3):**
- **ADR-0009:** Redis distributed lock for booking races
- **ADR-0010:** Computed availability (no pre-materialized slots)
- **ADR-0011:** Audit log (immutable, per-tenant)

**Frontend (Phase 4):**
- **ADR-0012:** Frontend architecture (React/Vite/TS/PWA, Firebase Hosting)
- **ADR-0013:** Frontend libraries (TanStack Query, pnpm, etc.)

**Admin & Onboarding (Phase 5):**
- **ADR-0014:** User onboarding model (invite codes, household linkage)
- **ADR-0015:** Tenant onboarding (slug, branding shell)
- **ADR-0016:** UserProvisioningService design
- **ADR-0017:** 3-stage deletion (soft → hard → purge)

**CI/CD & Notifications (Phase 6, 7):**
- **ADR-0018:** CI/CD security model — keyless direct WIF
- **ADR-0019:** Notification architecture — Resend + Cloud Tasks + OIDC worker
- **ADR-0020:** Password policy + self-service password reset

**AI Booking Agent (Phase 9):**
- **ADR-0021:** AI Booking Agent Architecture (function calling, two-turn pattern, tenant scoping)
- **ADR-0022:** AI Booking Agent Guardrails (output classifier, fail-closed semantics)
- **ADR-0023:** Propose-Confirm-Execute Gate — the foundational safety property
- **ADR-0024:** Output Guard for LLM Hallucination Detection
- **ADR-0025:** Pending Action Store (Redis-backed, single-use, secondary pointer key)
- **ADR-0026:** Deterministic Python Guards over LLM Judgment
- **ADR-0027:** Stateful Cancel Disambiguation

# ═══════════════════════════════════════════════════════════════
# OPEN KNOWN ISSUES / DEFERRED ITEMS
# ═══════════════════════════════════════════════════════════════

**Phase 10 candidates (UX polish, will be reconsidered during UI redesign):**
- ↑ arrow command history in chat (~40 lines, MessageInput.tsx)
- /clear chat button (~10 lines)
- Tappable disambiguation buttons (~60-80 lines)
- 24-hour → 12-hour in agent NL replies (LLM prompt change)
- "Cancellation closed" → softer text
- AM/PM clarification turn for 5-8 AM bookings
- MyBookings "Show past bookings" toggle
- ServiceWorker stale-bundle on PWA after deploy (verify in incognito or via Clear Site Data)

**Phase 8 hardening:**
- storage.admin → bucket-scoped tightening on WIF principalSet
- Production environment Terraform workspace
- Tenant subdomain routing + wildcard LB + cert

**Cross-cutting:**
- Copyright headers in source files — small housekeeping PR (~1 hour); mechanically backfillable; convention: SPDX short form `// SPDX-License-Identifier: MIT` in source files plus root LICENSE
- Three-Agent Protocol v2→v3 update absorbing Phase 6 + Phase 9 lessons — COMPLETE as of 2026-06-28 (this session)
- Node 20 → 24 action bump in workflows (non-blocking deprecation)
- AuthContext fast-refresh lint warning (cosmetic)

**Functional bugs / Phase 12 candidates:**
- Deactivate-user button not working (tenant admin UI) — last open functional bug
- Tennis Court -1 trailing-space facility name (Firestore console edit; one-shot fix)
- Four `# noqa: F401` test-patch-compat imports (1a/2a/3a routers)
- Firestore positional-arg UserWarnings cleanup
- `assistant-btn-dismiss:hover` hardcoded rgba → CSS var

**ADR backlog (decisions pending, not yet documented):**
- Admin CRUD for platform_admin (scope: tenants + tenant-admins only, not a god-account) — designed, ADR pending, not built
- Pricing UI per sport facility (tenant_admin) — Phase 8+ feature; ADR needed (data model: facility-doc vs policy vs time-rule)
- Docs-only PRs require `--admin` merge ("Fix A") — small pr-gates workflow tweak so they don't block

# ═══════════════════════════════════════════════════════════════
# NON-NEGOTIABLES
# ═══════════════════════════════════════════════════════════════

- Zero manual cloud provisioning (everything scripted)
- Zero credential exposure (Secret Manager or ADC)
- Minimum 90% backend test coverage for merge eligibility (raised from 80% during Phase 9; current 91.12%)
- Minimum 80% frontend test coverage; 107 tests currently
- ShellCheck on all bash scripts
- Discussion-first for all tech decisions (ADRs before code; with the discipline of §7.5 from the protocol — not every implementation refinement is an ADR)
- Three environments: DEV (active), TEST (on-demand), PROD (Phase 8)
- Co-Authored-By: Claude Opus 4.7 trailer in commits (updated from Sonnet 4.6; current Strategist is Opus 4.7)
