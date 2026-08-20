---
name: market-country-validation
description: Validates SaaS Pain × ICP × Market/Country using local demand, ICP density, purchasing power, SaaS buying behavior, distribution, competition opportunity, localization gap, billing friction, regulation, support complexity, and geographic arbitrage.
---

# Market / Country Validation

Unit of opportunity:

```text
Pain × ICP × Market
```

## Score /100

```text
Local pain demand              15
ICP density                    10
Purchasing power / ARPA        10
SaaS buying behavior           10
Competition opportunity        10
Distribution reachability      10
Localization advantage          8
Payment / billing feasibility   7
Regulation / privacy            7
Support complexity              5
Market growth                   4
Expansion potential             4
```

Research local language, local competitors, pricing expectations, payment behavior and relevant regulation.

## Geographic arbitrage

Look for:

```text
pain proven elsewhere
+
weak local-language/workflow solution
+
manageable competition
```

## Output

Top 3–5 markets with score, confidence, ICP density proxy, price potential, channels, localization, regulation, competition and WHY NOW.

## Human gate

User chooses market/country. Do not silently select top score.


# Acquisition Context for Stage 04

For each shortlisted market, also produce enough context for acquisition competition research:

```yaml
acquisition_context:
  target_icp:
  estimated_icp_density:
  primary_language:
  likely_paid_channels:
  likely_organic_channels:
  local_search_terms:
  target_arpa_range:
```

Do not make the final CPM verdict in this stage.

Pass this context to `competition-alternative-intelligence`.
