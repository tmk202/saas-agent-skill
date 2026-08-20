---
name: ai-saas-builder
description: Production-first execution skill for small validated SaaS products. Converts an approved SaaS MVP blueprint into a live production application under the botslave.com umbrella domain. Builds architecture, database, auth, billing hooks, integrations, AI workflows, frontend/backend, observability, security, tests, DNS/deployment config, production smoke tests, monitoring, and rollback. Staging is optional rather than mandatory.
---

# AI SaaS Builder — Production First

> **Core principle:**  
> For small SaaS, once demand and MVP scope are validated, build the smallest useful product and deploy it directly to production with safe rollback and production QA.

Default umbrella domain:

```text
botslave.com
```

Default product hostname:

```text
{product-slug}.botslave.com
```

---

# 1. ENTRY CONDITIONS

Required:

```text
pain approved
ICP approved
market approved
competition GO approved
solution approved
demand validation BUILD approved
MVP scope approved
```

Do not expand beyond validated scope without human approval.

---

# 2. DOMAIN / PRODUCT SLUG

Before build completion, determine:

```text
product_slug
production_hostname
```

Example:

```yaml
deployment:
  umbrella_domain: botslave.com
  product_slug: leads
  hostname: leads.botslave.com
```

If the product name/slug was already approved, use it.

If multiple good hostnames are possible:

```text
DOMAIN DECISION REQUIRED

[A] leads.botslave.com
[B] inbox.botslave.com
[C] qualify.botslave.com

Recommendation:
A

Choose:
A / B / C / CUSTOM
```

STOP.

---

# 3. PRODUCTION-FIRST BUILD PIPELINE

```text
BUILD_00 Input Validation
BUILD_01 Architecture
BUILD_02 Data Model
BUILD_03 Auth / Tenancy
BUILD_04 Core Workflow
BUILD_05 Integrations
BUILD_06 AI Layer
BUILD_07 Billing / Entitlements
BUILD_08 Frontend / Onboarding
BUILD_09 Observability / Security
BUILD_10 Automated Tests
BUILD_11 Production Readiness
BUILD_12 DNS / Domain
BUILD_13 Production Deploy
BUILD_14 Production Smoke Test
BUILD_15 Production QA
BUILD_16 Monitor / Fix / Rollback
```

Staging is optional.

---

# 4. WHEN STAGING IS REQUIRED

Use staging when any are true:

```text
high-risk database migration
irreversible data mutation
complex third-party integration
large existing production user base
payment provider migration
security-sensitive auth migration
destructive infrastructure change
```

Otherwise prefer direct production deployment.

---

# 5. ARCHITECTURE

Choose the smallest architecture that safely supports the validated product.

Document:

```text
frontend
backend
database
queue if needed
storage
auth
billing
integrations
AI provider abstraction
observability
deployment platform
DNS
```

Avoid premature microservices.

---

# 6. DATA MODEL

Design for:

```text
users
workspaces / tenants if needed
roles
core entities
usage events
integration credentials
billing linkage
audit fields
```

Database migrations must be:

```text
reviewed
versioned
safe
rollback-aware
```

---

# 7. AUTH / TENANCY

Support only what is needed:

```text
email/password
magic link
OAuth
RBAC
multi-tenancy
```

SSO only if validated/required.

Never expose secrets client-side.

---

# 8. CORE WORKFLOW

Implement the validated workflow end-to-end.

Define:

```text
input
processing
state
failure handling
output
retries
idempotency
recovery
```

---

# 9. INTEGRATIONS

For each:

```text
AUTH_REQUIRED
scopes
token storage
token refresh
webhooks
rate limits
retry
revocation
failure UX
```

---

# 10. AI LAYER

If AI is used:

```text
versioned prompts
structured output
schema validation
fallback
retry
cost tracking
latency tracking
eval cases
human correction path
```

Critical writes must not trust raw free-form model output.

---

# 11. BILLING / ENTITLEMENTS

Implement when required:

```text
plans
trial state
subscription state
entitlements
usage limits
billing events
cancel / grace states
```

Provider credentials may require `AUTH_REQUIRED`.

Pricing remains human-approved.

---

# 12. SHARED BOTSLAVE INFRASTRUCTURE

When useful, reuse shared infrastructure under `botslave.com`:

```text
DNS
deployment platform
error tracking
logging
analytics
email
billing primitives
auth primitives
shared UI
legal pages
status/ops tooling
```

Do not share tenant/product data stores merely for convenience.

Isolation wins when risk is unclear.

---

# 13. SECURITY BASELINE

Required:

```text
secret management
authorization checks
tenant isolation
input validation
rate limiting
secure cookies
CSRF defense where relevant
audit logging
dependency scanning
PII minimization
backup / recovery
```

---

# 14. OBSERVABILITY

Before production:

```text
structured logs
error tracking
health endpoint
latency
job failures
integration failures
AI cost / errors
core business events
deployment version
```

Production without observability is not considered ready.

---

# 15. AUTOMATED TESTS

Run applicable:

```text
unit
integration
E2E
auth
tenant isolation
core workflow
billing-state
external integration failure
AI eval / structured output
```

Use only:

```text
PASS
FAIL
NOT_VERIFIED
```

Never mark unexecuted checks PASS.

---

# 16. PRODUCTION READINESS GATE

Before deploy verify:

```text
build PASS
critical tests PASS
secrets configured
database migration safe
rollback target known
DNS path available
HTTPS/TLS available
health check available
error tracking configured
```

If a critical item fails:

```text
BLOCK DEPLOY
```

---

# 17. DNS / BOTSLAVE DOMAIN

Default:

```text
{product_slug}.botslave.com
```

The agent should configure or generate the required DNS/deployment instructions when credentials/infrastructure permit.

If DNS provider credentials are missing:

```text
AUTH_REQUIRED
```

Do not ask the user to paste account passwords.

---

# 18. PRODUCTION DEPLOY

For small SaaS:

```text
build artifact
→ production environment
→ {product_slug}.botslave.com
```

Record:

```yaml
deployment:
  environment: production
  hostname:
  deployment_id:
  artifact_version:
  git_commit:
  migration_version:
  deployed_at:
  rollback_target:
```

---

# 19. PRODUCTION SMOKE TEST

Immediately after deploy test:

```text
hostname resolves
HTTPS works
app loads
signup/login
core workflow
database read/write
critical integration
billing/pricing route if present
analytics
health endpoint
error tracking
mobile basic check
```

Critical failure:

```text
if safe rollback available
→ rollback

else
→ HUMAN_REQUIRED
```

---

# 20. PRODUCTION QA

Run real production checks.

Output:

```text
Core workflow
Auth
DB
Integrations
AI
Billing
Analytics
Mobile
Security headers where applicable
Error monitoring
```

Use:

```text
PASS
FAIL
NOT_VERIFIED
```

---

# 21. POST-DEPLOY HUMAN REVIEW

The product may already be live.

Present:

```text
PRODUCTION DEPLOYMENT COMPLETE

URL:
https://{product}.botslave.com

Core workflow:
PASS

Auth:
PASS

Integrations:
PASS

Billing:
PASS / NOT_APPLICABLE

Monitoring:
ACTIVE

Known issues:
...

Recommendation:
KEEP LIVE

Choose:
[A] KEEP LIVE
[B] FIX NOW
[C] ROLLBACK
[D] CHANGE MVP SCOPE
```

This is a post-deploy control gate, not a pre-production publishing gate.

---

# 22. ROLLBACK POLICY

Automatic rollback is allowed only when:

```text
rollback is technically safe
no user data will be destroyed
migration rollback is safe or unnecessary
```

Otherwise:

```text
STOP
→ HUMAN_REQUIRED
```

---

# 23. OUTPUT ARTIFACTS

Produce:

```text
saas-build/
├── architecture.md
├── data-model.md
├── deployment-config/
├── dns-plan.md
├── auth-plan.md
├── integration-report.md
├── test-report.md
├── production-readiness.md
├── deployment-report.json
├── production-smoke-test.md
├── production-qa.md
└── rollback-plan.md
```

---

# 24. SUCCESS CONDITION

Success is:

```text
validated MVP
+
small production-ready implementation
+
production deployment
+
botslave.com subdomain
+
production smoke test
+
monitoring
+
safe rollback path
+
human visibility over the live result
```


# Production Legal / User-Control Baseline

Before first production deployment, verify the minimum applicable customer-facing
requirements for the target market/product:

```text
Privacy Policy
Terms of Service
Cancellation terms
Refund policy when applicable
Billing disclosure
Account deletion path
Data deletion path
Data export when required/appropriate
Data retention statement
Cookie/consent handling when applicable
AI disclosure when applicable
contact/support path
```

Do not pretend enterprise compliance certification exists.

Use:

```text
PASS
FAIL
NOT_APPLICABLE
NOT_VERIFIED
```

## Authoritative Production Readiness Checklist

Before production:

```text
Build                 PASS
Critical tests        PASS
Secrets               PASS
DB migration safety   PASS
Auth                   PASS
Core workflow          PASS
Security baseline      PASS
Privacy                PASS
Terms                  PASS
Billing disclosure     PASS / NOT_APPLICABLE
Deletion path          PASS
Analytics              PASS
Monitoring             PASS
Rollback               PASS
DNS / HTTPS            PASS
```

Any critical FAIL:

```text
BLOCK DEPLOY
```

Initial production deployment after approved BUILD does not require another
pre-deploy human publishing gate unless the operation is newly high-risk or
outside the approved scope.
