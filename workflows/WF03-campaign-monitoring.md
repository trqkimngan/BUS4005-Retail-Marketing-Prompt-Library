# WF03 — Campaign Monitoring & Issue Response

**Business function:** Campaign Performance Monitoring and Issue Management  
**Trigger:** Scheduled campaign review or identified campaign issue  
**Workflow owner:** Digital Marketing Specialist  
**Workflow type:** Recurring and event-triggered  
**Prompts in this workflow:** P05, P06, P07  
**Last updated:** 25 November 2026



## 1. Section Purpose

This workflow supports consistent campaign monitoring by reviewing data-readiness findings, interpreting verified campaign performance and preparing coordinated responses to identified issues.

For the illustrative agency, **12 clients reviewed weekly** at **15 minutes per review** represent approximately **156 hours of routine monitoring annually**. This is a scenario-based workload estimate, not a measured AI time saving.

The workflow addresses three challenges:

- **Data reliability:** Unresolved validation issues may lead to misleading analysis.
- **Time-consuming interpretation:** Staff repeatedly review campaign performance and identify exceptions.
- **Inconsistent issue handling:** Campaign problems may be overlooked, misclassified or escalated inappropriately.

**Expected outcome:** Clear data-readiness assessments, evidence-grounded performance insights and practical issue-response plans that support human decision-making.


## 2. Prompt Chain Diagram

```text
       Scheduled Campaign Review
                  |
                  v
    External Data Validation
        & KPI Calculation
                  |
                  v
  +----------------------------------+
  | P05 — Data Quality &             |
  |       Readiness Reviewer         |
  +----------------------------------+
                  |
                  v
    Marketing Analyst Confirms
             Readiness
                  |
                  v
  +----------------------------------+
  | P06 — Performance &              |
  |       Anomaly Interpreter        |
  +----------------------------------+
                  |
                  v
    Marketing Analyst Reviews
             Findings
                  |
                  v
  +----------------------------------+
  | P07 — Issue Response &           |
  |       Escalation Planner         |
  +----------------------------------+
                  |
                  v
    Authorised Human Review
           & Approval
```

**Prompt chaining:** P05 reviews externally prepared validation findings. After the Marketing Analyst confirms readiness, P06 interprets verified performance metrics. P07 prepares response plans for documented issues requiring coordinated follow-up or escalation consideration.

**Workflow flexibility:** Only metrics confirmed as Ready proceed to P06. P07 can also receive issues directly from P05 or operate independently when sufficient evidence is available. Routine monitoring does not automatically require P07.

**Human oversight:** Marketing Analysts verify readiness and performance findings. Authorised staff confirm responsibilities and approve any escalation, client communication or campaign changes.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Data preparation | Marketing Analyst | Validates campaign data and calculates KPIs using external tools |
| P05 output | Marketing Analyst | Confirms metric readiness and outstanding validation issues |
| P06 output | Marketing Analyst / Digital Marketing Specialist | Reviews performance findings, anomalies and recommended investigations |
| P07 output | Marketing Analyst / Account Manager | Reviews the proposed response plan, confirms owners and follow-up timing |
| Escalation or campaign action | Authorised staff | Approves and implements communications, escalation or campaign changes according to agency procedures |

**Approval boundary:** AI does not independently validate raw data, calculate authoritative KPIs, confirm root causes, assign final responsibility or execute escalation and campaign changes. Human reviewers retain responsibility for operational decisions.

## 4. Prompts

| File | Prompt | Main Output | Version | Status |
|---|---|---|---|---|
| [P05-data-readiness-reviewer.md](../prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md) | Campaign Data Quality & Readiness Reviewer | Metric-readiness assessment, unresolved issues and focused follow-up actions | v1.3 | Final — baseline and additional tests completed |
| [P06-performance-interpreter.md](../prompts/03-campaign-monitoring/P06-performance-interpreter.md) | Campaign Performance & Anomaly Interpreter | Evidence-grounded performance insights and prioritised investigations | v1.3 | Final — baseline tested |
| [P07-issue-escalation-planner.md](../prompts/03-campaign-monitoring/P07-issue-escalation-planner.md) | Campaign Issue Response & Escalation Planner | Coordinated response plan with proposed owners, follow-up timing and escalation conditions | v1.2 | Final — baseline tested |

**Test inputs:** Synthetic data-validation findings, verified campaign performance summaries and documented issue scenarios maintained in `test-data/WF03-campaign-monitoring/`.

