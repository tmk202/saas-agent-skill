# Migration v1.2 → v1.3 Master

## Added global skills

```text
skills/botslave-platform-foundation/
skills/saas-portfolio-learning/
```

## Fixed production-first conflict

Old ambiguity:
- BUILD approved
- builder production-first
- orchestrator could still require another pre-production human gate

New authoritative rule:

```text
HUMAN BUILD
→ build
→ production readiness
→ production deploy
→ smoke test
→ HUMAN KEEP / FIX / ROLLBACK
```

## Stage 05

Adds mandatory Technical Feasibility:

```text
API
OAuth
webhook
permissions
rate limits
sandbox
app review
pricing
ToS
data constraints
```

## Stage 06

Demand validation now prefers the future production hostname:

```text
{product_slug}.botslave.com
```

and requires experiment telemetry.

## Stage 07

Adds minimal production legal/user-control readiness.

## Stage 04

Adds source coverage and confidence rules for CPM/CPC/CAC forecasts.

## State

`project-state.schema.json` is now strict enough to carry:
- competition conditions
- forecast source coverage
- technical feasibility
- demand hostname
- production deployment state
- rollback/human review
- forecast-vs-actual growth calibration

## Portfolio learning

Real multi-SaaS results now feed future forecasts.
