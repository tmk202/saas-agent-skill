---
name: saas-orchestrator
description: Master state-machine orchestrator for the SaaS Agent Skill Suite. Routes work through pain, workflow, market, competition, solution, demand validation, MVP build, growth, retention, and scale while enforcing state, dependency invalidation, AUTH_REQUIRED, confidence rules, and hard human decision gates.
---

# SaaS Orchestrator

> **AI decides implementation. Human decides business.**

## Stages

```text
01 pain-opportunity-research
02 customer-workflow-research
03 market-country-validation
04 competition-alternative-intelligence
05 solution-opportunity-design
06 demand-validation-engine
07 ai-saas-builder
08 launch-growth-engine
09 product-analytics-retention
10 scale-operations-engine
```

## Decision types

- `AUTO`: queries, source selection, scoring math, coding details, tests, analytics queries.
- `HUMAN_REQUIRED`: pain, ICP, market, GO/NO-GO, solution, price, MVP build, production deployment, paid budget, scale/kill.
- `HUMAN_IF_AMBIGUOUS`: only continue when an explicit rule resolves the choice.
- `AUTH_REQUIRED`: stop and tell the user exactly which secure authorization/credential must be configured.

## Hard transition rule

```text
IF previous_stage.approved != true
THEN DO NOT RUN next_stage
```

## Confidence

```text
>=85  strong recommendation
65-84 recommendation with uncertainty
<65   research more before asking for commitment
```

Recommendation is never approval.

## Standard gate

```text
================================
DECISION REQUIRED
================================
STAGE:
CONTEXT:

[A] ...
Score:
Why:
Risk:

[B] ...
[C] ...

RECOMMENDATION:
...

Choose:
A / B / C / COMPARE / RESEARCH MORE / GO BACK
```

Then STOP.

## Backtracking

- Pain change → invalidate everything downstream.
- ICP/workflow change → invalidate market, competition, solution, demand test, MVP positioning, growth, retention, scale.
- Market change → keep pain/workflow; invalidate market economics, competition, pricing, localization, demand test, growth assumptions.
- Solution change → invalidate demand test, MVP, growth, retention, scale.
- Price change → invalidate pricing validation, conversion assumptions, growth economics, scale approval.
- Material MVP scope change → invalidate build QA, activation baseline, retention baseline, deploy approval.

## Meta rule

`BUILDING FAST != VALIDATING DEMAND`.

`ai-saas-builder` remains locked until demand validation receives `BUILD` approval unless the user explicitly overrides this gate.


# 10. PRODUCTION DEPLOYMENT POLICY

Default umbrella domain:

```text
botslave.com
```

For small SaaS products:

```text
STAGE_07_AI_SAAS_BUILDER
→ build
→ production deploy
→ production smoke test
→ human review
```

A separate staging stage is not required by default.

The builder must assign an approved hostname:

```text
{product_slug}.botslave.com
```

If hostname choice is ambiguous:

```text
HUMAN_REQUIRED
```

Production deploy does not remove business gates around:

```text
solution choice
pricing
paid acquisition budget
major positioning changes
scale / kill
```

Deployment rollback may be automatic only when technically safe and data-preserving.


# 11. MARKET ACQUISITION COMPETITION GATE

Stage 04 must evaluate both:

```text
PRODUCT COMPETITION
+
PAID ACQUISITION COMPETITION
```

The project must not advance to Solution Design using only competitor feature research.

Required Stage 04 outputs include:

```text
product competition score
auction pressure score
CPM/CPC planning ranges
CAC scenario
paid dependency
alternative distribution channels
```

If paid acquisition looks structurally expensive but strong low-cost distribution
channels exist, the stage may return:

```text
CONDITIONAL_GO
```

with the condition explicitly stored in project state.


# 12. AUTHORITATIVE PRODUCTION-FIRST OVERRIDE

For validated micro-SaaS, the Human BUILD decision authorizes implementation
through initial production deployment.

Authoritative flow:

```text
DEMAND VALIDATION
↓
HUMAN: BUILD
↓
AI BUILDS MVP
↓
AI RUNS PRODUCTION READINESS
↓
AI DEPLOYS TO PRODUCTION
↓
AI RUNS PRODUCTION SMOKE TEST
↓
HUMAN: KEEP / FIX / ROLLBACK
```

Therefore:

```text
initial production deploy after approved BUILD = AUTO IMPLEMENTATION
```

It is NOT a separate pre-deploy `HUMAN_REQUIRED` business gate.

Human approval is still required for:

```text
BUILD
pricing
solution direction
paid budget
major scope change
major migration
scale / kill
```

If a deployment includes a new destructive/high-risk migration not covered by the
approved MVP scope, that specific deployment becomes `HUMAN_REQUIRED`.

---

# 13. GLOBAL FOUNDATION LAYERS

Before/alongside projects, the suite may use:

```text
botslave-platform-foundation
saas-portfolio-learning
```

These are global capabilities, not Stage 11/12.

Per-project stage count remains 10.

---

# 14. CONDITIONAL GO CONTRACT

When Stage 04 returns `CONDITIONAL_GO`, store explicit conditions:

```yaml
competition:
  verdict: CONDITIONAL_GO
  conditions:
    - prove_low_cost_channel
    - avoid_specific_paid_channel
```

Downstream stages must preserve and test those conditions.

A `CONDITIONAL_GO` without explicit conditions is invalid.
