# WF02 — Campaign Planning & Changes

**Business function:** Digital Campaign Planning and Management  
**Trigger:** New campaign proposal or requested campaign change  
**Workflow owner:** Digital Marketing Specialist  
**Workflow type:** Event-triggered  
**Prompts in this workflow:** P03, P04

---

## 1. Section Purpose

This workflow supports campaign planning by checking whether proposed KPIs align with business objectives and assessing the implications of campaign changes.

For the illustrative agency, **three campaign planning or change requests per month**, requiring **45 minutes each**, represent approximately **27 hours annually** (scenario assumptions).

The workflow addresses three challenges:

- **Misaligned KPIs:** Campaign measures may not reflect the client's business objectives.
- **Unclear change impacts:** Budget, timing and performance trade-offs may be overlooked.
- **Inconsistent planning:** Campaign recommendations and approvals may lack standard documentation.

**Expected outcome:** Reviewed objective–KPI alignment findings and actionable campaign-change recommendations for human approval.

## 2. Prompt Chain Diagram

```text
      Campaign proposal / change request
                    │
                    ▼
  ┌──────────────────────────────────┐
  │ P03 — Campaign Objective         │
  │       & KPI Alignment Checker    │
  └──────────────────────────────────┘
                    │
                    ▼
      Digital Marketing Specialist
                 Review
                    │
                    ▼
  ┌──────────────────────────────────┐
  │ P04 — Campaign Change            │
  │       & Budget Impact Planner    │
  │       (when required)            │
  └──────────────────────────────────┘
                    │
                    ▼
        Human Review & Approval
```

**Prompt chaining:** When campaign changes or alternative plans require assessment, P04 uses the approved campaign context and relevant Specialist-verified P03 findings.

**Conditional use:** P03 can operate independently for new campaign proposals. P04 is used when changes, alternatives or budget implications need to be evaluated.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Campaign proposal received | Account Manager | Confirms client objectives and authorised inputs |
| P03 output | Digital Marketing Specialist | Reviews KPI alignment, measurement definitions and unresolved requirements |
| P04 output | Digital Marketing Specialist | Validates recommendations, constraints and proposed changes |
| Campaign or budget approval | Agency Director / authorised approver | Confirms required internal and client approvals before implementation |

**Approval boundary:** AI evaluates proposed plans and changes but does not establish unapproved KPI targets, authorise budgets or modify live campaigns.

## 4. Prompts

| File | Prompt | Main Output | Status |
|---|---|---|---|
| [P03-kpi-alignment.md](../prompts/02-campaign-planning/P03-kpi-alignment.md) | Campaign Objective & KPI Alignment Checker | KPI alignment findings and measurement clarification needs | Not started |
| [P04-budget-impact-planner.md](../prompts/02-campaign-planning/P04-budget-impact-planner.md) | Campaign Change & Budget Impact Planner | Proposed options, trade-offs and approval requirements | Not started |

**Test inputs:** Synthetic campaign proposals, approved campaign constraints and change requests, with predefined expected findings maintained in `test-data/`.
