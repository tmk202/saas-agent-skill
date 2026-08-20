# Market Ad Competition & CPM Forecast Contract

## Purpose

Estimate paid acquisition difficulty before building/scaling a SaaS in a market.

## Required outputs

```text
Product Competition Score
Auction Pressure Score
Audience Capacity
Advertiser Density
Meta CPM forecast range
Google CPC forecast range
CAC scenario range
Paid dependency
Alternative distribution channels
Confidence
Timestamp
```

## Rule

Forecasts must be ranges.

```text
LOW / BASE / HIGH
```

Do not present exact future CPM/CAC as fact.

## Formula chain

```text
CPM
→ impressions
→ CTR
→ clicks
→ landing conversion
→ activated user
→ paid conversion
→ CAC
```

Every assumption must be explicit.

## Geographic arbitrage

Compare:

```text
Demand
Product competition
Auction pressure
Audience capacity
Expected CAC
ARPA
```

between target countries.

A market with slightly lower demand can still be more attractive when acquisition
economics are materially better.
