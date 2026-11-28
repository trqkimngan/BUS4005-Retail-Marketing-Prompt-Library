
# P03 — Additional Test Data

**Purpose:** Synthetic campaign information for additional validation of P03 — Campaign KPI & Measurement Readiness Checker (v1.3).

## T02 — Non-Approved and Misaligned KPIs

**Validation focus:** Check KPI alignment, approved-list membership and measurability independently, while retaining every proposed KPI in the handover.

### Client Name

```text
Brightwell Homewares
```

### Campaign Name

```text
December Online Sales & Lead Generation Campaign
```

### Campaign Objectives

```text
O1 — Increase online purchases through paid advertising.
O2 — Increase email newsletter sign-ups from potential customers.
```

### Proposed KPIs

```text
K01 — Purchases
Assigned objective: O1
Definition: Number of completed online purchases.
Required field: purchase_count
Target: 120 purchases.

K02 — Click-Through Rate (CTR)
Assigned objective: O1
Definition: Advertising clicks divided by impressions.
Required fields: clicks, impressions
Target: 3.0%.

K03 — Impressions
Assigned objective: O2
Definition: Number of times advertisements are displayed.
Required field: impressions
Target: 100,000 impressions.

K04 — Email Sign-ups
Assigned objective: O2
Definition: Number of completed newsletter registrations.
Required field: email_signup_count
Target: 200 sign-ups.
```

### Agency-Approved KPIs

```text
Purchases
Definition: Number of completed online purchases.
Required field: purchase_count

Click-Through Rate (CTR)
Definition: Advertising clicks divided by impressions.
Required fields: clicks, impressions

Impressions
Definition: Number of advertisement displays.
Required field: impressions

Email Sign-ups is not included in the agency-approved KPI list.
Agency-list membership does not constitute formal campaign approval.
```

### Available Data Columns

```text
campaign_id
date
impressions
clicks
purchase_count
email_signup_count

All listed columns are available in the campaign reporting dataset.
No data-quality or tracking limitations have been documented.
```

---

## T03 — Missing Agency Reference Information

**Validation focus:** Check whether P03 handles unavailable agency-approved KPI definitions and reporting-data information without inventing approval status, measurability or tracking capabilities.

### Client Name

```text
LunaGlow Cosmetics
```

### Campaign Name

```text
Summer Brand Awareness & Sales Campaign
```

### Campaign Objectives

```text
O1 — Increase online purchases.
O2 — Increase advertising reach and visibility among potential customers.
```

### Proposed KPIs

```text
K01 — Purchases
Assigned objective: O1
Definition: Number of completed online purchases.
Target: 150 purchases.

K02 — Click-Through Rate (CTR)
Assigned objective: O1
Definition: Percentage of advertising impressions that result in clicks.
Target: 2.5%.

K03 — Reach
Assigned objective: O2
Definition: Number of unique people exposed to advertisements.
Target: 80,000 people.
```

### Agency-Approved KPIs

```text
None
```

### Available Data Columns

```text
None
```

### Additional Context

```text
The agency-approved KPI reference list and campaign data inventory have not been provided.

No confirmation is available regarding KPI approval-list membership, reporting fields, tracking implementation or measurement readiness.

The proposed KPI definitions and targets are supplied by the campaign team but have not been independently verified against agency reference information.
```
