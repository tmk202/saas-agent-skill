---
name: solution-opportunity-design
description: Turns approved pain/workflow/market/competition gaps into focused SaaS solution directions, defining wedge, value proposition, workflow transformation, MVP boundary, integrations, AI role, technical risk, pricing hypotheses, and human-selectable concepts.
---

# Solution Opportunity Design

Do not produce a giant platform. Produce the smallest valuable workflow transformation.

Generate 3–5 directions. Each includes:

```text
target user
trigger
input
workflow
automation
output
measurable outcome
wedge
required integrations
AI role: CORE / HELPER / NOT_NEEDED
technical risk
distribution fit
pricing hypothesis
```

## MVP rule

Solve **one painful workflow end-to-end**. Avoid dashboard-first scope inflation.

## Pricing hypotheses

Consider per-seat, usage-based, workspace, outcome-based, flat monthly or hybrid. This stage proposes; it does not finalize.

## Human gate

Human selects solution direction, MVP wedge and pricing hypothesis to test.


# Technical Feasibility — REQUIRED BEFORE SOLUTION APPROVAL

Every shortlisted solution must be checked for feasibility before the human
commits to it.

Research:

```text
required APIs
public/private API availability
OAuth/auth model
webhooks
data access
write permissions
rate limits
sandbox availability
app review / approval
API pricing
usage cost
integration ToS
data/privacy constraints
implementation complexity
failure modes
vendor dependency risk
```

Normalize:

```yaml
technical_feasibility:
  required_integrations:
    - name:
      api_available: true | false | NOT_VERIFIED
      oauth:
      webhooks:
      required_scopes:
      rate_limits:
      sandbox:
      approval_required:
      pricing:
      tos_constraints:
      risk:

  overall:
    status: FEASIBLE | CONDITIONAL | BLOCKED
    score:
    confidence:
```

Hard rule:

```text
IF feasibility.status == BLOCKED
THEN solution cannot be recommended for BUILD
```

If critical API availability is unknown:

```text
RESEARCH MORE
```

Do not assume an integration exists because a product has a website.

The Human Solution Gate must include:

```text
business attractiveness
technical feasibility
integration risks
estimated implementation complexity
```
