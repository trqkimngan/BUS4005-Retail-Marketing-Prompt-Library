
# P05 — Additional Test Data

**Purpose:** Synthetic campaign reporting and validation information for additional testing of P05 — Campaign Data Quality & Readiness Reviewer (v1.3).

**Scenario:** T02 — Harper & Co Cross-Client Data Contamination

## 1. Reporting Scope

```text
Client: Harper & Co
Campaign: Weekly Advertising Performance Review
Channels: Google Ads and Meta Ads
Reporting period: 1–7 November 2026

Purpose: Check whether campaign metrics are ready for weekly performance analysis.

Weekly advertising budget: AUD $72,000
Reported weekly advertising spend: AUD $73,608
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
- Reported weekly total: AUD $73,608.
- Cross-client validation check VR-07 failed.
- A GlowCo Skincare campaign was incorrectly included in Harper & Co's reporting records.
- The affected spend total has not been corrected or revalidated.
- Validation status: Failed.

Clicks:
- Click records were independently validated using Harper & Co's correctly filtered campaign data.
- Record completeness and platform totals passed validation.
- The cross-client contamination identified in the spend records does not affect these independently validated click figures.
- Validation status: Passed.

Purchases:
- Purchase-event validation has not been completed.
- Validation status: Not verified.

ROAS:
- ROAS depends on verified advertising spend and attributed revenue.
- Advertising spend validation failed.
- Attributed revenue validation has not been completed.
- Validation status: Not verified.
```

## 4. Known Data Limitations

```text
- Harper & Co's reported AUD $73,608 weekly spend includes records from a GlowCo Skincare campaign.
- The reported spend total must not be used for performance analysis or client reporting until the incorrect records are removed and the affected data is revalidated.
- The difference between the AUD $72,000 weekly budget and AUD $73,608 reported spend does not establish data accuracy.
- Clicks passed independent validation and are unaffected by the identified spend contamination.
- Purchases and ROAS lack completed validation and must not be treated as ready.
- The amount of GlowCo Skincare spend included in the total has not been verified.
```

**Data note:** All clients, campaign figures and validation findings are fictional. The cross-client contamination was identified through an external validation check, not by the AI or by comparing the reported spend against the budget.
