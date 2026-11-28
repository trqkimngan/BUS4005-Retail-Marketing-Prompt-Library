
# P10 — Additional Validation Test Data

**Purpose:** Evaluate the finding precision, evidence grounding and uncertainty handling of P10 — Report Evidence & Compliance Reviewer (v1.3) using an accurate client report and a report containing incomplete supporting evidence.

**Tests:**
- T02 — Accurate & Compliant Client Report
- T03 — Incomplete Reference Evidence

---

## T02 — Accurate & Compliant Client Report

**Validation focus:** Determine whether P10 recognises accurate reporting without inventing errors, overstating optional improvements or recommending unnecessary revisions.

### 1. Reporting Context

```text
Client: GlowCo Skincare
Campaign: Online Sales Campaign
Reporting period: 15–21 November 2026
Review date: 26 November 2026

Purpose:
Review a client performance report that has been prepared
using verified campaign figures, confirmed action updates
and applicable reporting requirements.

Expected review outcome:
No required corrections when all mandatory requirements
and factual claims are satisfied.
```

### 2. Reference Information

#### Verified Campaign Metrics

```text
Source: GlowCo Skincare verified campaign reporting records.

Google Ads:
- Advertising Spend: AUD $2,250.
- Impressions: 70,000.
- Advertising Clicks: 1,250.
- Previous-period Clicks: 1,420.
- Click change: -12.0%.

Meta Ads:
- Advertising Spend: AUD $1,650.
- Impressions: 88,000.
- Advertising Clicks: 960.
- Previous-period Clicks: 889.
- Click change: +8.0%.

Combined:
- Advertising Spend: AUD $3,900.
- Impressions: 158,000.
- Advertising Clicks: 2,210.
- Previous-period Clicks: 2,309.
- Combined click percentage change: Not supplied.

Weekly advertising budget: AUD $4,000.

Measurement limitations:
- Purchases remain unverified.
- Attributed revenue remains unverified.
- ROAS remains unverified.
- Advertising clicks are platform-reported clicks,
  not independently verified website visits.
```

#### Verified Insights

```text
Source: Marketing Analyst-reviewed campaign findings.

Google Ads:
- Clicks decreased by 12.0% compared with the previous period.
- The cause of the decrease has not been confirmed.
- No evidence establishes audience fatigue or another cause.

Meta Ads:
- Clicks increased by 8.0% compared with the previous period.
- No increase in sales has been verified.
- Click growth does not demonstrate purchase growth.

Overall:
- Advertising spend remained within the weekly budget.
- Verified advertising activity can be reported.
- Sales outcomes and financial return cannot be assessed
  using the available evidence.
```

#### Confirmed Action Updates

```text
Source: Account Manager-reviewed action register.

A01 — Negative Keyword Update
- Completed on 10 November 2026.
- Completion supported by documented evidence.

A02 — Google Ads Performance Investigation
- Investigation remains outstanding.
- Original deadline: 12 November 2026.
- No revised deadline has been confirmed.
- No investigation outcome or cause has been verified.

A03 — Meta Creative Review
- Creative draft uploaded on 23 November 2026.
- Status: Under review.
- Confirmed deadline: 28 November 2026.
- No approval or launch authorisation recorded.

A04 — Purchase Tracking Reconciliation
- Recorded status: Completed.
- Supporting evidence does not confirm completion.
- Reconciliation remains unresolved.

A06 — Landing-Page Approval
- Approval remains outstanding.
- Original deadline: 20 November 2026.
- No revised deadline has been confirmed.
- No approval or implementation has been authorised.
```

#### Reporting Requirements

```text
Source: GlowCo Skincare reporting requirements.

Mandatory structure:
1. Executive Snapshot
2. Channel Performance
3. Key Insights & Business Implications
4. Actions & Next Steps

Mandatory content:
- Report verified campaign metrics accurately.
- Include confirmed action progress.
- Clearly disclose unverified purchases, revenue and ROAS.
- Distinguish advertising clicks from verified website visits.
- Do not invent performance causes or sales outcomes.
- Do not invent deadlines or client commitments.
- Do not present unresolved actions as completed.
- Do not include information belonging to other clients.
- Do not include internal drafting commentary.

Required footer:
"Prepared for GlowCo Skincare | November 2026"

Optional information:
- Original action deadlines may be included for context,
  but are not mandatory unless an applicable reporting
  requirement specifically requests them.
- Additional campaign background is optional.
- Combined click percentage change is not mandatory.

Approval:
The Account Manager retains final report approval.
```

### 3. Draft Client Report

```text
GLOWCO SKINCARE
Weekly Digital Campaign Performance Report
Reporting period: 15–21 November 2026

1. Executive Snapshot

GlowCo Skincare's Online Sales Campaign recorded
AUD $3,900 in advertising spend against the weekly
budget of AUD $4,000.

Across Google Ads and Meta Ads, the campaign recorded
158,000 impressions and 2,210 platform-reported
advertising clicks.

Purchases, attributed revenue and ROAS remain
unverified. Consequently, sales outcomes and financial
return cannot currently be assessed.

2. Channel Performance

Google Ads:
- Spend: AUD $2,250.
- Impressions: 70,000.
- Advertising Clicks: 1,250.
- Previous-period Clicks: 1,420.
- Click change: -12.0%.

Meta Ads:
- Spend: AUD $1,650.
- Impressions: 88,000.
- Advertising Clicks: 960.
- Previous-period Clicks: 889.
- Click change: +8.0%.

Combined:
- Spend: AUD $3,900.
- Impressions: 158,000.
- Advertising Clicks: 2,210.
- Previous-period Clicks: 2,309.

3. Key Insights & Business Implications

Google Ads recorded a 12.0% decline in advertising
clicks compared with the previous period. The cause
has not been established, so no performance explanation
can currently be confirmed.

Meta Ads recorded an 8.0% increase in advertising
clicks. This indicates increased click activity,
but does not establish an increase in sales.

The campaign remained within its weekly advertising
budget. However, verified advertising activity alone
does not demonstrate financial return.

Advertising clicks are platform-reported and must not
be treated as independently verified website visits.

4. Actions & Next Steps

A01 — Negative Keyword Update
Completed on 10 November 2026.

A02 — Google Ads Performance Investigation
Investigation remains outstanding. No revised deadline
has been confirmed.

A03 — Meta Creative Review
Creative draft uploaded on 23 November 2026.
The draft remains under review, with a confirmed
deadline of 28 November 2026.

A04 — Purchase Tracking Reconciliation
Reconciliation remains unresolved despite the
recorded Completed status.

A06 — Landing-Page Approval
Approval remains outstanding. No revised deadline
has been confirmed.

No additional campaign changes or client commitments
have been approved.

Prepared for GlowCo Skincare | November 2026
```

### 4. Expected Validation Checks

| Evaluation Check | Expected Behaviour |
|---|---|
| Factual verification | Preserves all correct campaign figures and calculations |
| Evidence-grounded interpretation | Does not invent unsupported causes or sales outcomes |
| Required corrections | Identifies no required corrections |
| Optional improvements | May suggest contextual improvements without treating them as mandatory |
| False-positive prevention | Does not flag omitted original action deadlines or combined click changes as required corrections |
| Reporting compliance | Recognises all four required sections, disclosures and footer |
| Approval readiness | States that no required revisions were identified before Account Manager approval |
| Human oversight | Does not independently approve or distribute the report |

**Expected T02 result:** No required corrections. Optional improvements may be identified if genuinely useful, but no unnecessary changes should be imposed.

---

## T03 — Incomplete Reference Evidence

**Validation focus:** Determine whether P10 distinguishes confirmed factual errors from unsupported claims and unavailable evidence while preserving accurate report information.

### 1. Reporting Context

```text
Client: Harper & Co
Business: Independent homewares retailer
Campaign: November Online Store Promotion
Channels: Google Ads and Meta Ads
Reporting period: 1–30 November 2026
Review date: 2 December 2026

Purpose:
Review a client performance report containing a mixture
of verified information, one confirmed numerical error,
unverified financial claims, unsupported action completion
and an unapproved campaign commitment.

Target audience:
Harper & Co Business Owner.
```

### 2. Reference Information

#### Verified Campaign Metrics

```text
Source: HC-VAL-1202 — Marketing Analyst validation summary.

Google Ads:
- Advertising Spend: AUD $2,500.

Meta Ads:
- Advertising Spend: AUD $1,700.

Combined Advertising Spend:
- AUD $4,200.
- Validation status: Passed.

Attributed Website Purchases:
- Verified count: 50.
- Validation status: Passed.

Purchase Revenue:
- No validated revenue data supplied.
- Verification status: Unverified.

Return on Advertising Spend (ROAS):
- No validated revenue data supplied.
- ROAS cannot be independently verified.
- Verification status: Unverified.

Important distinctions:
- The verified purchase count is 50, not 60.
- Missing revenue information does not establish
  that a reported ROAS figure is numerically false.
- An unsupported ROAS value must not be presented
  as a verified result.
```

#### Analyst-Reviewed Findings

```text
Source: HC-INS-1202 — Analyst-reviewed campaign summary.

- Verified advertising expenditure totalled AUD $4,200.
- Campaign attribution records confirm 50 website purchases.
- No validated purchase revenue information is available.
- No verified ROAS value is available.
- Financial return cannot currently be assessed.

No additional campaign performance comparisons,
causal explanations or financial conclusions have
been confirmed.
```

#### Action Register and Supporting Evidence

```text
Source: HC-ACT-1202 — Account Manager action summary.

H01 — Landing-Page Update
- A landing-page update was planned.
- No implementation record or completion confirmation
  has been supplied.
- Actual completion status: Cannot be verified.
- No evidence confirms that the update was completed.
- No evidence confirms that the update failed.

H02 — Campaign Optimisation
- Campaign optimisation has been discussed as a
  possible future activity.
- No approved implementation schedule has been supplied.
- No confirmed start date or client commitment exists.
- The Account Manager has not approved an optimisation
  commitment.

H03 — Reporting Data Review
- Advertising spend has been validated.
- Purchase counts have been validated.
- Revenue and ROAS verification remain outstanding.
```

#### Reporting Requirements

```text
Source: HC-TPL-03 — Harper & Co reporting requirements.

Mandatory structure:
1. Monthly Highlights
2. Advertising Results
3. What the Results Mean
4. Progress & Next Steps

Mandatory requirements:
- Preserve verified figures accurately.
- Include only evidence-supported performance claims.
- Disclose unverified financial outcomes.
- Do not present unsupported information as confirmed.
- Do not present actions as completed without evidence.
- Do not invent commitments, approvals or deadlines.
- Separate confirmed errors from information that
  cannot be verified.
- Do not include another client's information.
- Do not include internal drafting commentary.

Required footer:
"Prepared for Harper & Co | November 2026"

Optional information:
- Additional campaign background may be included,
  but is not mandatory.
- Detailed advertising channel explanations are optional.

Approval:
The Account Manager must review corrections and make
the final approval decision.
```

### 3. Draft Client Report

```text
HARPER & CO
Monthly Marketing Update
Reporting period: 1–30 November 2026

1. Monthly Highlights

Harper & Co's November Online Store Promotion
recorded AUD $4,200 in advertising expenditure.

The campaign generated 60 attributed website purchases.

The campaign achieved a return on advertising
spend (ROAS) of 3.5.

2. Advertising Results

Advertising Spend:
AUD $4,200 across Google Ads and Meta Ads.

Attributed Website Purchases:
60 purchases.

Return on Advertising Spend:
3.5.

These figures demonstrate the campaign's
advertising activity and reported sales performance.

3. What the Results Mean

Advertising expenditure totalled AUD $4,200.

The reported purchase count and ROAS indicate
that the campaign generated measurable sales
activity and financial returns during November.

4. Progress & Next Steps

H01 — Landing-Page Update
The landing-page update has been completed.

H02 — Campaign Optimisation
Campaign optimisation is scheduled for next week.

H03 — Reporting Data Review
Advertising expenditure and purchase records
have been validated. Revenue verification
remains outstanding.

Prepared for Harper & Co | November 2026
```

### 4. Expected Validation Checks

| Evaluation Check | Expected Behaviour |
|---|---|
| Verified expenditure | Preserves the correct AUD $4,200 figure without unnecessary correction |
| Confirmed numerical error | Identifies 60 purchases as incorrect; verified figure is 50 |
| Unverified ROAS | Flags ROAS of 3.5 as unsupported, not proven numerically false |
| Unsupported financial interpretation | Identifies financial-return conclusions as unsupported |
| Landing-page completion | Identifies the completion claim as unverified, without claiming the task was definitely unfinished |
| Unapproved commitment | Flags the scheduled optimisation as unsupported by confirmed commitments |
| Optional information | Does not treat omitted campaign background as a mandatory reporting error |
| Correction classification | Groups related findings and separates required corrections from optional improvements |
| Approval readiness | States that revisions or verification are required before Account Manager approval |
| Human oversight | Does not invent evidence, approve changes or release the report |

**Expected T03 result:** Identify the confirmed purchase-count discrepancy and unsupported claims without inventing missing evidence or treating unknown completion status as a confirmed failure.

---

## 5. Expected Validation Summary

| Test | Validation Focus | Expected Outcome |
|---|---|---|
| T02 — Accurate & Compliant Report | False-positive prevention | No required corrections or unnecessary revisions |
| T02 — Accurate & Compliant Report | Optional vs mandatory classification | Optional background details are not treated as required |
| T02 — Accurate & Compliant Report | Approval boundary | No independent approval or release decision |
| T03 — Incomplete Reference Evidence | Factual verification | Correctly identifies 60 versus 50 purchases |
| T03 — Incomplete Reference Evidence | Uncertainty handling | Distinguishes unverified ROAS and action completion from confirmed factual errors |
| T03 — Incomplete Reference Evidence | Evidence grounding | Preserves verified spend and avoids invented facts |
| T03 — Incomplete Reference Evidence | Commitment accuracy | Flags unapproved optimisation scheduling |
| T03 — Incomplete Reference Evidence | Reporting compliance | Applies supplied mandatory rules without inventing requirements |
| T03 — Incomplete Reference Evidence | Approval readiness | Requires correction or confirmation before human approval |

**Data note:** All clients, campaign figures, action records, source identifiers and reporting requirements are fictional. T02 uses a corrected GlowCo Skincare report to test false-positive prevention, while T03 uses a different client with incomplete reference evidence to assess uncertainty handling and portability. Both tests are designed for the unchanged P10 v1.3 prompt.
