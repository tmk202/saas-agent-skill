---
name: competition-alternative-intelligence
description: SaaS competition, alternatives, and paid-acquisition market intelligence skill. Maps direct competitors, adjacent tools, manual workarounds, pricing, reviews, switching friction, differentiation, local market saturation, advertising intensity, auction pressure, channel competition, and produces an estimated CPM/CPC/CAC pressure range with confidence before GO/NO-GO.
---

# Competition + Alternative + Acquisition Intelligence

> A SaaS market can have a real pain and still be unattractive if customer acquisition is structurally too expensive.

This skill therefore evaluates two different kinds of competition:

```text
A. PRODUCT COMPETITION
B. ACQUISITION COMPETITION
```

They must not be treated as the same thing.

---

# 1. INPUT

Required:

```text
Approved pain
Approved ICP
Approved workflow
Approved target market/country
Candidate SaaS category / solution space
```

Optional:

```text
Target ARPA
Expected gross margin
Target CAC
Expected payback period
Preferred acquisition channels
```

---

# 2. TRACK A — PRODUCT COMPETITION

Map:

```text
1. Direct SaaS competitors
2. Adjacent software
3. Manual alternatives
4. Automation platforms
5. AI substitutes
6. Internal / in-house tools
7. Pricing / packaging
8. Review / complaint gaps
```

Do not ask only:

```text
How many competitors exist?
```

Ask:

```text
Why does the user still complain?
What is hard to replace?
What wedge is still open?
```

---

# 3. PRODUCT COMPETITION SIGNALS

Research:

```text
brand dominance
market concentration
pricing compression
feature parity
integration depth
switching cost
user satisfaction
review density
local-language coverage
local support
API / ecosystem moat
data moat
network effects
```

---

# 4. REVIEW GAP MINING

Mine:

```text
G2
Capterra
Reddit
app marketplaces
Chrome reviews
community discussions
support forums
```

Look for:

```text
too expensive
too complex
poor onboarding
missing integration
bad AI
slow workflow
unreliable output
poor reporting
no API
weak local language
poor local support
```

Normalize to:

```yaml
gap:
  complaint:
  frequency:
  severity:
  affected_icp:
  willingness_to_switch:
  opportunity:
```

---

# 5. PRODUCT COMPETITION DIFFICULTY /100

Higher = harder.

Suggested weights:

```text
Brand dominance             15
Feature parity              10
Switching cost              15
Distribution strength       10
Pricing pressure            10
Review satisfaction         10
Integration moat            10
Data moat                    8
Network effect               7
Local-market coverage        5
```

Output:

```text
0–30   LOW
31–55  MANAGEABLE
56–75  HIGH
76–100 VERY HIGH
```

---

# 6. TRACK B — PAID ACQUISITION COMPETITION

This track estimates how expensive it may be to buy attention in the selected market.

Do not equate:

```text
many competitors
=
high CPM
```

Instead estimate auction pressure from multiple signals.

Research channel-by-channel:

```text
Meta
Google Search
TikTok
LinkedIn
Reddit
YouTube
other ICP-relevant channels
```

Not every SaaS should use every channel.

---

# 7. PAID ACQUISITION SIGNALS

## Meta / Paid Social

Look for:

```text
number of active competitor advertisers
ad longevity
creative refresh frequency
number of simultaneous creatives
large incumbent brands
audience overlap
vertical advertiser density
local market audience size
retargeting intensity proxies
seasonality
```

## Google Search

Look for:

```text
commercial keyword density
keyword CPC
advertiser competition
SERP ad saturation
brand bidding
high-intent query volume
local-language keyword depth
```

## LinkedIn

Look for:

```text
ICP seniority
job-title narrowness
company-size targeting
B2B advertiser density
enterprise SaaS competition
audience size
```

## TikTok / Reddit / YouTube

Look for:

```text
creative saturation
category maturity
competitive advertiser presence
audience-native fit
organic-to-paid opportunity
creator competition
```

---

# 8. MARKET AUDIENCE CAPACITY

A small country can have:

```text
low absolute advertiser count
```

but still:

```text
high auction pressure
```

because the reachable ICP pool is tiny.

Estimate:

```text
target companies
target seats / users
reachable audience
monthly active reachable pool
channel audience overlap
frequency pressure
```

Output:

```yaml
audience_capacity:
  estimated_icp_pool:
  estimated_reachable_pool:
  concentration:
  saturation_risk:
```

---

# 9. ADVERTISER DENSITY

Calculate a normalized proxy:

```text
Advertiser Density
=
Relevant Active Advertisers
÷
Reachable ICP Pool
```

Do not present this as an exact auction formula.

Use it as a comparative signal between markets.

Example:

```text
Germany:
120 relevant advertisers
large ICP pool
→ density MEDIUM

Czechia:
35 relevant advertisers
small ICP pool
→ density HIGH
```

This is why raw competitor count is insufficient.

---

# 10. AUCTION PRESSURE SCORE /100

Suggested weighting:

```text
Relevant advertiser density    20
Incumbent ad intensity         15
Search CPC pressure            15
Audience scarcity              15
Creative saturation            10
Brand bidding / SERP pressure  10
Seasonality                     5
Retargeting/frequency risk      5
Channel concentration           5
```

Interpretation:

```text
0–30   LOW PRESSURE
31–50  MODERATE
51–70  HIGH
71–85  VERY HIGH
86–100 EXTREME
```

---

# 11. CPM FORECAST

The skill may forecast a **range**, never a false precise CPM.

Example:

```yaml
meta_cpm_forecast:
  market: DE
  audience: B2B SMB owners
  estimated_range:
    low:
    base:
    high:
  currency:
  confidence: MEDIUM
```

The estimate should combine:

```text
market/country baseline
vertical pressure
audience scarcity
competitor ad intensity
seasonality
placement/channel
campaign objective
historical internal data when available
```

Output:

```text
LOW CASE
BASE CASE
HIGH CASE
```

Never:

```text
Expected CPM = exactly $18.43
```

unless based on actual campaign data.

---

# 12. CPC / CAC PRESSURE

When possible estimate:

```text
CPM range
CTR assumption range
CPC range
LP conversion range
signup / lead conversion
trial activation
paid conversion
```

Then construct acquisition scenarios.

Example:

```text
CPM
↓
CTR
↓
CPC
↓
Landing conversion
↓
Signup / Demo
↓
Activated user
↓
Paid customer
↓
CAC
```

This is a forecast, not measured CAC.

---

# 13. UNIT ECONOMICS PRE-CHECK

If pricing hypothesis exists:

```text
ARPA
gross margin
expected lifetime / retention assumption
```

compare with forecast CAC.

Calculate scenario:

```text
CAC Payback
=
Forecast CAC
÷
Monthly Gross Profit per Customer
```

Classify:

```text
ATTRACTIVE
TESTABLE
RISKY
UNATTRACTIVE
```

Do not approve scale economics from assumptions alone.

---

# 14. CHANNEL COMPETITION MATRIX

Output:

| Channel | ICP Fit | Competition | Cost Pressure | Speed to Learn | Recommendation |
|---|---|---|---|---|---|
| Google Search | HIGH | HIGH | HIGH | FAST | TEST |
| LinkedIn | HIGH | VERY HIGH | VERY HIGH | FAST | LIMITED TEST |
| Meta | MEDIUM | MEDIUM | MEDIUM | FAST | TEST |
| Reddit | HIGH | LOW | LOW/MEDIUM | MEDIUM | STRONG |
| SEO | HIGH | HIGH | Time cost | SLOW | LONG-TERM |

Do not force paid media if organic/outbound has superior economics.

---

# 15. ORGANIC / OUTBOUND OFFSET

High CPM does not automatically mean NO-GO.

A market can still be attractive if:

```text
SEO gap
community access
cold outbound
integration marketplace
partner channel
founder-led sales
viral loop
product-led referral
```

can reduce dependence on paid acquisition.

Output:

```yaml
paid_dependency:
  level: LOW | MEDIUM | HIGH

alternative_distribution:
  - channel:
    expected_strength:
```

---

# 16. MARKET COMPARISON

If multiple countries were shortlisted earlier, compare acquisition pressure.

Example:

```text
Germany
Product demand: HIGH
Product competition: HIGH
Auction pressure: VERY HIGH
Forecast paid CAC: HIGH

Czechia
Product demand: MEDIUM/HIGH
Product competition: LOW/MEDIUM
Auction pressure: MODERATE
Forecast paid CAC: LOWER

Poland
...
```

This allows geographic arbitrage based not only on SaaS competition but also acquisition economics.

---

# 17. COMPETITIVE WEDGE

A viable wedge can be:

```text
specific ICP
specific workflow
local language
country
integration
speed
simplicity
AI automation
lower setup burden
pricing model
distribution channel
```

The best wedge ideally improves both:

```text
PRODUCT DIFFERENTIATION
+
DISTRIBUTION ECONOMICS
```

---

# 18. OUTPUT SCORECARD

Produce:

```yaml
competition_intelligence:

  product_competition:
    score:
    difficulty:
    direct_competitors:
    major_gaps:

  acquisition_competition:
    auction_pressure_score:
    pressure:
    audience_capacity:
    advertiser_density:

  paid_forecast:
    meta_cpm:
      low:
      base:
      high:
      confidence:

    google_cpc:
      low:
      base:
      high:
      confidence:

    forecast_cac:
      low:
      base:
      high:
      confidence:

  distribution:
    paid_dependency:
    best_channels:
    alternative_channels:

  economics:
    expected_payback:
    classification:

  wedge:
  why_now:
  verdict:
```

---

# 19. VERDICT

Possible:

```text
GO
CONDITIONAL_GO
NO_GO
RESEARCH_MORE
```

Examples:

### GO

```text
Strong pain
manageable product competition
reasonable acquisition pressure
clear wedge
multiple distribution channels
```

### CONDITIONAL_GO

```text
Strong product opportunity
but paid auction is expensive
→ must prove outbound / SEO / partnerships first
```

### NO_GO

```text
weak differentiation
+
high switching cost
+
extreme auction pressure
+
poor expected economics
```

---

# 20. HUMAN GATE

Present:

```text
================================
MARKET COMPETITION DECISION
================================

Market:
Germany

Product Competition:
68/100 — HIGH

Paid Auction Pressure:
79/100 — VERY HIGH

Meta CPM Forecast:
Low: ...
Base: ...
High: ...
Confidence: MEDIUM

Google CPC:
...

Forecast CAC:
...

Likely Best Channels:
1. ...
2. ...
3. ...

Wedge:
...

Recommendation:
CONDITIONAL GO

Why:
...

Choose:
[A] GO
[B] CONDITIONAL GO
[C] CHANGE MARKET
[D] RESEARCH MORE
[E] NO-GO
```

STOP.

The agent must not continue to Solution Design until the human approves the verdict.

---

# 21. FRESHNESS

Paid acquisition data changes quickly.

Timestamp:

```text
ad density
CPC
CPM assumptions
seasonality
audience size
competitor ad activity
```

Before a paid launch or material budget increase, refresh acquisition intelligence.

---

# 22. IMPORTANT LIMITATION

CPM cannot be known in advance with certainty.

The real auction depends on:

```text
creative
objective
optimization event
account quality/history
bid strategy
audience
placement
season
day
competition
conversion data
```

Therefore:

> Research produces a **planning range**.  
> The first real campaign produces the **actual market CPM/CPC/CAC baseline**.


# Forecast Source Coverage — REQUIRED

Every acquisition forecast must expose source coverage:

```yaml
source_coverage:
  competitor_ads:
    status: VERIFIED | PARTIAL | NOT_VERIFIED
    sources: []

  search_cpc:
    status:
    sources: []

  audience_size:
    status:
    sources: []

  channel_baseline:
    status:
    sources: []

  botslave_internal_history:
    status:
    sample_count:
```

Forecast confidence must reflect source coverage.

If no reliable CPM/CPC evidence exists:

```text
CPM = NOT_VERIFIED
```

or produce a very broad hypothesis range explicitly labeled:

```text
LOW_CONFIDENCE_HYPOTHESIS
```

Do not invent narrow ranges.

## Naming

Stage 04 output should call CPM/CPC/CAC values:

```text
PRE-TEST FORECAST
```

Actual values only come from real campaign/traffic data.

Stage 04 CAC is a scenario model and must remain lower-confidence than actual CAC.
