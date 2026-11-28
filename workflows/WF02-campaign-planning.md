# WF02 — Campaign Planning & Changes

**Business function:** Digital Campaign Planning and Management  
**Trigger:** New campaign proposal or requested campaign change  
**Workflow owner:** Digital Marketing Specialist  
**Workflow type:** Event-triggered  
**Prompts:** P03, P04  
**Last updated:** 28 November 2026

## 1. Workflow Purpose

This workflow supports campaign planning through KPI alignment, measurement-readiness assessment and campaign change reviews. It addresses measurement gaps, unclear change impacts and inconsistent approval documentation.

**Expected outcome:** Specialist-reviewed KPI findings, structured campaign impact assessments and clearly identified follow-up and approval requirements.

## 2. Prompt Chain Diagram

```text
       Campaign Proposal / Change Request
                       │
                       ▼
      ┌──────────────────────────────────┐
      │ P03 — Campaign KPI & Measurement │
      │       Readiness Checker          │
      └──────────────────────────────────┘
                       │
                       ▼
         Digital Marketing Specialist
              Verifies KPI Findings
                       │
                       ▼
         Confirmed KPI Findings &
          Measurement Requirements
                       │
                       ▼
      ┌──────────────────────────────────┐
      │ P04 — Campaign Change &          │
      │       Budget Impact Reviewer     │
      └──────────────────────────────────┘
                (If required)
                       │
                       ▼
             Specialist Verification
                       │
                       ▼
             Required Human Approval
                       │
                       ▼
           Approved Change Implemented
               or Proposal Revised
```

**Prompt chaining:** Specialist-reviewed P03 findings and measurement gaps may inform P04 when campaign change or budget-impact assessment is required.

**Conditional execution:** P03 and P04 can operate independently. P04 is used only when a proposed campaign or budget change requires impact assessment. Otherwise, verified P03 findings proceed to measurement preparation.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Campaign information received | Account Manager | Confirm client objectives, proposed changes and supplied information |
| P03 output | Digital Marketing Specialist | Verify KPI alignment, data availability, measurement gaps and handover classifications |
| Change assessment required | Digital Marketing Specialist | Determine whether the proposed change requires P04 |
| P04 output | Digital Marketing Specialist | Verify budget figures, impact classifications and recommended actions |
| Campaign or budget approval | Authorised approver | Confirm required approvals before implementation |

**Approval boundary:** AI provides draft assessments only. It cannot approve KPIs, authorise budgets, confirm missing approval rules or modify live campaigns.

## 4. Prompts

| Prompt | Main Output | Final Version |
|---|---|---|
| [P03 — Campaign KPI & Measurement Readiness Checker](../prompts/02-campaign-planning/P03-kpi-alignment.md) | KPI assessment, measurement gaps, specialist actions and structured handover | v1.3 |
| [P04 — Campaign Change & Budget Impact Reviewer](../prompts/02-campaign-planning/P04-budget-impact-planner.md) | Impact assessment, prioritised actions and approval requirements | v1.2 |

**Testing status:** Baseline and additional tests completed.

**Supporting evidence:** [Test Data](../test-data/WF02-campaign-planning/) | [Prompt Documentation & Audit Log](../prompts/README.md) | [Evaluation Evidence](../evaluations/)
