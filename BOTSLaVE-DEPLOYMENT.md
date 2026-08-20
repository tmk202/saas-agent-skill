# Botslave Production Deployment Convention

## Umbrella Domain

```text
botslave.com
```

## Default hostname

```text
{product-slug}.botslave.com
```

The slug should be:

```text
short
lowercase
ASCII
stable
product-oriented
```

Examples:

```text
leads.botslave.com
booking.botslave.com
invoice.botslave.com
reply.botslave.com
```

## Domain Gate

If the product slug is not approved:

```text
DOMAIN DECISION REQUIRED

[A] leads.botslave.com
[B] inbox.botslave.com
[C] responder.botslave.com

Recommendation:
A

Choose:
A / B / C / CUSTOM
```

The agent must not silently choose a customer-facing hostname when multiple viable
names exist.

## Production-first policy

For micro-SaaS:

```text
validated solution
→ build
→ production deploy
→ smoke test
→ production QA
→ monitor
```

Staging is optional.

Use staging only when:

```text
high-risk migration
complex external integration
irreversible data mutation
large existing user base
payment migration
security-sensitive change
```

## Shared infrastructure

When appropriate, products under `botslave.com` may reuse:

```text
DNS
deployment platform
logging
error tracking
analytics
billing infrastructure
email infrastructure
auth infrastructure
shared UI primitives
shared legal pages
shared status/ops tooling
```

Do not force shared state when tenant/product isolation is safer.

## Required production checks

Before production deploy:

```text
build passes
critical tests pass
secrets configured
database migration checked
rollback path defined
domain configured
TLS/HTTPS ready
health check exists
error tracking configured
```

After deploy:

```text
homepage / app loads
signup/login works
core workflow works
database writes work
external integrations work
billing path loads when applicable
analytics events fire
errors monitored
mobile/browser smoke test passes
```

## Rollback

Every deploy must record:

```text
deployment id
git commit / artifact version
database migration version
timestamp
rollback target
```

If critical production smoke tests fail:

```text
AUTO ROLLBACK
```

is permitted when rollback is technically safe and does not destroy user data.

Otherwise:

```text
STOP
→ HUMAN_REQUIRED
```
