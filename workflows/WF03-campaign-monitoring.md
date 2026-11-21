# WF03 — Campaign Monitoring & Issue Response

**Business function:** Campaign Performance Monitoring and Issue Management  
**Trigger:** Scheduled campaign review or identified performance issue  
**Workflow owner:** Digital Marketing Specialist  
**Workflow type:** Recurring and event-triggered  
**Prompts in this workflow:** P05, P06, P07


## 1. Section Purpose

This workflow supports consistent campaign monitoring by reviewing data-readiness findings, interpreting verified performance results and preparing issue-response recommendations.

For the illustrative agency, **12 clients reviewed weekly** at **15 minutes per review** represent approximately **156 hours annually** (scenario assumptions).

The workflow addresses three challenges:

- **Data reliability:** Unresolved validation issues may lead to misleading analysis.
- **Time-consuming interpretation:** Staff repeatedly review campaign performance and identify exceptions.
- **Inconsistent issue handling:** Campaign problems may be overlooked, misclassified or escalated inappropriately.

**Expected outcome:** Reviewed data-readiness findings, evidence-grounded performance insights and appropriate issue-response recommendations.

## 2. Prompt Chain Diagram

```text
       Scheduled review / campaign issue
                    │
                    ▼
      External Data Validation
         & KPI Calculation
                    │
                    ▼
  ┌──────────────────────────────────┐
  │ P05 — Campaign Data Quality      │
  │       & Readiness Reviewer       │
  └──────────────────────────────────┘
                    │
                    ▼
       Marketing Analyst Confirms
              Data Readiness
                    │
                    ▼
  ┌──────────────────────────────────┐
  │ P06 — Campaign Performance       │
  │       & Anomaly Interpreter      │
  └──────────────────────────────────┘
                    │
                    ▼
  ┌──────────────────────────────────┐
  │ P07 — Campaign Issue             │
  │       & Escalation Planner       │
  │       (when required)            │
  └──────────────────────────────────┘
                    │
                    ▼
      Digital Marketing Specialist
             Reviews Findings
```

**Prompt chaining:** P05 reviews precomputed validation results. Once the Marketing Analyst confirms data readiness, P06 interprets externally calculated and verified performance metrics. P07 uses verified issues and supporting evidence when a response or escalation assessment is required.

**Conditional use:** If the data is unsuitable for interpretation, the affected analysis is paused pending correction. P07 is not required for every routine review.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Data preparation | Marketing Analyst | Validates campaign data and calculates KPIs using deterministic tools |
| P05 output | Marketing Analyst | Confirms data readiness and outstanding validation issues |
| P06 output | Digital Marketing Specialist | Reviews interpretations, potential anomalies and supporting evidence |
| P07 output | Digital Marketing Specialist | Validates issue severity and recommended response |
| Escalation or campaign action | Authorised staff | Approves and performs any required escalation or campaign change |

**Approval boundary:** AI does not independently validate raw data, recalculate authoritative KPIs, execute campaign changes or initiate escalations. Human reviewers retain responsibility for operational decisions.

## 4. Prompts

| File | Prompt | Main Output | Status |
|---|---|---|---|
| [P05-data-readiness-reviewer.md](../prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md) | Campaign Data Quality & Readiness Reviewer | Readiness assessment and unresolved data-quality implications | Not started |
| [P06-performance-interpreter.md](../prompts/03-campaign-monitoring/P06-performance-interpreter.md) | Campaign Performance & Anomaly Interpreter | Evidence-grounded performance insights and potential anomalies | Not started |
| [P07-issue-escalation-planner.md](../prompts/03-campaign-monitoring/P07-issue-escalation-planner.md) | Campaign Issue & Escalation Planner | Issue assessment, recommended response and escalation requirements | Not started |

**Test inputs:** Synthetic validation registers, verified campaign performance summaries and issue scenarios, with predefined expected findings maintained in `test-data/`.
