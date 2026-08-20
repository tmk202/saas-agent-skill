# SaaS Agent Skill Suite

A full AI-agent workflow for discovering, validating, building, launching, and scaling SaaS products.

## Core principle

**AI decides implementation. Human decides business.**

The agent automates research, scoring, coding, QA, analytics, and iteration, but stops for human approval before choosing the core pain, ICP, market/country, solution, pricing, MVP build, production publish, material paid budget, or scale/kill decisions.

## 10-skill workflow

```text
01 pain-opportunity-research
02 customer-workflow-research
03 market-country-validation
04 competition-alternative-intelligence  ← includes market ad competition + CPM/CAC pressure
05 solution-opportunity-design
06 demand-validation-engine
07 ai-saas-builder
08 launch-growth-engine
09 product-analytics-retention
10 scale-operations-engine
```

Controlled by `skills/saas-orchestrator`.

## End-to-end

```text
DISCOVER
Pain → ICP/Workflow → Market/Country → Competition → Human GO

VALIDATE
Solution directions → Human selects → Landing/Pricing/Fake-door/Outreach → Human BUILD / ITERATE / KILL

BUILD
AI SaaS Builder → staging → QA → Human PUBLISH

GROW
Launch/Distribution → Activation → Retention → Churn → Experiments

SCALE
Pricing / Expansion / Reliability / Security / Operations → Human SCALE / HOLD / KILL
```

## Start

```text
Use `saas-orchestrator`.
Start a new SaaS project from Stage 01.
Research pain opportunities and stop at every Human Decision Gate.
Do not continue until I approve the current decision.
```


## Production-First Micro-SaaS Policy

Default umbrella domain:

```text
botslave.com
```

Each validated SaaS should receive a production subdomain:

```text
{product-slug}.botslave.com
```

Examples:

```text
leads.botslave.com
invoice.botslave.com
reply.botslave.com
```

For small SaaS products, the default build flow is:

```text
Validated MVP
→ Build
→ Production deploy
→ Production smoke test
→ Human review
```

A separate staging environment is optional, not mandatory.

The agent must still support rollback and must never deploy destructive schema/data
changes without a safe migration plan.


## Stage 04 now includes Acquisition Competition

Stage 04 does not only ask:

```text
Who are the SaaS competitors?
```

It also asks:

```text
How expensive will it be to buy this ICP's attention in this market?
```

Outputs include:

```text
Auction Pressure Score
Audience Capacity
Advertiser Density
Meta CPM planning range
Google CPC planning range
CAC scenarios
Paid dependency
Alternative distribution opportunities
```

The forecast is a planning range, not a guaranteed CPM.


# v1.3 Master Additions

Global skills:

```text
botslave-platform-foundation
saas-portfolio-learning
```

Per-project workflow remains 10 stages.

Major corrections:

```text
BUILD approval authorizes initial production deployment
Stage 05 includes Technical Feasibility
Stage 06 validates demand on the future botslave.com subdomain
Stage 07 includes minimal production legal/user-control readiness
Stage 04 forecasts expose source coverage and confidence
Project state schema is strict
Cross-SaaS benchmarks feed future forecasts
```
