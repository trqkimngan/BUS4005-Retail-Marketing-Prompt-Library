# WF03 — Campaign Monitoring & Issue Response

**Business function:** Campaign Performance Monitoring and Issue Management  
**Trigger:** Scheduled campaign review or identified campaign issue  
**Workflow owner:** Digital Marketing Specialist  
**Key operational role:** Marketing Analyst  
**Workflow type:** Recurring and event-triggered  
**Prompts:** P05, P06, P07  
**Last updated:** 28 November 2026

## 1. Workflow Purpose

This workflow supports campaign monitoring through data-readiness assessment, interpretation of verified performance metrics and coordinated issue-response planning. It addresses unreliable data, repetitive performance analysis and inconsistent issue handling.

**Expected outcome:** Verified data-readiness assessments, evidence-grounded performance insights and practical response plans supporting human decision-making.

## 2. Prompt Chain Diagram

```text
       Scheduled Campaign Review
          / Identified Issue
                   │
                   ▼
        External Data Validation
           & KPI Calculation
                   │
                   ▼
    ┌──────────────────────────────────┐
    │ P05 — Data Quality &             │
    │       Readiness Reviewer         │
    └──────────────────────────────────┘
                   │
                   ▼
       Marketing Analyst Confirms
            Data Readiness
                   │
                   ▼
    ┌──────────────────────────────────┐
    │ P06 — Performance &              │
    │       Anomaly Interpreter        │
    └──────────────────────────────────┘
                   │
                   ▼
       Marketing Analyst Verifies
          Performance Findings
                   │
                   ▼
    ┌──────────────────────────────────┐
    │ P07 — Issue Response &           │
    │       Escalation Planner         │
    └──────────────────────────────────┘
             (If required)
                   │
                   ▼
        Authorised Human Review
             & Approval
                   │
                   ▼
         Approved Follow-Up,
       Investigation or Escalation
```

**Prompt chaining:** Analyst-confirmed P05 readiness findings inform P06 performance interpretation. Verified issues inform P07 response and escalation planning.

**Conditional execution:** Only metrics confirmed as ready proceed to P06. Significant unresolved issues from P05 may also inform P07 directly. P07 is used only when coordinated issue-response or escalation planning is required.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Data preparation | Marketing Analyst | Validate campaign data and calculate KPIs using external tools |
| P05 output | Marketing Analyst | Verify metric readiness, outstanding validation issues and reporting restrictions |
| P06 output | Marketing Analyst / Digital Marketing Specialist | Verify performance findings, anomalies and recommended investigations |
| P07 output | Marketing Analyst / Account Manager | Review response plans, proposed responsibilities, timing and escalation conditions |
| Escalation or campaign action | Authorised staff | Approve and implement actions according to agency procedures |

**Approval boundary:** AI does not independently validate raw data, calculate authoritative KPIs, confirm root causes, assign final responsibility or execute escalation and campaign changes.

## 4. Prompts

| Prompt | Main Output | Final Version |
|---|---|---|
| [P05 — Campaign Data Quality & Readiness Reviewer](../prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md) | Metric-readiness assessment, unresolved issues and focused follow-up actions | v1.3 |
| [P06 — Campaign Performance & Anomaly Interpreter](../prompts/03-campaign-monitoring/P06-performance-interpreter.md) | Evidence-grounded performance insights and prioritised investigations | v1.3 |
| [P07 — Campaign Issue Response & Escalation Planner](../prompts/03-campaign-monitoring/P07-issue-escalation-planner.md) | Response plan, proposed responsibilities, follow-up timing and escalation conditions | v1.2 |

**Testing status:** Baseline and additional tests completed.

**Supporting evidence:** [Test Data](../test-data/WF03-campaign-monitoring/) | [Prompt Documentation & Audit Log](../prompts/README.md) | [Evaluation Evidence](../evaluations/)
