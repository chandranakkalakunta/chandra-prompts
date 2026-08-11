# SportSlotReservation — Project Requirements
#
# This document defines WHAT we build.
# Pair with ThreeAgent_Engineering_Protocol_v1.md which defines HOW.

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

## AI Booking Agent (Phase 7)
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

## Investment Level: Level 3+ (Match HR RAG + Cloud Armor/WAF)

## Principles
1. Defense-in-Depth — multiple overlapping layers
2. Least Privilege — minimum permissions, grow per phase
3. Secure by Default — deny-all baseline, auth required
4. Zero Static Credentials — ADC + WIF, no JSON keys
5. Privacy by Design — no PII in logs, SHA-256 analytics
6. Fail Closed — deny on failure, not allow
7. Verify, Don't Trust — check every operation

## Per-Phase Security Controls
- Phase 1 (done): Zero JSON keys, 4 SAs, WIF, deny-all Firestore
- Phase 2: Security headers, CORS, rate limiting, PII redaction
- Phase 3: Booking quotas, anti-abuse patterns
- Phase 5: Binary Auth, KMS signing, Bandit, pip-audit, scanning
- Phase 7: Cloud Armor + WAF
- Phase 8: CMEK, VPC, MFA for admins, pen testing, DPDP formalization

## Compliance: DPDP Act (India)
- Data stored in India (asia-south1) for Indian residents
- No PII in analytics (SHA-256 hashed IDs only)
- Right to deletion and export
- Breach notification within 72 hours

# ═══════════════════════════════════════════════════════════════
# GCP INFRASTRUCTURE (current state)
# ═══════════════════════════════════════════════════════════════

- **Org:** chandraailabs.com (ID: 833112493322)
- **Project:** sport-slot-dev (Number: 707808711911)
- **Billing:** 014A8C-586310-DE4575 (free trial, ₹28,710 credits)
- **Region:** asia-south1 (Mumbai)
- **State bucket:** gs://sport-slot-dev-tfstate (versioned)
- **APIs:** 18 enabled (core + operational)
- **Service Accounts:** sa-cloud-run, sa-firebase-admin, sa-cloud-build, sa-monitoring
- **WIF:** github-actions-pool (main branch only → sa-cloud-build)
- **Firebase:** Enabled, Web App, Email+Google auth providers
- **Firestore:** Native Mode, asia-south1, deny-all rules
- **Auth:** ADC pattern (org policy blocks JSON key creation)
- **Terraform:** Module-ready flat, google/google-beta ~>6.0, resources as data sources

# ═══════════════════════════════════════════════════════════════
# PHASE ROADMAP
# ═══════════════════════════════════════════════════════════════

```
Phase 0: Foundation Decisions (ADRs)                    ✓ COMPLETE
Phase 1: Workspace Bootstrap                            ✓ COMPLETE
Phase 2: Backend API Foundation                         ← CURRENT
Phase 3: Booking Engine
Phase 4: Frontend Foundation
Phase 5: CI/CD Pipeline
Phase 6: Notifications
Phase 7: AI Booking Agent
Phase 8: Production Readiness
```

## Phase 2 Decisions Already Made
- API versioning: URL path (/api/v1/)
- Error format: Custom with request_id
- Auth flows: Email/Password + Google OAuth
- Roles (Phase 2): platform_admin, tenant_admin, resident, guest
- JWT custom claims: tenant_id, tenant_slug, role, household_id (via Admin SDK)
- Local dev: uvicorn for daily + Docker for container testing

## Phase 2 Proposed Sub-Phases
- 2.1: Commit security charter + write Phase 2 ADRs
- 2.2: FastAPI scaffold + auth middleware + TenantContext
- 2.3: Repository pattern + first domain model
- 2.4: Firestore Security Rules (tenant-aware)
- 2.5: First endpoint + unit tests
- 2.6: Dockerfile + Cloud Run deployment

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
