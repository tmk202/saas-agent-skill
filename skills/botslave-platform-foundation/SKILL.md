---
name: botslave-platform-foundation
description: Global shared platform foundation for all micro-SaaS products under botslave.com. Defines one-time infrastructure, provider/auth configuration, DNS/subdomain provisioning, deployment conventions, secrets, shared observability, analytics, email, billing primitives, shared legal assets, and a deployment registry. This is a global foundation, not a per-project numbered stage.
---

# Botslave Platform Foundation

> Configure shared platform capabilities once, then reuse them across many SaaS products.

Umbrella domain:

```text
botslave.com
```

Default product hostname:

```text
{product_slug}.botslave.com
```

---

# 1. GLOBAL ROLE

This foundation may own or coordinate:

```text
DNS
deployment platform
shared secret store
shared observability
error tracking
analytics
email infrastructure
billing primitives
auth primitives
shared UI primitives
shared legal templates
status / operations tooling
deployment registry
portfolio benchmark store
```

It must not force unsafe data sharing between products.

---

# 2. GLOBAL CONFIG

Recommended environment/config contract:

```env
BOTSLAVE_DOMAIN=botslave.com

DNS_PROVIDER=
DEPLOY_PROVIDER=
DATABASE_PROVIDER=
AUTH_PROVIDER=
BILLING_PROVIDER=
EMAIL_PROVIDER=
ANALYTICS_PROVIDER=
ERROR_TRACKING_PROVIDER=
SECRET_STORE_PROVIDER=
```

Provider-specific secrets must stay in a secret store.

Do not commit secrets to repository files.

---

# 3. AUTH_REQUIRED BEHAVIOR

If a required provider is not configured:

```text
AUTH REQUIRED — BOTSLAVE FOUNDATION

Missing capability:
...

Please configure the provider/credential securely.

Do not paste account passwords.
```

Then STOP only for the missing capability.

Do not block unrelated research stages.

---

# 4. PRODUCT SUBDOMAIN REGISTRY

Maintain:

```yaml
products:
  - project_id:
    product_slug:
    hostname:
    status:
    deployment_id:
    created_at:
```

The same production hostname should be reused across:

```text
demand validation
MVP production
growth
analytics
```

unless the human explicitly changes it.

---

# 5. SHARED INFRASTRUCTURE POLICY

Reusable when appropriate:

```text
DNS
logging
error tracking
analytics SDK
email delivery
billing integration code
auth integration code
UI components
legal templates
deployment automation
```

Do not automatically share:

```text
tenant databases
customer PII
integration tokens
private product data
```

when product isolation is safer.

---

# 6. DEPLOYMENT BASELINE

Every production product must have:

```text
versioned deployment
health check
error monitoring
rollback target
HTTPS
secrets configured
analytics
deployment registry entry
```

---

# 7. OUTPUTS

Produce/update global artifacts:

```text
botslave-platform/
├── provider-config.json
├── domain-registry.json
├── deployment-registry.json
├── shared-services.json
└── platform-status.md
```

Never include secrets.
