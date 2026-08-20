# Usage Prompts

## Start from zero

```text
Use `saas-orchestrator`.

Start a new SaaS project from Stage 01 — Pain Opportunity Research.

Find repeated, expensive, frustrating workflows that software/AI can realistically improve.
Do not search for generic "SaaS ideas".

At every major business decision:
- show 3–5 options
- score them
- explain upside / risk
- recommend one
- STOP and wait for me
```

## Resume

```text
Use `saas-orchestrator`.
Read project state and resume from current_stage.
Do not rerun approved stages unless an upstream dependency changed.
```

## Existing idea

```text
Use `saas-orchestrator`.

Idea:
[idea]

Reverse-map it into ICP, pain, workflow, alternatives, market, willingness to pay and distribution.
Treat the idea as a hypothesis.
Do not build until demand validation is approved.
```


## Production-first command

```text
Use `saas-orchestrator`.

For validated micro-SaaS products, use production-first deployment.

Umbrella domain:
botslave.com

Default hostname:
{product-slug}.botslave.com

Do not require staging unless there is a concrete safety reason.

After build:
- deploy production
- run smoke tests
- verify monitoring
- rollback automatically only when data-safe
- show me the live URL
```


## v1.3 Master Execution Rules

```text
Use `saas-orchestrator`.

Also use:
- `botslave-platform-foundation` for shared infrastructure
- `saas-portfolio-learning` for cross-project benchmarks

Important:
1. Stage 04 must research both product competition and paid acquisition pressure.
2. Stage 05 must verify technical/API feasibility before solution approval.
3. Stage 06 should use `{product_slug}.botslave.com`.
4. Human BUILD approval authorizes building and the initial production deploy.
5. After deploy, run smoke tests and show KEEP / FIX / ROLLBACK.
6. Do not add a redundant pre-production publish gate for the initial approved MVP.
7. Feed real CPM/CPC/CAC/activation/retention results back into portfolio learning.
```
