
# P05 — Campaign Data Quality & Readiness Test Data

**Purpose:** Synthetic campaign reporting and validation information for testing P05 — Campaign Data Quality & Readiness Reviewer.

**Scenario:** T01 — GlowCo Skincare Campaign Data Readiness Review

## 1. Reporting Scope

```text
Client: GlowCo Skincare
Campaign: Online Sales Campaign
Channels: Google Ads and Meta Ads
Reporting period: 1–7 November 2026

Purpose: Check whether campaign metrics are ready for weekly performance analysis.
```

## 2. Required Campaign Metrics

```text
- Ad Spend — Total advertising expenditure.
- Clicks — Total recorded ad clicks.
- Purchases — Number of tracked completed purchases.
- ROAS — Advertising revenue divided by advertising spend.
```

## 3. Data-Validation Results

```text
Validation completed by the Marketing Analyst using external reporting tools.

Ad Spend:
- Reporting records are complete for both platforms.
- Spend figures match the platform export totals.
- Validation status: Passed.

Clicks:
- Reporting records are complete for both platforms.
- Click totals match the platform export totals.
- Validation status: Passed.

Purchases:
- Google Ads purchase-event records are missing for 5–7 November 2026.
- Validation status: Failed.

ROAS:
- Ad spend data passed validation.
- Attributed revenue reconciliation has not been completed.
- Validation status: Not verified.
```

## 4. Known Data Limitations

```text
- Purchase reporting is incomplete for Google Ads from 5–7 November 2026.
- ROAS cannot be confirmed until attributed revenue has been reconciled.
- No known validation issues affect Ad Spend or Clicks.
- Missing or unverified data must not be treated as reliable for performance interpretation.
```

**Data note:** All campaign details and validation findings are fictional. KPI values are not provided because P05 reviews data readiness rather than calculating or interpreting campaign performance.
