---
name: product-analytics-retention
description: Defines SaaS product event taxonomy, activation, funnels, cohorts, retention, churn, feature usage, qualitative feedback and prioritized experiments based on user behavior instead of vanity metrics.
---

# Product Analytics + Retention

Ask:

```text
Did users reach value?
Did they return?
Did they pay?
Why did they leave?
```

## Events

Examples: signup, workspace_created, integration_connected, first_core_action, first_success, activation, invite_sent, usage milestone, trial_started, paid, cancelled, churn_reason.

## Activation

Define activation as a meaningful product outcome, not login.

## Funnel

```text
Visit → Signup → Onboarding → Setup → First Value → Activated → Repeated Value → Paid
```

## Retention

Use D1/D7/D30, weekly or monthly cohorts according to the natural product cycle. Also analyze account/revenue/feature retention.

## Churn

Combine cancellation reason with actual behavior. Segment activated-not-paid, power users, early churn, failed onboarding and high-intent non-converters for interviews.

## Output

Activation, cohorts, churn diagnosis, segments, top friction, top value moments, experiment backlog and `ITERATE / HOLD / SCALE / KILL`.

Major roadmap and kill/scale decisions remain human-controlled.
