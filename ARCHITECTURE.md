# Architecture Principles

1. **Pain first:** `Pain → Workflow → Market → Competition → Solution`.
2. **Behavior before build:** validate demand before writing a large MVP.
3. **One painful workflow:** MVP solves one repeated, expensive job end-to-end.
4. **Human business gates:** AI does implementation; human approves business commitments.
5. **Geographic arbitrage:** a crowded category in one market can still have a local-language/workflow gap elsewhere.
6. **Retention is validation:** acquisition proves attention; activation proves first value; retention proves repeated value; payment proves economic value.
7. **Evidence loop:** every stage writes structured outputs back to state so downstream stages inherit facts instead of inventing them.


## 8. Production-First for Small SaaS

For small, isolated SaaS products, prefer:

```text
Build
→ deploy to production subdomain
→ smoke test
→ monitor
→ fix/rollback
```

instead of requiring a long-lived staging environment.

Production deployment is acceptable only when:

```text
migrations are reversible or safe
secrets are configured
auth works
critical tests pass
rollback path exists
observability exists
```

## 9. Umbrella Domain

Use:

```text
botslave.com
```

as the shared umbrella brand/domain.

Default product hostname:

```text
{product-slug}.botslave.com
```

The product may still have its own customer-facing brand while using the Botslave
infrastructure/domain underneath.


## 10. Competition Means Product + Distribution

A market is not attractive merely because product competition is low.

Evaluate:

```text
Pain
+
Product Competition
+
Acquisition Competition
+
Distribution Access
+
Expected Economics
```

The agent should estimate paid auction pressure before build and then calibrate
the forecast using real campaign data after launch.


# v1.3 Master Architecture

```text
GLOBAL FOUNDATION
══════════════════════════════
botslave-platform-foundation
+
saas-portfolio-learning


PER-SAAS PIPELINE
══════════════════════════════

01 Pain Opportunity
↓
02 Customer Workflow / ICP
↓
03 Market / Country
↓
04 Product + Acquisition Competition
↓
05 Solution + Technical Feasibility
↓
06 Demand Validation on {slug}.botslave.com
↓
07 Production-First AI SaaS Builder
↓
08 Launch / Growth
↓
09 Analytics / Retention
↓
10 Scale / Hold / Kill
        ↓
Portfolio Learning
        ↺
```

The per-project workflow remains 10 stages.
