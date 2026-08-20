# Migration v1 → v1.1

## Main changes

### 1. Production-first MVP build

Old:

```text
Build → staging → human publish → production
```

New default for small SaaS:

```text
Build → production → smoke test → human review
```

Staging remains available when safety requires it.

### 2. Umbrella domain

All products may use:

```text
{product-slug}.botslave.com
```

under:

```text
botslave.com
```

### 3. Human domain gate

If the product hostname is ambiguous, the agent must show options and wait.

### 4. Rollback

Production-first deployment requires:

```text
observability
deployment version
rollback target
safe migration plan
```
