# WF02 — Campaign Planning & Changes

**Business function:** Digital Campaign Planning and Management  
**Trigger:** New campaign proposal or requested campaign change  
**Workflow owner:** Digital Marketing Specialist  
**Workflow type:** Event-triggered  
**Prompts in this workflow:** P03, P04

## 1. Section Purpose
This workflow supports campaign planning by assessing KPI alignment, measurement readiness and the potential impacts of proposed campaign changes.

The workflow addresses three challenges:
- **KPI and measurement gaps:** Proposed indicators may not directly measure client objectives or may lack required tracking data.
- **Unclear change impacts:** Budget, performance, timing and operational implications may be overlooked.
- **Inconsistent planning and approvals:** Campaign changes may lack structured documentation or confirmed authorisation.

**Automation potential:** AI supports initial assessments and documentation, reducing repetitive work while Digital Marketing Specialists retain responsibility for verification and decisions.

**Expected outcome:** Specialist-reviewed KPI findings, structured campaign impact assessments and clearly identified follow-up or approval requirements.



## 2. Prompt Chain Diagram

```text
      Campaign proposal / change request
                       |
                       v
    +-------------------------------------+
    | P03 — Campaign KPI & Measurement    |
    |       Readiness Checker             |
    +-------------------------------------+
                       |
                       v
          Digital Marketing Specialist
             Reviews KPI findings
                       |
                       v
         Campaign or budget change
               proposed?
                  /        \
                No          Yes
                |            |
                v            v
         Resolve or     +---------------------------+
         confirm KPI    | P04 — Campaign Change &   |
         readiness      | Budget Impact Reviewer    |
                        +---------------------------+
                                    |
                                    v
                          Specialist verification
                                    |
                                    v
                          Required human approval
                                    |
                                    v
                         Approved change implemented
                         or proposal revised
```

**Prompt chaining:** When a campaign or budget change requires impact assessment, P04 can use the specialist-reviewed Section 4 — Handover Summary from P03 as supporting information.

**Conditional use:** P03 can operate independently. P04 is used only when a genuine campaign or budget change is proposed and can also operate independently when no previous KPI review is relevant.


## 3. Human-in-the-Loop Points
| Step | Responsible Role | Human Action Required |
|---|---|---|
| Campaign information received | Account Manager | Confirms client objectives, proposed changes and supplied information |
| P03 output | Digital Marketing Specialist | Verifies KPI alignment, data availability and measurement gaps |
| Change assessment required | Digital Marketing Specialist | Confirms whether a proposed campaign or budget change requires P04 |
| P04 output | Digital Marketing Specialist | Verifies budget figures, impact classifications and recommended actions |
| Campaign or budget approval | Authorised approver under agency rules | Confirms required approvals before implementation |

**Approval boundary:** AI provides draft assessments only. It cannot approve KPIs, authorise budgets, confirm missing approval rules or modify live campaigns.


## 4. Prompts
| File | Prompt | Main Output | Status |
|---|---|---|---|
| [P03-kpi-alignment.md](../prompts/02-campaign-planning/P03-kpi-alignment.md) | Campaign KPI & Measurement Readiness Checker | KPI review, measurement gaps, specialist actions and four-category handover | v1.3 — Final, baseline tested |
| [P04-budget-impact-planner.md](../prompts/02-campaign-planning/P04-budget-impact-planner.md) | Campaign Change & Budget Impact Reviewer | Change summary, impact review, prioritised actions and approval requirements | v1.2 — Final, additional tests completed |

**Test inputs:** Synthetic campaign objectives, proposed KPIs, budget changes, impact information and approval rules maintained in `test-data/WF02-campaign-planning/`.

