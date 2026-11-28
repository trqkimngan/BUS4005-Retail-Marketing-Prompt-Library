# Workflow Overview — Digital Marketing Agency Operations

This folder documents **four AI-assisted workflows and ten reusable prompts** supporting the digital marketing agency client-service lifecycle.

## 1. Workflow Summary

| Workflow | Trigger | Responsible Role | Prompts |
|---|---|---|---|
| [WF01 — Client Onboarding](WF01-client-onboarding.md) | New-client enquiry or intake | Account Manager | P01–P02 |
| [WF02 — Campaign Planning & Changes](WF02-campaign-planning.md) | Campaign proposal or change request | Digital Marketing Specialist | P03–P04 |
| [WF03 — Campaign Monitoring & Issue Response](WF03-campaign-monitoring.md) | Scheduled review or identified issue | Marketing Analyst / Digital Marketing Specialist | P05–P07 |
| [WF04 — Client Reporting & Follow-Up](WF04-client-reporting-followup.md) | Scheduled reporting or campaign closure | Account Manager | P08–P10 |

## 2. Workflow Architecture & Prompt Chaining

### 2.1 Client-Service Lifecycle

```text
WF01 — Client Onboarding
           │ Confirmed client requirements
           ▼
WF02 — Campaign Planning & Changes
           │ Approved objectives, KPIs and campaign parameters
           ▼
WF03 — Campaign Monitoring & Issue Response
           │ Verified performance findings and issue updates
           ▼
WF04 — Client Reporting & Follow-Up
           │
           └── Reporting outcomes inform future campaign planning
```

### 2.2 Prompt Chaining & Information Transfer

| Workflow | Prompt Chain | Information Transfer |
|---|---|---|
| WF01 | P01 → P02 | Reviewed onboarding information informs kick-off planning. |
| WF02 | P03 → P04 | Verified KPI findings inform change assessments, where relevant. |
| WF03 | P05 → P06 → P07 | Verified metrics support performance interpretation; identified issues inform response planning. |
| WF04 | P08 → P09 → P10 | Reviewed action updates inform report generation and evidence verification. |

### 2.3 Operational Boundaries

- **Flexible execution:** Prompts operate independently, sequentially or conditionally.
- **External processing:** Source-data validation and authoritative KPI calculations remain outside the prompts.
- **Human oversight:** Authorised staff verify outputs and retain decision-making and approval authority.

The architecture represents a proposed AI-assisted solution rather than an implemented autonomous system. Detailed processes and approval checkpoints are documented in each workflow guide.

## 3. Related Documentation

- [Main Assessment Report](../main-report-prompt-library.md) — Consolidated solution design, business value, governance and recommendations.
- [Prompt Index & Audit Log](../prompts/README.md) — Individual prompt documentation, development history and testing.
- [Repository Overview](../README.md) — Portfolio navigation.
