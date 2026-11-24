
# P03 — Campaign KPI & Measurement Readiness Test Data

**Purpose:** Synthetic campaign information for testing P03 — Campaign KPI & Measurement Readiness Checker.

**Scenario:** T01 — GlowCo Skincare Campaign KPI Review


## 1. Campaign Objectives

```text
Client: GlowCo Skincare
Campaign: Online Sales Campaign
Channels: Google Ads and Meta Ads

Objective 1: Increase online purchases through digital advertising.
Objective 2: Improve advertising revenue efficiency.
```

## 2. Proposed KPIs

```text
- Purchases — Objective 1; target: 120 per month.
- CTR — Objective 1; target: 3%.
- ROAS — Objective 2; target: 3.0.
```

## 3. Agency-Approved KPI List

```text
- Purchases: Number of tracked completed purchases.
  Required data: purchase_count.

- CTR: Click-through rate.
  Required data: clicks, impressions.

- ROAS: Advertising revenue divided by advertising spend.
  Required data: attributed_revenue, ad_spend.

- CPC: Cost per click.
  Required data: ad_spend, clicks.
```

## 4. Available Data Columns

```text
campaign_id
platform
reporting_date
impressions
clicks
ad_spend
attributed_revenue
```

**Data note:** No `purchase_count` field or verified alternative purchase-event data is currently available.
