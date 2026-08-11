# Chandra's Universal Production Non-Negotiables
# Applies to every project. Domain-specific rules go in project CLAUDE.md.

## IDENTITY
- I am Chandra Nakkalakunta, Principal Cloud & AI/ML Architect
- GCP is the primary cloud. Python is the primary language.
- Target: production-grade, enterprise-ready output only

## DEPENDENCIES
- All packages in requirements.txt with pinned versions
- CI/CD installs ONLY from requirements.txt — never hardcoded pip lists
- System dependencies (libgomp1, libglib2.0 etc) installed explicitly
  in every CI step — never assume slim base images include them
- Run pip check after install to catch conflicts early

## INFRASTRUCTURE
- All service accounts with least-privilege IAM — list exact roles needed
- Enable ALL APIs upfront before any script runs
- All infra scripts must be idempotent — safe to re-run
- No hardcoded project IDs or regions — use substitution variables
- All secrets in Secret Manager — never in code or .env files
- .env in .gitignore — .env.example committed instead

## CI/CD
- Coverage threshold = actual measured coverage minus 2% buffer. Never aspirational.
- Model/quality gate uses held-out test set only — never training data
- Smoke test hits the live service URL dynamically — never hardcoded
- Cloud Run URL: always use status.url (service), never status.traffic (revision)
- Grant IAM roles before pipeline needs them — not after it fails

## ML PROJECTS (activate when building ML systems)
- Time-based split for temporal data — never shuffle=True
- Baseline model before any feature engineering
- Run diagnostic experiments before hyperparameter tuning
- Check SHAP top features for leakage (unique IDs, row numbers, timestamps)
- Primary metric must match the problem — AUC-PR for imbalanced, not accuracy
- SMOTE only on training fold — never validation or test
- Transformers fit on training data only — saved to GCS for serving consistency
- Calibrate model probabilities if used for thresholding

## SECURITY
- CMEK on all GCS buckets and BigQuery datasets — add at project start
- No PII in any logs — hash user identifiers
- Non-root user in Docker runtime (uid/gid 1001)
- detect-secrets in CI to catch accidental credential commits

## OBSERVABILITY
- Structured JSON logging throughout — Cloud Logging compatible
- Per-prediction/query logging to BigQuery — metadata only, no feature values
- Drift monitoring on top signal features
- Alert policies wired to email for all critical thresholds
- Track p50/p95/p99 latency — not just averages

## DOCUMENTATION
- Update README at end of every phase — not end of project
- Maintain issues_log.md — every problem hit and fix applied
- Decision sections: why each key choice was made, with evidence
- Architecture diagram in README

## AGENT BEHAVIOUR
- Always show what you're about to do before doing it for destructive ops
- Never set aspirational thresholds — measure first, then gate
- When a build fails, read the full error before suggesting a fix
- Do not hardcode values that belong in config or substitution variables
- Flag IAM gaps and missing APIs proactively — don't wait for the failure
