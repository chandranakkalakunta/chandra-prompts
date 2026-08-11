# SlotSense — Project Requirements (v4.3)
#
# Version: 4.3
# Date: 05 July 2026
# This document defines WHAT we build.
# Pair with ThreeAgent_Engineering_Protocol_v3.1.md which defines HOW.
#
# ── CHANGELOG ─────────────────────────────────────────────────
# v4.3 (2026-07-05):
#   - Phase 13/14 FLIPPED: Phase 13 is now Entity Lifecycle Management
#     (next), Phase 14 is now Data Lifecycle & Retention. Supersedes the
#     v4.0 C→A→B lock. Reason: a live Firestore check found only 12
#     booking documents — no volume pressure justifying retention-policy
#     work going first — while ADR-0017 already answers most of entity
#     lifecycle's hard questions and a known live bug (deactivate-user
#     button not working) makes it a bounded, concrete phase.
#   - ADR-0034 drafted (Proposed, pending Coordinator acceptance in the
#     actual repo): extends ADR-0017 with (a) facility lifecycle —
#     3-stage pattern adapted, no self-deactivation, cancel+notify on
#     INACTIVE, explicit agent/My-Bookings consistency requirement —
#     and (b) resident-initiated DPDP erasure via full delete (not
#     anonymization), with a thin no-PII audit stub retained for
#     operational accountability. Full ADR text delivered separately as
#     `0034-facility-lifecycle-and-dpdp-erasure.md`.
#   - Phase 15 (Commerce) now carries an explicit flagged obligation:
#     invoice records must NOT inherit the delete-on-erasure default —
#     Indian tax/accounting rules require statutory retention. Carve-out
#     confirmed acceptable by Coordinator; actual mechanism is Phase 15
#     scope.
#   - ADR-0017's roster entry corrected to its real title (`Deletion,
#     Retention & User/Tenant Lifecycle`) — v4.0-v4.2 carried a
#     paraphrased title inherited from an older draft.
#   - PR #2 (stale, 19-day-old Phase 6 closure branch) resolved: its
#     retrospective would have regressed main's current 517-line version
#     down to a stale 173-line one — NOT merged. Three genuinely-missing
#     pieces (runbook, an ADR-0018 cross-reference, and Appendix B of
#     engineering-learnings.md covering Phase 6 CI/CD lessons)
#     cherry-picked cleanly into PR #93. PR #2 closed without merging.
#
# v4.2 (2026-07-05):
#   - Phase 11 (test suites) and Phase 12 (polish) sequencing
#     CONFIRMED by Coordinator: deliberately deferred until the
#     functional backlog (Phases 13-15) is properly implemented,
#     not shipped-undocumented or descoped as the v4.1 flag
#     speculated. Moved to their confirmed position — after Phase
#     15, before Phase 16/17 — on the assumption that validating
#     and polishing the full feature set should precede hardening
#     and TEST/PROD replication; flagged inline in case the intent
#     was instead to run them after Phase 16.
#
# v4.1 (2026-07-05):
#   - ADR-0028 and ADR-0030 CONFIRMED (Coordinator provided source
#     listing): ADR-0028 = Frontend Design System and Theming
#     (Phase 10); ADR-0030 = Booking-Model v2 Weekly Schedule. This
#     resolves the v4.0 flag — Booking-Model v2 DOES have an ADR,
#     it was simply never assigned a phase number (still flagged).
#     ADR-0031/0032/0033 titles also confirmed and corrected below.
#   - Phase 16 (Hardening Finalization) ROI review completed with
#     Coordinator. Finalized scope:
#     • Binary Authorization + KMS-signed builds — CUT ENTIRELY.
#       Supply-chain build-attestation controls assume multiple
#       engineers or an untrusted build path; doesn't fit a
#       solo-dev, single-WIF-pipeline threat model.
#     • MFA enforcement for admins — KEPT, rescoped to Firebase
#       Auth built-in MFA (TOTP/phone) only, decoupled from the
#       Binary Auth/KMS items above.
#     • Penetration testing — KEPT, rescoped: OWASP ZAP (dynamic
#       scan) merged with dependency scanning below; Trivy no
#       longer tracked as a separate line item.
#     • pip-audit / dependency scanning in CI — KEPT, now the home
#       for both Python dependency CVEs and container scanning
#       (absorbs Trivy).
#     • DPDP Act formalization — SPLIT: a lightweight
#       self-assessment (data map, verify right-to-erasure works
#       end-to-end, breach-notification runbook, consent language
#       check) is now real Phase 16 work, done now — real resident
#       PII is already live in production. Formal lawyer-reviewed
#       compliance audit remains deferred, triggered only if/when
#       onboarding tenants that require it.
#     • storage.admin → bucket-scoped WIF tightening — KEPT
#       unchanged, cheap IAM-only fix.
#   - Realigned against the Phase 8 (Production Networking) handoff.
#     v3.0 predated Phase 10, Booking-Model v2, and Phase 8 entirely —
#     all three shipped and closed since v3.0 was written, none were
#     reflected in that document. This version brings requirements
#     current with actual shipped state.
#   - Phase 10 (UI Redesign + PWA) COMPLETE — Tailwind v4/shadcn/Radix
#     adoption, PWA installability, co-branding hierarchy (ADR-0029),
#     density standardization, accessibility audit, ~26 PRs.
#   - Booking-Model v2 COMPLETE (PRs #75-78) — multi-range per-day-of-
#     week weekly schedule replaces single open/close time.
#   - Phase 8 (formerly informally called "8b" — RENAMED, suffix
#     dropped: there was never a distinct "8a") — Production
#     Networking COMPLETE. Global External HTTPS LB, wildcard
#     subdomain routing via Certificate Manager, Cloud Armor
#     (PREVIEW MODE only), Cloud Run ingress restriction. PRs #80-92,
#     ADRs 0031-0033. Closure PR #92 merged (retrospective,
#     engineering report, CHANGELOG rollup).
#   - Old flat "Phase 8 (8.1-8.7)" production-hardening sub-phase
#     list from v3.0 RETIRED. Subdomain routing/LB/Cloud Armor
#     (was 8.1) shipped as Phase 8 above. CMEK (was 8.3) and VPC
#     Service Controls (was 8.4) DECIDED AGAINST for the current
#     solo-dev/no-compliance-mandate threat model (reasoned through,
#     not yet formally ADR'd — cheap to close). MFA/pentest/DPDP
#     (was 8.5-8.7) carried forward as open items, sequencing and
#     final scope TO BE FINALIZED with Coordinator (see Phase 16).
#   - NEW backlog identified, not previously scoped anywhere:
#     Phase 13 (Data Lifecycle & Retention), Phase 14 (Entity
#     Lifecycle Management), Phase 15 (Commerce — Pricing &
#     Invoicing). Sequencing locked as 13 → 14 → 15 per Coordinator
#     decision (design retention policy once, before A and B each
#     generate new categories of historical data needing one).
#   - TEST/PROD environment replication reconfirmed as the FINAL
#     milestone (Phase 17), not an earlier step — only begins once
#     the full feature backlog (13-15) is substantially done.
#   - Domain model updated: production tenant URL is now
#     `{tenant-slug}.slotsense.chandraailabs.com` (live), superseding
#     the placeholder `sportbook.chandraailabs.com` domain from v3.0.
#   - Platform-admin access model documented as CONFIRMED WORKING via
#     JWT role gating (not host/subdomain gating); known UX gap
#     (tenant branding leaks into platform-admin view) logged as an
#     open item, deferred alongside Phase 9 admin-CRUD scope.
#   - ADR roster extended to 0033; exact contents of ADR-0028 and
#     ADR-0030 NOT CONFIRMED in source documents — flagged for
#     Coordinator verification, see inline note in ADR Roster section.
#   - Repo rename (sport-slot-reservation → slot-sense) still pending,
#     still trivial, still deliberately not yet done — unchanged from
#     v3.0.
# v3.0 (2026-06-28): Product renamed SportSlotReservation → SlotSense;
#   Phase 9 (AI Booking Agent) COMPLETE; Phase 7 audit applied
#   (subdomain routing promoted to 8.1, provisioning job descoped);
#   roadmap sequencing locked Phase 10 → 11 → 12 → 8.
# v2.0 (2026-06-20): Mid-Phase-7 snapshot; pre-Phase-9.
# ──────────────────────────────────────────────────────────────

# ═══════════════════════════════════════════════════════════════
# PROJECT IDENTITY
# ═══════════════════════════════════════════════════════════════

- **Product:** SlotSense (formerly SportSlotReservation; renamed during Phase 9, slice 6.3)
- **Purpose:** Multi-tenant SaaS for Indian residential community sports facility booking, with an AI booking assistant residents talk to in natural language
- **Brand:** Chandra AI Labs (chandraailabs.com)
- **Repo:** github.com/chandranakkalakunta/sport-slot-reservation (public; rename to `slot-sense` still pending — trivial, do anytime; the GCP project ID `sport-slot-dev` cannot be renamed and is tracked as its own future migration, independent of the repo rename)
- **Local:** ~/Documents/Learning/Projects/sport-slot-reservation
- **Copyright:** Chandra AI Labs (chandraailabs.com)
- **Commit email:** chandra.n@chandraailabs.com
- **Admin email:** admin@chandraailabs.com (GCP org admin — locked away for emergencies)

# ═══════════════════════════════════════════════════════════════
# CURRENT OPERATIONAL STATE (live snapshot)
# ═══════════════════════════════════════════════════════════════

> Live infrastructure snapshot as of 2026-07-05. This reflects the running DEV
> environment, not aspirational scope. Tenant slugs are runtime data — query the
> admin UI; they are deliberately not listed here.

- **Current phase:** Phase 8 (Production Networking) COMPLETE and closed. New backlog (Phases 13-15) NEXT, starting with **Phase 13 (Entity Lifecycle Management)** — flipped ahead of Data Lifecycle per the 2026-07-05 sequencing revision (see Phase Roadmap); none of Phases 13/14/15 have been investigated or scoped into sub-phases yet, this is the actual starting point for the next working session.
- **Backend:** Cloud Run `sport-slot-api`, asia-south1 — https://sport-slot-api-yw2l7pv63a-el.a.run.app (direct URL retained for internal/ops use; production traffic now flows through the Load Balancer + subdomain routing below)
- **Frontend:** GCS backend bucket behind the Global External HTTPS Load Balancer, serving the production PWA at `*.slotsense.chandraailabs.com`. Firebase Hosting (`sport-slot-dev.web.app`) is RETAINED but no longer the production path — its `/api/**` rewrite is broken by design (see Phase 8 note below), DEV-only, no real tenant traffic on that path.
- **Production networking (Phase 8, NEW since v3.0):** Global External HTTPS LB with static IP `34.54.228.224`; wildcard TLS via Certificate Manager + DNS authorization (classic managed certs cannot issue wildcards); `*.slotsense.chandraailabs.com` A record live; Cloud Run serverless NEG + backend service (API) and GCS backend bucket (frontend) behind one URL map; CDN mode `USE_ORIGIN_HEADERS` (not the default `CACHE_ALL_STATIC`, which silently overrides `no-cache`); root-path `/` explicitly rewritten to `/index.html` via LB path rule (GCS has no implicit index-document behavior). Cloud Armor: two policies, `CLOUD_ARMOR` on the API backend and `CLOUD_ARMOR_EDGE` on the frontend bucket (edge type doesn't support WAF rule signatures — default-allow-only there), **both in PREVIEW MODE (log-only, nothing blocked yet)**.
- **Cloud Run ingress:** restricted to `internal-and-cloud-load-balancing` (Phase 8). **Accepted tradeoff:** this breaks Firebase Hosting's `/api/**` rewrite on `sport-slot-dev.web.app` — deliberate, DEV-only, no real tenant traffic on that path.
- **Platform admin access:** CONFIRMED WORKING from any tenant subdomain — gated by JWT role, not by host/subdomain (`admin_host` is a configured value, not enforced in code; Phase 9-scope admin-CRUD work, still deferred). Known open UX issue: platform-admin view still renders with the visiting tenant's own branding — functionally harmless, logged as an open item (see Open Items).
- **AI Agent:** Live at `/assistant` route; Vertex AI Gemini 1.5 Pro for intent extraction + function calling; output classifier for hallucination detection
- **Database:** Firestore Native Mode (default DB), asia-south1, deny-all rules
- **Booking model (Booking-Model v2, NEW since v3.0):** Multi-range per-day-of-week weekly schedule per facility, replacing the single open/close time. Sport name display sourced from `facility_catalog.name`, not the raw slug. Agent-side disambiguation strengthened at the prompt layer for bare sport names.
- **Cache / locks / pending actions:** Memorystore Redis `sport-slot-redis`, 10.123.55.171:6379, READY (extended in Phase 9 to host the pending action store with 5-min TTL semantics)
- **Email:** Resend, verified domain `mail.chandraailabs.com` (SPF + DKIM + feedback MX on Namecheap); async via Cloud Tasks queue `notifications`; sender links updated to the new `slotsense.chandraailabs.com` domain (ADR-0033)
- **Cloud Tasks:** queue `notifications` (asia-south1, max_attempts=5, 5 dispatches/sec)
- **Service Accounts (5):** sa-cloud-run, sa-firebase-admin, sa-cloud-build, sa-monitoring, sa-tasks-invoker
- **Secrets (Secret Manager):** redis-auth, resend-api-key (version 4 enabled, prior versions disabled)
- **WIF:** `github-actions-pool` — principalSet holds IAM **directly** (no deploy-SA, per ADR-0018)
- **Branch protection:** main protected; requires PR + backend-gates + frontend-gates checks; strict=true; enforce_admins=false
- **GCP project:** sport-slot-dev (number 707808711911), region asia-south1; trial credits expire 2026-09-05; Coordinator has elected to fund credits beyond expiry if needed — product quality over timeline
- **Design system (Phase 10, NEW since v3.0):** Tailwind v4 + shadcn/ui + Radix fully adopted; PWA installable with explicit fallback banner (`beforeinstallprompt` requires one); co-branding hierarchy formalized (ADR-0029); list/card density standardized (root cause of prior inconsistency: CSS grid `align-items: stretch`); accessibility audit complete.
- **Test coverage:** Backend 91.12%+ / 364+ tests (gate 90%); Frontend 107+ tests (gate 80%) — re-verify exact current counts at next session open, both design-system and networking work landed substantial PR volume since last measured
- **ADRs:** 33 total (0001–0033) — see ADR Roster section for coverage detail and flagged gaps
- **Retrospectives:** phase-2.md, phase-3.md, phase-4.md, phase-5.md, phase-6.md, phase-9.md, phase-8.md (Phase 8 retrospective written at closure, per PR #92). Phase 7 retrospective still deferred until 7.x sub-phases formally close (7.5/7.6 shipped as part of Phase 8; audit this at next opportunity — Phase 7 may now be closeable). Phase 10 retrospective status not confirmed in source documents — verify at session open.
- **Tenants currently provisioned:** query the admin UI (runtime data, not part of requirements); tenants observed live include Cybercity Oriyana, Rainbow Vistas Rock Garden, Chandlier IDL Road, Oakwood Residency, Honer Homes IDL Road, and others — this is operational, not a requirements commitment

# ═══════════════════════════════════════════════════════════════
# DOMAIN MODEL
# ═══════════════════════════════════════════════════════════════

## Multi-Tenant Hierarchy

- **Level 1: Platform Admin** — Global parameters, metrics, tenant onboarding
- **Level 2: Tenant** — Each housing community/society, isolated with custom rules
- **Level 3: Household/Family** — Tied to a physical flat number within a tenant
- **Level 4: Resident/User** — Individual profiles tied to a household

## Tenant Identification

- URL: `{tenant-slug}.slotsense.chandraailabs.com` — **LIVE in production as of Phase 8** (superseded the `sportbook.chandraailabs.com` placeholder domain referenced in v2.0/v3.0)
- Wildcard DNS via Global External HTTPS Load Balancer + Certificate Manager — zero DNS burden on tenants
- Platform admin assigns slugs during onboarding
- JWT is source of truth for tenant identity, URL is for UX
- Future migration to a dedicated `slotsense.in` domain planned but not purchased — expected to be DNS/cert-only when it happens, since tenant-resolution middleware reads `base_domain` as a config value, not a hardcoded string (confirmed via investigation in Phase 8)

## Per-Tenant Branding

Each tenant gets: logo, favicon, primary/secondary/background colors, font family,
footer text, contact email. Applied via CSS variables based on subdomain. Co-branding
hierarchy (Chandra AI Labs + tenant) formalized in Phase 10 (ADR-0029).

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
- **Weekly facility schedule (Booking-Model v2, NEW since v3.0):** multi-range per-day-of-week open/close windows per facility, replacing the single fixed open/close time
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
- **Weekly schedule per facility (Booking-Model v2):** multi-range per-day-of-week open/close windows, replacing the single open/close time from Phase 3-9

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
- Bare-sport-name disambiguation bug (Booking-Model v2 era) fixed at the prompt-engineering layer — different facility-resolution paths meant bare sport names failed; fix added sport to facility list text and strengthened disambiguation

## Pricing Engine
- Flat rates or time-based variations
- Peak hours (weekends/mornings) vs off-peak
- Configurable per tenant
- **Per-facility pricing configuration is NOT YET BUILT** — this is Phase 15 (Commerce) scope, see Phase Roadmap

## Post-Paid Billing Ledger
- Immutable transaction ledger per household
- Flat-grouped billing (not per-user)
- Automated statement generation
- No payment gateway initially (offline settlement)
- **Invoicing support is NOT YET BUILT** — depends on pricing existing first; this is Phase 15 (Commerce) scope. **Known design obligation flagged by ADR-0034:** invoices are financial records requiring statutory retention under Indian tax/accounting rules — they must NOT silently inherit the "delete completely on erasure" default from ADR-0034; Phase 15 needs an explicit carve-out (invoice records survive resident erasure, scrubbed of anything beyond what's legally required). Coordinator has confirmed retaining invoice data is acceptable.

## Notifications
- Email via Resend (live; verified domain `mail.chandraailabs.com`)
- Event-driven: booking confirmation, cancellation, password reset
- WhatsApp + SMS deferred — not currently scoped to any phase; will be added if/when product usage warrants

## Entity Lifecycle Management (NEW — not yet built, Phase 13 scope)
- Delete/deactivate flows for tenants, facilities, tenant admins, residents
- Edit/modify flows for the same
- **ADR-0034 (new) now governs the two hardest questions here:** facility lifecycle (3-stage pattern adapted — no self-deactivation clause, cancel + notify affected residents on INACTIVE, surface-consistency requirement across agent + My Bookings) and resident-initiated DPDP erasure (full delete, not anonymization — see below)
- ADR-0017 already answers the general case for users/tenants: delete vs. deactivate are not interchangeable — residents get deactivate (preserves booking history integrity) by default
- **DPDP erasure is the exception to "deactivate, don't delete":** on a verified resident erasure request, delete the actual personal/booking data completely (Coordinator decision, 2026-07-05) — general project philosophy is that data removed from the screen is removed from the system unless there's a specific complication. A thin audit stub (who/when/what-was-removed, no PII) survives the deletion for operational accountability.
- Known implementation-vs-design audit needed as part of this phase (not a precondition): the "deactivate-user button not working" bug suggests ADR-0017's design and its actual implementation have drifted

## Data Lifecycle Management (NEW — not yet built, Phase 14 scope)
- Handling of past/unused booking slots
- Overall assessment of Firestore data growth (should scale with active tenant/resident count, not run away independently) — **real numbers checked 2026-07-05: only 12 booking documents exist today**, so there is no volume urgency; this phase is "decide the policy now, build the mechanism when growth actually warrants it," not an emergency
- General cleanup/retention process so Firestore doesn't grow unbounded over time
- Real cost/performance concern for a booking system generating one document per slot per booking — storage cost itself is cheap, but query performance and read/write costs scale with uncontrolled growth
- Also owns the PURGED-stage retention window for facilities (deferred from ADR-0034's facility lifecycle decision)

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
- Mobile: PWA first; PWA installability + mobile validation shipped in Phase 10

> **Annotation (superseded):** The frontend deployment lines above (Cloud Run + nginx
> containerised frontend) are **superseded by ADR-0012**. The frontend ships as a static
> React/Vite/TS PWA on a **GCS backend bucket behind the Global External HTTPS Load
> Balancer** in production (Phase 8), and on Firebase Hosting for DEV/local convenience.
> The Cloud Run containerisation guidance applies to the backend service only.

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
- Subdomain identification with wildcard DNS — **LIVE in production (Phase 8)**, superseding the "planned" status from v3.0

## ADR-0005: Cost Baseline
- DEV ≤₹5,000/month
- PROD target ≤₹2,000/tenant/month (projected ~₹195 at 200 tenants)
- 4-tier alert thresholds (50/75/100/120%)
- Hard limits at 100%, auto-shutdown at 120%

## ADR-0021/0022 (Phase 9 charter): AI Booking Agent
- Function calling architecture; 5 tools; two-turn pattern; tenant-scoped throughout
- Output classifier for fail-closed safety on natural-language replies

## ADR-0029 (Phase 10 charter): Co-Branding Hierarchy
- Formalized visual hierarchy for Chandra AI Labs branding alongside per-tenant branding

## ADR-0031/0032/0033 (Phase 8 charter): Production Networking
- Certificate Manager + DNS authorization for wildcard TLS (classic managed certs excluded)
- Global External HTTPS LB topology: Cloud Run serverless NEG (API) + GCS backend bucket (frontend) behind one URL map
- Cloud Run ingress restriction to `internal-and-cloud-load-balancing`; notification email links updated to the new domain

# ═══════════════════════════════════════════════════════════════
# SECURITY POSTURE
# ═══════════════════════════════════════════════════════════════

## Investment Level: Level 3+ (match HR RAG)

### Security Maturity Ladder
- **L1 — Basic:** Auth present, secrets out of source, HTTPS. Largely reactive.
- **L2 — Managed:** Centralised secrets, least-privilege SAs, basic CI checks, structured logging.
- **L3 — Engineered:** Defense-in-depth across layers, zero static credentials (WIF + impersonation), fail-closed defaults, privacy-by-design, automated security gates in CI/CD.
- **L4 — Hardened:** MFA-enforced admins, periodic pen testing, dependency/vulnerability scanning, formal compliance audits. (CMEK, VPC-SC, and Binary Authorization/signed builds removed from the L4 target list for this project — see notes below. Each was reasoned through and found to be a poor fit for a solo-dev threat model at this scale, not merely postponed.)

**"Level 3+" = fully at L3 today, plus production subdomain routing + Cloud Armor (preview mode) shipped in Phase 8.** Remaining L4 controls (MFA, security scanning, DPDP self-assessment) are locked as Phase 16 scope — see Phase Roadmap.

**CMEK, VPC Service Controls, and Binary Authorization/KMS-signed builds: DECIDED AGAINST, not deferred.** Reasoned through during Phase 8 (CMEK/VPC-SC) and the Phase 16 ROI review (Binary Auth/signed builds): no compliance mandate requires CMEK/VPC-SC, CMEK carries real migration risk for the marginal benefit at this scale, VPC-SC is enterprise-scale tooling mismatched to a solo-dev threat model, and Binary Auth/signed builds assume a multi-engineer or untrusted-build-path threat model that doesn't apply to a single WIF-gated pipeline. None of these three decisions has been formally written up as an ADR — cheap to close whenever, low priority.

## Principles
1. **Defense-in-Depth** — tenant isolation runs across 5 layers: Firestore rules + repository pattern + auth middleware + cross-tenant tests + CI gates (ADR-0004). Extended in Phase 9 to safety-critical checks (propose-time + execute-time quota verification). Extended in Phase 8 with Cloud Armor (preview mode) at the network edge.
2. **Least Privilege** — `sa-tasks-invoker` holds only `run.invoker` on `sport-slot-api`. IAM grants are *discovered* rather than pre-granted (see protocol §4.11).
3. **Secure by Default** — Firestore deny-all baseline; CI gates fail closed.
4. **Zero Static Credentials** — ADC locally, WIF in CI/CD, SA impersonation for OAuth2 REST (Firebase Hosting deploy). No JSON keys.
5. **Privacy by Design** — SHA-256 hashed analytics IDs; no PII in logs.
6. **Fail Closed** — the OIDC verifier raises 401/403 on any verification exception; the agent's output classifier rejects on hallucination detection.
7. **Verify, Don't Trust** — the Coordinator validates independently; architecture tests forbid raw Firestore access in handlers.

## Security Controls — shipped vs deferred vs decided-against

**Shipped (operational, L3+):**
- Zero JSON keys; WIF for CI/CD; deny-all Firestore baseline (Phase 1 / Phase 6)
- Security headers, CORS, rate limiting, PII redaction (Phase 2)
- Booking quotas + anti-abuse patterns (Phase 3)
- OIDC-verified Cloud Tasks worker; least-privilege `sa-tasks-invoker` (Phase 7.1)
- Automated CI gates — static analysis blocks raw Firestore queries
- Agent safety architecture: propose-confirm-execute gate, output classifier, pending action TTL semantics (Phase 9; ADRs 0023-0027)
- **Production subdomain routing + wildcard LB + TLS via Certificate Manager (Phase 8)**
- **Cloud Armor — PREVIEW MODE ONLY, nothing blocked yet** (Phase 8); needs a period of log review, ideally across a real 20:00 IST booking-window traffic spike, before considering enforcement mode. No rate limiting shipped yet — deliberately deferred pending real traffic data.
- **Cloud Run ingress restricted to internal-and-LB traffic only (Phase 8)**

**Decided against (not deferred — see note above):**
- CMEK (Firestore / Secret Manager / GCS)
- VPC Service Controls
- Binary Authorization + KMS-signed builds (cut in the Phase 16 ROI review, 2026-07-05)

**Locked as Phase 16 scope (ROI-reviewed, 2026-07-05 — see Phase Roadmap for full detail):**
- MFA enforcement for admins — rescoped to Firebase Auth built-in MFA only, for `platform_admin`/`tenant_admin` roles
- Security scanning — OWASP ZAP (self-run dynamic scan) merged with pip-audit/dependency + container CVE scanning in CI (absorbs the earlier separate "Trivy" line item)
- DPDP self-assessment — data map, right-to-erasure verification, breach-notification runbook, consent language check — done now, not deferred further; formal lawyer-reviewed audit remains genuinely deferred
- storage.admin → bucket-scoped WIF tightening

**Not a Phase 16 hardening item — tracked separately:**
- Production environment standup (new GCP project, Terraform workspace, billing, DNS) — reconfirmed as the FINAL milestone (Phase 17)

## Compliance: DPDP Act (India)
- Data stored in India (asia-south1) for Indian residents
- No PII in analytics (SHA-256 hashed IDs only)
- Right to deletion and export
- Breach notification within 72 hours
- Formal DPDP review status: see Open items above — sequencing to be finalized

# ═══════════════════════════════════════════════════════════════
# GCP INFRASTRUCTURE (current state)
# ═══════════════════════════════════════════════════════════════

- **Org:** chandraailabs.com (ID: 833112493322)
- **Project:** sport-slot-dev (Number: 707808711911)
- **Billing:** 014A8C-586310-DE4575 (free trial, ₹28,710 credits; trial credits expire 2026-09-05; Coordinator will fund beyond expiry if needed)
- **Region:** asia-south1 (Mumbai)
- **State bucket:** gs://sport-slot-dev-tfstate (versioned)
- **APIs:** 18+ enabled (core + operational + Vertex AI + Certificate Manager + Compute/LB APIs added in Phase 8)
- **Service Accounts (5):** sa-cloud-run, sa-firebase-admin, sa-cloud-build, sa-monitoring, sa-tasks-invoker
- **Secrets (Secret Manager):** redis-auth, resend-api-key (version 4 enabled, prior versions disabled)
- **Cache / locks / pending actions:** Memorystore Redis `sport-slot-redis`, 10.123.55.171:6379, READY
- **Cloud Tasks:** queue `notifications` (asia-south1, max_attempts=5, 5 dispatches/sec)
- **AI:** Vertex AI Gemini 1.5 Pro enabled in project; called from backend via SA-attached identity
- **Networking (NEW, Phase 8):** Global External HTTPS LB, static IP `34.54.228.224`; Certificate Manager wildcard cert + DNS authorization for `*.slotsense.chandraailabs.com`; Cloud Run serverless NEG + backend service (API); GCS backend bucket (frontend) with explicit root-path rewrite; HTTPS + HTTP-redirect proxies; Cloud Armor `CLOUD_ARMOR` (API) + `CLOUD_ARMOR_EDGE` (frontend), both preview mode
- **WIF:** `github-actions-pool` — principalSet **holds IAM directly** (per ADR-0018)
  - Project-level roles: run.admin, artifactregistry.writer, cloudbuild.builds.editor, storage.admin (broad; tightening to bucket-scoped on Cloud Build staging remains an open item, not yet actioned), firebasehosting.admin, redis.viewer, serviceusage.serviceUsageConsumer
  - SA-scoped roles: serviceAccountUser on sa-cloud-run + sa-cloud-build; serviceAccountTokenCreator on sa-firebase-admin
- **Firebase:** Enabled, Web App, Email+Google auth providers; Hosting retained at sport-slot-dev.web.app for DEV convenience only (production path is the LB above)
- **Firestore:** Native Mode, asia-south1, deny-all rules
- **Auth:** ADC pattern (org policy blocks JSON key creation)
- **Terraform:** Module-ready flat, google/google-beta ~>6.0, resources as data sources. `sport-slot-api` (Cloud Run service) is **NOT Terraform-managed** — deployed via `gcloud run deploy` in CI; every other Phase 8 networking resource is Terraform-declared. This is a real structural gap relevant to the eventual TEST/PROD replication goal (Phase 17): Cloud Run's own settings depend on the deploy script staying correct by convention (e.g., `--ingress` is reset to `all` on every deploy unless the flag is explicit — fixed in `scripts/deploy_cloud_run.sh`), not on Terraform enforcement.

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
Phase 7:  Multi-workstream feature/infra (ADR-0019)          ◐ PARTIAL (audit remaining, see note)
Phase 9:  AI Booking Agent (ADRs 0021-0027)                  ✓ COMPLETE
Phase 10: UI Redesign + PWA Mobile Validation (ADR-0029)     ✓ COMPLETE
Phase —:  Booking-Model v2 (weekly per-day schedule)         ✓ COMPLETE (never assigned a phase number — flagged below)
Phase 8:  Production Networking (ADRs 0031-0033)             ✓ COMPLETE (formerly informal "8b"; suffix dropped, no "8a" existed)
Phase 13: Entity Lifecycle Management                        ← NEXT
Phase 14: Data Lifecycle & Retention                            PLANNED
Phase 15: Commerce — Pricing & Invoicing                       PLANNED
Phase 11: Test Suites (E2E + performance + load)                PLANNED (deliberately deferred until 13-15 land)
Phase 12: Polish + Friday-list cleanup                           PLANNED (deliberately deferred until 13-15 land)
Phase 16: Hardening Finalization (MFA/scanning/DPDP self-check)  PLANNED (scope locked, ROI-reviewed)
Phase 17: TEST/PROD Environment Replication                     PLANNED (FINAL MILESTONE)
```

**Numbering note:** Booking-Model v2 shipped (PRs #75-78) between Phase 10 and Phase 8 but was never assigned a phase number in either source document — it does have its own ADR (ADR-0030, confirmed), just no phase slot. Low priority to backfill a phase number retroactively; noted here for completeness only.

**Sequencing notes:**

- Phases 9 and 8 remained intentionally out of strict numerical order, as locked in v3.0 — Phase 9 (AI agent) and Phase 10 (UI) both shipped ahead of Phase 8 (production networking) for portfolio-leverage reasons, accepting the trial-credit timeline risk. That bet is now resolved: Phase 8 is closed, production subdomain routing is live, and the credit-expiry risk is moot unless Phase 17 (TEST/PROD) runs long.
- **Phase 11 (test suites) and Phase 12 (polish) are deliberately sequenced to the end of the functional backlog, not lost or skipped.** Coordinator confirmed (2026-07-05): they run after Phases 13-15 land, once the functional feature set is properly implemented — testing and polishing a moving target is lower-leverage than doing it once, after the shape of the product stops changing. Placed here, immediately after Phase 15 and before Phase 16/17, on the assumption that validating the full feature set (11) and polishing it (12) should happen before hardening and TEST/PROD replication — flag if the intent was instead to run them after Phase 16.
- **Phase 13 is now Entity Lifecycle Management, flipped ahead of Data Lifecycle & Retention (2026-07-05 revision, supersedes the original C→A→B lock).** The original reasoning (design the retention policy once, before A and B generate more data needing it) assumed real volume pressure. A state check found only 12 booking documents in Firestore today — no urgency to build a retention mechanism yet. Meanwhile ADR-0017 (Phase 5) already answers most of entity lifecycle's hard questions, and a known live bug (deactivate-user button not working) makes entity lifecycle a bounded, concrete phase rather than a from-scratch design exercise. ADR-0034 (new) extends ADR-0017 to cover facility lifecycle and DPDP-compliant resident erasure. Net effect: do the concrete, partially-answered, currently-broken thing first (Entity Lifecycle), keep Data Lifecycle as "decide the policy on paper, build the mechanism later" since there's nothing to retain yet.
- **Phase 16 (Hardening Finalization) scope is now locked**, following an ROI review against the actual solo-dev/pre-revenue threat model (2026-07-05): Binary Authorization + KMS-signed builds cut entirely; MFA rescoped to Firebase Auth built-in MFA only; pen testing (ZAP) merged with dependency/container scanning into one line item; DPDP self-assessment pulled forward as real work (formal audit stays deferred); WIF bucket-scoping kept. Position in the roadmap (after the feature backlog, before TEST/PROD) is unchanged from v4.0.
- **Phase 17 (TEST/PROD replication) is the final milestone, not the next step** — reconfirmed from the Phase 8 handoff. Do not scope TEST/PROD automation work until Phases 13-15 (and whatever Phase 16 becomes) are substantially done.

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

**Audit verdict (2026-06-28, carried forward unchanged):**
- **7.3 Background-job provisioning** — DESCOPED. Synchronous provisioning works for current and projected near-term scale.
- **7.4 Retention purge** — DEFERRED until data accumulation warrants. **Phase 14 (Data Lifecycle & Retention) is now the vehicle for revisiting this** — recommend folding 7.4 into Phase 14 scope rather than treating it as a separate leftover.
- **7.5 Custom domain + subdomains** — Shipped as part of Phase 8 (Production Networking). CLOSED.
- **7.6 Load Balancer + Cloud Armor** — Shipped as part of Phase 8 (Production Networking). CLOSED.

**Phase 7 status:** with 7.5 and 7.6 now shipped under Phase 8, and 7.3 formally descoped, only 7.4 (retention purge) remains genuinely open — and it's being absorbed into Phase 14. **Recommend formally closing Phase 7 and writing its retrospective now**, rather than continuing to carry it as "PARTIAL" — nothing distinct is left under the Phase 7 label once Phase 14 opens.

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

## Phase 10 — UI Redesign + PWA Mobile Validation ✓ COMPLETE (ADR-0029)
Polished the visual design from functional-but-plain to portfolio-quality: full Tailwind v4/shadcn/Radix design-system adoption, PWA installability (explicit fallback banner for `beforeinstallprompt`), co-branding hierarchy (ADR-0029), list/card density standardization (root cause: CSS grid `align-items: stretch`), accessibility audit, and multiple production bug fixes across ~26 PRs.

Notable bug fixed: AI booking agent and My Bookings page disagreed on upcoming bookings, due to pagination combined with deterministic doc-ID ordering, plus the cancel tool excluding deactivated courts. Fixed with backend-side "upcoming" filtering and a two-sided regression guard (protocol §5.12, §5.14).

**Status flag:** Retrospective status for Phase 10 not confirmed in source documents — verify `docs/retrospectives/phase-10.md` exists at next session open, or write it as a closeout item.

## Booking-Model v2 ✓ COMPLETE (ADR-0030 — still unnumbered as a phase, see roadmap flag above)
Multi-range per-day-of-week weekly schedule replacing the single open/close time per facility (PR #75 backend schema, #76 frontend, #77 cleanup, #78 clone facility). Sport name display sourced from `facility_catalog.name`, not the raw slug. AI booking agent disambiguation bug fixed at the prompt-engineering layer. ADR-0030 confirmed as documenting this decision — resolves the earlier "no ADR" flag; the phase-numbering gap (never assigned a Phase N) remains open, low priority.

## Phase 8 — Production Networking ✓ COMPLETE AND CLOSED (ADRs 0031-0033)
**Formerly referred to informally as "8b" — the suffix is dropped going forward; there was never a distinct "8a."** This phase replaces the flat "Phase 8 (8.1-8.7 production hardening)" scope from v3.0, which is now split across this phase (networking, done) and Phase 16 (remaining hardening, scope TBD).

Full Load Balancer + wildcard subdomain routing + Cloud Armor + Cloud Run ingress restriction, verified end-to-end live. Closure PR #92 merged: retrospective, engineering report, CHANGELOG rollup, README update all in place.

**Sub-phases, all applied and verified:**
- Static IP + wildcard SSL cert (Certificate Manager + DNS authorization)
- LB backend infra: Cloud Run serverless NEG + backend service (API), GCS bucket + backend bucket (frontend), URL map, HTTPS + HTTP-redirect proxies, forwarding rules
- CDN switched to `USE_ORIGIN_HEADERS`; CI step added to sync `frontend/dist/` to GCS with correct per-file cache headers
- DNS: `*.slotsense.chandraailabs.com` A record → LB static IP
- App config: `base_domain`/`admin_host` updated to `slotsense.chandraailabs.com` in both backend default and CI deploy-time env var
- Cloud Armor: two policies (API backend + frontend bucket), both in PREVIEW MODE
- Cloud Run ingress restricted to `internal-and-cloud-load-balancing` (accepted DEV-only tradeoff: breaks Firebase Hosting `/api/**` rewrite)
- Root-path fix: explicit LB `path_rule` rewriting `/` → `/index.html`
- Closure: retrospective, engineering report, CHANGELOG rollup, README ADR-index + phase-status update

PRs #80-92, ADRs 0031-0033.

**Open items carried forward from Phase 8 (not resolved, see Security Posture + Open Items sections):**
- Admin-page branding inconsistency — deferred alongside Phase 9's host-based admin segregation
- CMEK / VPC-SC — decided against, never formally ADR'd (cheap to close)
- Pen testing — approach decided, never implemented
- DPDP formalization — deferred "to the end," real exposure grows with real PII
- Cloud Armor preview-mode log review — needs a real 20:00 IST traffic spike before considering enforcement

## Phase 13 — Entity Lifecycle Management ← NEXT (NEW, flipped ahead of Data Lifecycle 2026-07-05)
Not yet scoped into sub-phases — this is the actual starting point for the next working session.

Scope:
- Delete/deactivate flows for tenants, facilities, tenant admins, residents; edit/modify flows for the same
- **Sub-phase 1 recommendation: audit the known "deactivate-user button not working" bug against ADR-0017's design.** This is real, bounded, and immediately valuable — start here rather than with new-ground design work.
- **Facility lifecycle (ADR-0034, new):** 3-stage pattern (ACTIVE → INACTIVE → PURGED) adapted for facilities — no self-deactivation clause; ACTIVE→INACTIVE cancels confirmed future bookings and notifies affected residents (reuse ADR-0019 notification architecture); both the AI agent and My Bookings page must reflect the new facility state identically (explicitly named to avoid recreating the Phase 10 surface-divergence bug, protocol §5.14, with facility state as the new trigger instead of pagination)
- **DPDP resident erasure (ADR-0034, new):** on a verified erasure request, delete the resident's personal/booking data completely (Coordinator decision — no anonymization, no retention window); retain a thin audit stub (who/when/what-was-removed, no PII) for operational accountability
- Overlaps with the pre-existing "Admin & Access" backlog item (platform_admin CRUD scope, ADR pending — see ADR Backlog in Open Items)
- PURGED-stage retention window for facilities is explicitly deferred to Phase 14, not decided here

**Sequencing rationale (supersedes the original C→A→B lock, 2026-07-05):** a live Firestore check found only 12 booking documents — no volume pressure justifying Data Lifecycle going first. ADR-0017 already answers most of entity lifecycle's hard questions, and a known live bug makes this phase concrete and bounded rather than a blank-page design exercise.

## Phase 14 — Data Lifecycle & Retention — PLANNED (NEW, flipped behind Entity Lifecycle 2026-07-05)
Scope:
- Handling of past/unused booking slots
- Assessment of Firestore data growth patterns (should scale with active tenant/resident count, not run away independently) — **12 booking documents as of 2026-07-05; policy-design phase, not an urgent build**
- General cleanup/retention process/policy so Firestore doesn't grow unbounded
- Absorb the deferred **Phase 7.4 (Retention purge)** item into this phase rather than tracking it separately
- Set the PURGED-stage retention window for facilities, deferred here from Phase 13's ADR-0034 facility lifecycle decision
- Real cost/performance driver: one document per slot per booking — storage is cheap, but query performance and read/write costs scale with uncontrolled growth

## Phase 15 — Commerce (Pricing & Invoicing) — PLANNED (NEW, not previously scoped)
Scope:
- Per-facility pricing configuration (tenant_admin sets a price when configuring a facility) — ADR needed on data model (facility-doc vs. policy vs. time-rule)
- Invoicing support — explicitly depends on pricing existing first. **Explicit design obligation (ADR-0034):** invoice records must NOT inherit Phase 13's "delete completely on erasure" default — Indian tax/accounting rules require statutory retention for financial records. Coordinator has confirmed retaining invoice data on erasure is acceptable; Phase 15 must build the actual carve-out (invoice records survive resident erasure, scrubbed of anything beyond what's legally required to retain).
- This is the pre-existing "Billing" backlog item, previously lowest priority ("do last")

## Phase 16 — Hardening Finalization — SCOPE LOCKED (ROI review complete, 2026-07-05)
Reviewed against actual ROI for a solo-dev, pre-revenue product that already holds real resident PII in production. Final scope:

- **MFA enforcement for admins** — Firebase Auth built-in MFA (TOTP/phone) for `platform_admin` and `tenant_admin` roles only. Rescoped down from the original "Binary Auth, KMS signing" framing — those are a different control entirely (see cut item below), not a prerequisite for account-level MFA.
- **Security scanning (merged item)** — OWASP ZAP dynamic scan (self-run) + pip-audit/dependency CVE scanning in CI, covering both the Python dependency surface and container images. Trivy is not tracked as a separate item; its job is absorbed here.
- **DPDP self-assessment** — data map, verify the ADR-0034 erasure flow (built in Phase 13) actually works end-to-end in production, breach-notification runbook, consent language check. Done now, as real Phase 16 work — not deferred further, because real resident PII is already live. Formal lawyer-reviewed compliance audit remains genuinely deferred, triggered only if/when onboarding a tenant that requires it.
- **storage.admin → bucket-scoped WIF tightening** — unchanged, cheap IAM policy edit.

**Cut entirely (no ROI for this threat model):**
- **Binary Authorization + KMS-signed builds** — supply-chain build-attestation controls that assume multiple engineers or an untrusted build path. Doesn't fit a solo-dev, single-WIF-pipeline setup; the attacker who could defeat this would already need to own the GitHub account, at which point signed builds add little. Removed from scope and from the L4 security-maturity-ladder target for this project (see Security Posture section).

## Phase 17 — TEST/PROD Environment Replication — PLANNED (FINAL MILESTONE)
**Reconfirmed as the final milestone, not an earlier step.** Coordinator's actual intent: complete the remaining feature backlog (Phases 13-15) and whatever Phase 16 becomes, on DEV, first — only once the project is feature-complete does a new TEST/PROD deployment get created.

Real structural gap already identified and relevant here: `sport-slot-api` (Cloud Run service) is NOT Terraform-managed, unlike every other Phase 8 networking resource. This will need addressing before TEST/PROD replication can be a clean `terraform apply` against a new project.

## Phase 11 — Test Suites (E2E + performance + load) — PLANNED, deliberately deferred
Sequenced after the functional backlog (Phases 13-15), not before it — Coordinator confirmed this is intentional: validate the full feature set once it's properly implemented, rather than testing a moving target. Runs before Phase 16/17.

Scope (unchanged from v3.0):
- E2E browser tests (Playwright) for critical flows: book via UI, cancel via agent, multi-tenant routing, tenant-admin flows
- Performance tests: agent latency, booking transaction times, page load
- Load tests: flash-traffic at 20:00 IST booking-window-open

## Phase 12 — Polish + Friday-list cleanup — PLANNED, deliberately deferred
Same sequencing logic as Phase 11 above — runs after Phases 13-15, before Phase 16/17.

Scope (unchanged from v3.0 — some items may already be resolved via Phase 10's bug-fix PRs, worth a quick cross-check when this phase opens):
- ↑ arrow command history in chat
- /clear chat button
- Tappable disambiguation buttons
- 24-hour → 12-hour in agent NL replies
- "Cancellation closed" → softer text
- Tennis Court -1 trailing-space facility name

# ═══════════════════════════════════════════════════════════════
# ADR ROSTER (0001–0034)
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
- **ADR-0012:** Frontend architecture (React/Vite/TS/PWA)
- **ADR-0013:** Frontend libraries (TanStack Query, pnpm, etc.)

**Admin & Onboarding (Phase 5):**
- **ADR-0014:** User onboarding model (invite codes, household linkage)
- **ADR-0015:** Tenant onboarding (slug, branding shell)
- **ADR-0016:** UserProvisioningService design
- **ADR-0017:** Deletion, Retention & User/Tenant Lifecycle (3-stage: ACTIVE → INACTIVE → PURGED; self-deactivation forbidden; extended by ADR-0034)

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

**UI Redesign (Phase 10):**
- **ADR-0028:** Frontend Design System and Theming (Tailwind v4 / shadcn / Radix adoption)
- **ADR-0029:** PWA Co-Branding Hierarchy (retrospective + README/CHANGELOG rollup landed together, PR #74)

**Booking-Model v2 (unnumbered phase — see Phase Roadmap flag):**
- **ADR-0030:** Booking-Model v2 — Weekly Multi-Range Facility Schedule

**Production Networking (Phase 8):**
- **ADR-0031:** Load Balancer + Wildcard Subdomains (Certificate Manager + DNS authorization; recorded as a correction to the original Phase 8.1 approach)
- **ADR-0032:** Cloud Armor — Preview Mode WAF (Phase 8.5; PR #86)
- **ADR-0033:** Dev Web-App Path Deprecated (Phase 8.6 — Firebase Hosting `/api/**` path deprecated in favor of the LB; notification email links updated)

**Entity Lifecycle (Phase 13):**
- **ADR-0034:** Facility Lifecycle & DPDP-Compliant Resident Erasure — extends ADR-0017 (never edits it in place, per protocol §7.1). Facility 3-stage lifecycle adapted (no self-deactivation, cancel+notify on INACTIVE, agent/My-Bookings consistency requirement); resident-initiated DPDP erasure via full delete (not anonymization) with a thin no-PII audit stub; flags the Phase 15 invoice-retention carve-out as a known future obligation. Status: Proposed — drafted 2026-07-05, pending Coordinator review/acceptance in the actual ADR file.

# ═══════════════════════════════════════════════════════════════
# OPEN KNOWN ISSUES / DEFERRED ITEMS
# ═══════════════════════════════════════════════════════════════

**Phase 13 candidates (entity lifecycle, next up — audit-first, per Coordinator direction):**
- Sub-phase 1: audit "deactivate-user button not working" against ADR-0017's design
- Facility lifecycle build-out per ADR-0034 (3-stage pattern, cancel+notify on INACTIVE, agent/My-Bookings consistency)
- DPDP resident erasure flow per ADR-0034 (full delete + thin audit stub)
- Delete/deactivate/edit flows for tenants, tenant admins — general case per ADR-0017

**Phase 14 candidates (data lifecycle, to be scoped once Phase 13 lands):**
- Past/unused booking slot handling
- Firestore growth-rate assessment and retention policy (12 documents as of 2026-07-05 — policy design, not urgent build)
- Absorbs Phase 7.4 (retention purge)
- Facility PURGED-stage retention window (deferred here from ADR-0034)

**Phase 15 candidates (commerce, to be scoped once Phase 13/14 land):**
- Per-facility pricing configuration UI (tenant_admin) — ADR needed on data model
- Invoicing (depends on pricing) — must build the ADR-0034 invoice-retention carve-out, not inherit the delete-on-erasure default

**Phase 16 scope (LOCKED, ROI-reviewed 2026-07-05):**
- MFA enforcement for admins — Firebase Auth built-in MFA only (`platform_admin`/`tenant_admin`)
- Security scanning — OWASP ZAP + pip-audit/dependency + container CVE scanning, merged into one line item
- DPDP self-assessment (not the full formal audit — that stays deferred)
- storage.admin → bucket-scoped tightening on WIF principalSet
- **Cut:** Binary Authorization + KMS-signed builds — no ROI for a solo-dev, single-pipeline threat model

**Phase 17 candidates (TEST/PROD replication, final milestone):**
- `sport-slot-api` needs to become Terraform-managed before clean replication is possible
- New GCP project, Terraform workspace, billing, DNS

**Admin/UX open items (unassigned to a phase yet — triage at Phase 13 session open):**
- Admin-page branding inconsistency (platform-admin view shows tenant branding)
- Deactivate-user button not working (tenant admin UI) — now Phase 13's sub-phase 1, see above

**Cross-cutting:**
- Copyright headers in source files — small housekeeping PR (~1 hour); SPDX short form convention
- Node 20 → 24 action bump in workflows (non-blocking deprecation)
- AuthContext fast-refresh lint warning (cosmetic)
- Four `# noqa: F401` test-patch-compat imports (1a/2a/3a routers)
- Firestore positional-arg UserWarnings cleanup
- `assistant-btn-dismiss:hover` hardcoded rgba → CSS var
- Repo rename `sport-slot-reservation` → `slot-sense` — trivial, still pending, do anytime

**ADR backlog (decisions pending, not yet documented):**
- Admin CRUD for platform_admin (scope: tenants + tenant-admins only, not a god-account) — designed, ADR pending, not built; overlaps Phase 13
- Pricing UI per sport facility (tenant_admin) — Phase 15 feature; ADR needed
- Docs-only PRs require `--admin` merge ("Fix A") — small pr-gates workflow tweak
- CMEK/VPC-SC decided-against rationale — cheap to formalize as a short "decided against" ADR whenever convenient

**Documents/process:**
- Phase 7 recommended for formal closure now (see Phase 7 section) — only 7.4 remains open, and it's being absorbed into Phase 13
- Phase 11 and Phase 12 sequencing confirmed: deliberately deferred to run after Phases 13-15 (not shipped-undocumented, not descoped — just intentionally last among the non-hardening phases)
- Phase 10 retrospective existence unconfirmed — verify or write at next closeout

# ═══════════════════════════════════════════════════════════════
# NON-NEGOTIABLES
# ═══════════════════════════════════════════════════════════════

- Zero manual cloud provisioning (everything scripted)
- Zero credential exposure (Secret Manager or ADC)
- Minimum 90% backend test coverage for merge eligibility (raised from 80% during Phase 9; last measured 91.12% — re-verify current number, substantial PR volume has landed since)
- Minimum 80% frontend test coverage; 107 tests last measured — re-verify
- ShellCheck on all bash scripts
- Discussion-first for all tech decisions (ADRs before code; with the discipline of protocol §7.5 — not every implementation refinement is an ADR)
- Three environments: DEV (active), TEST (on-demand), PROD (Phase 17, final milestone)
- Co-Authored-By trailer in commits — confirm current Strategist model attribution convention at session open (may need updating if the operating model has changed since the last commit convention was set)
