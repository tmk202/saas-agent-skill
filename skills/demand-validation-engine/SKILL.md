---
name: demand-validation-engine
description: Pre-build SaaS validation. Creates positioning, landing/pricing pages, waitlist/demo/fake-door flows, interview/outreach tests and evidence thresholds, measures behavioral demand signals, and returns BUILD / ITERATE / KILL before large MVP development.
---

# Demand Validation Engine

> Code is not validation.

## Validation assets

```text
landing page
pricing page
interactive mock
waitlist
demo request
fake-door CTA
email capture
outreach sequence
interview script
ad/community creative
```

Do not mislead people about unavailable functionality.

## Message

```text
Pain → Outcome → Mechanism → Reason to believe → Offer → CTA
```

## Signals

Qualified signup, demo request, reply rate, booked meeting, waitlist conversion, pricing interaction, deposit/preorder when ethically and operationally appropriate, interview willingness, channel CAC proxy.

Behavior beats stated preference.

## Threshold rule

Do not use a universal number such as "10% signup = validated". Before each test define audience quality, channel, sample size, expected baseline, success/failure threshold and duration.

## Output

Test design, assets, traffic plan, results, signal quality, objections, pricing signal and `BUILD / ITERATE / KILL`.

## Human gate

Human decides BUILD MVP, ITERATE TEST or KILL.


# Domain / Product Slug Signal

When useful during validation, test a candidate product name/slug and record:

```text
preferred_product_slug
```

The downstream builder should prefer:

```text
{preferred_product_slug}.botslave.com
```

but must ask the user if the production hostname remains ambiguous.


# Botslave Demand Validation Deployment

Demand validation should use the future production hostname whenever possible.

Flow:

```text
Solution selected
↓
choose/confirm product_slug
↓
{product_slug}.botslave.com
↓
deploy landing/pricing/fake-door experiment
↓
collect real behavior
↓
if BUILD approved:
reuse the same hostname for MVP
```

Do not unnecessarily move from a temporary test domain to a different production
domain.

## Required Experiment Telemetry

Every validation session should capture when legally/technically appropriate:

```text
experiment_id
visitor source
UTM source
UTM medium
UTM campaign
country
language
landing_variant
price_variant
CTA event
signup / demo / waitlist event
timestamp
```

Output:

```yaml
demand_experiment:
  hostname:
  experiment_id:
  traffic_sources: []
  variants: []
  results:
```

## Domain Decision

If the product slug is not already approved:

```text
HUMAN_REQUIRED
```

Once approved, reuse it downstream unless explicitly changed.
