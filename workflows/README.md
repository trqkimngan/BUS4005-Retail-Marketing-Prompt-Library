# Workflow Overview — Digital Marketing Agency Operations

This section documents **four AI-assisted workflows and ten reusable prompts** supporting client onboarding, campaign planning, campaign monitoring and client reporting.

## 1. Workflow Summary

| Workflow | Trigger | Workflow Owner | Prompts | Documentation |
|---|---|---|---|---|
| WF01 — Client Onboarding | New-client enquiry or intake | Account Manager | P01–P02 | [View WF01](WF01-client-onboarding.md) |
| WF02 — Campaign Planning & Changes | Campaign proposal or change request | Digital Marketing Specialist | P03–P04 | [View WF02](WF02-campaign-planning.md) |
| WF03 — Campaign Monitoring & Issue Response | Scheduled performance review or identified issue | Digital Marketing Specialist | P05–P07 | [View WF03](WF03-campaign-monitoring.md) |
| WF04 — Client Reporting & Follow-Up | Scheduled reporting period or campaign closure | Account Manager | P08–P10 | [View WF04](WF04-client-reporting-followup.md) |

## 2. Workflow Architecture & Prompt Chaining

### 2.1 Client-Service Lifecycle

The four workflows represent connected stages of digital marketing agency operations, with verified information supporting subsequent activities.

```text
WF01 — Client Onboarding
           │
           │ Confirmed client requirements
           ▼
WF02 — Campaign Planning & Changes
           │
           │ Approved objectives, KPIs and campaign parameters
           ▼
WF03 — Campaign Monitoring & Issue Response
           │
           │ Verified performance findings and issue updates
           ▼
WF04 — Client Reporting & Follow-Up
           │
           └── Reporting outcomes inform future campaign planning
```

### 2.2 Prompt Chaining & Information Transfer

| Workflow | Prompt Chain | Information Transfer |
|---|---|---|
| WF01 | P01 → P02 | Reviewed internal notes, confirmed client information and outstanding questions inform kick-off planning. |
| WF02 | P03 → P04 | Specialist-reviewed KPI findings and measurement gaps support campaign change and budget impact assessments, where relevant. |
| WF03 | P05 → P06 → P07 | Confirmed data-readiness findings support performance interpretation; documented issues inform response and escalation planning. |
| WF04 | P08 → P09 → P10 | Verified action statuses inform report generation, followed by evidence and reporting-requirement checks. |

### 2.3 Workflow Flexibility & Operational Boundaries

- **Flexible execution:** Workflows and prompts can operate independently, sequentially or conditionally, depending on business needs and available inputs.
- **External processing:** Data validation and authoritative KPI calculations remain outside the AI prompts.
- **Human oversight:** Staff verify outputs, confirm information transfers and retain authority over budgets, campaign changes, escalation and client communications.

The architecture represents a proposed AI-assisted workflow design rather than an implemented autonomous system. Individual workflow guides document detailed processes, conditional logic and approval checkpoints.

## 3. Business Value & Automation Approach

The workflows aim to reduce repetitive work, improve operational consistency and support evidence-based decisions while retaining human accountability.

A controlled pilot is recommended to assess task completion time, output accuracy, correction rates, staff usability and approval compliance before wider adoption.
**Further evaluation:** [Main Assessment Report](../main-report-prompt-library.md).

**Prompt documentation and testing:** [Prompt Documents](../prompts).
