---
name: saas-portfolio-learning
description: Cross-project portfolio memory for the SaaS skill suite. Stores anonymized/normalized benchmarks from previous SaaS experiments such as market CPM/CPC/CAC, activation, retention, pricing, channels, failed tests, winning tests, and deployment outcomes. Feeds future research and forecasts while keeping forecast vs actual data separate.
---

# SaaS Portfolio Learning

> Every SaaS experiment should make the next one smarter.

This is a global feedback layer, not a numbered project stage.

---

# 1. STORE

Maintain normalized history:

```text
pain-history
market-benchmarks
acquisition-benchmarks
pricing-tests
activation-benchmarks
retention-benchmarks
failed-tests
winning-tests
deployment-registry
```

---

# 2. ACQUISITION BENCHMARK EXAMPLE

```yaml
market_benchmark:
  country: PL
  channel: META
  icp: accountants
  samples: 7

  actual_cpm:
    p25:
    median:
    p75:

  actual_cpc:
    median:

  actual_cac:
    median:

  updated_at:
```

Only actual campaign data belongs in `actual_*`.

Research estimates belong in `forecast_*`.

---

# 3. FORECAST CALIBRATION

Before a new market forecast:

```text
Public market research
+
Relevant Botslave historical benchmarks
↓
Forecast
```

After real traffic:

```text
Forecast
vs
Actual
↓
Calibration record
```

Track forecast error.

---

# 4. LEARNING PRIORITY

Prefer highly relevant samples:

```text
same country
same ICP
same channel
similar ARPA
similar funnel
similar product category
```

Do not over-generalize across unrelated SaaS categories.

---

# 5. FAILURE MEMORY

Store failed experiments with reason:

```text
pain weak
audience too small
CPM too high
CTR weak
landing conversion weak
activation weak
retention weak
API infeasible
pricing rejected
competition too strong
```

Avoid repeating known bad tests without a changed hypothesis.

---

# 6. OUTPUT

```text
saas-portfolio/
├── market-benchmarks.json
├── acquisition-benchmarks.json
├── pricing-benchmarks.json
├── retention-benchmarks.json
├── failed-tests.json
├── winning-tests.json
└── deployment-registry.json
```
