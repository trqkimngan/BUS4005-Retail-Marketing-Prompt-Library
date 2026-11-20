# AI Prompt Library — Digital Marketing Agency Operations

> **BUS4005 | Assessment 1 — Prompt Library Portfolio**  
> **Prepared by:** Quy Kim Ngan Tran - 22615908
> > **Business field:** Digital Marketing Agency Operations  
> **Organisation type:** Small-to-medium Australian digital marketing agency  
> **AI model tested:** To be recorded during testing  
> **Project started:** 20 November 2026  
> **Last updated:** 21 November 2026  
> **Portfolio status:** In development
---
## 1. What This Library Does

This library contains **10 reusable generative AI prompts across four digital marketing agency workflows**, supporting both recurring and event-triggered business tasks:

1. **Client Onboarding:** Review client briefs and prepare kick-off activities.
2. **Campaign Planning & Changes:** Align objectives with KPIs and prepare campaign-change options.
3. **Campaign Monitoring & Issue Response:** Review validated campaign information, interpret performance and support issue escalation.
4. **Client Reporting & Follow-Up:** Review previous commitments, draft client reports and verify evidence and compliance.

The library aims to reduce repetitive work, improve consistency and support reliable client service delivery while retaining human oversight.

### Business Problem

Digital marketing agencies manage multiple client requirements, advertising campaigns and reporting obligations. Repetitive administration, campaign analysis, issue handling and client-specific quality checks create opportunities for AI-assisted workflow improvement.

For this proposal, a representative agency is assumed to manage **12 active retainer clients** and onboard **two new clients monthly**. Four selected operational activities represent an illustrative **339 hours of annual work**, including **624 weekly client-performance reviews**.

*These workload figures are scenario assumptions, not observed company data. Supporting industry research is documented in the [Evidence Matrix](research/evidence-matrix.md).*

---

## 2. Folder Structure

```text
BUS4005-Marketing-Agency-Prompt-Library/
│
├── README.md                         ← Library overview and index (you are here)
├── main-report-prompt-library.md     ← Main assessment report: 10 final prompts and required evaluations
│
├── research/
│   └── evidence-matrix.md            ← Industry evidence and references
│
├── workflows/
│   ├── workflow-overview.md          ← Overall workflow map and relationships
│   ├── WF01-client-onboarding.md
│   ├── WF02-campaign-planning.md
│   ├── WF03-campaign-monitoring.md
│   └── WF04-client-reporting-followup.md
│
├── prompts/
│   ├── 01-client-onboarding/
│   │   ├── P01-client-brief-checker.md
│   │   └── P02-kickoff-planner.md
│   ├── 02-campaign-planning/
│   │   ├── P03-kpi-alignment.md
│   │   └── P04-budget-impact-planner.md
│   ├── 03-campaign-monitoring/
│   │   ├── P05-data-readiness-reviewer.md
│   │   ├── P06-performance-interpreter.md
│   │   └── P07-issue-escalation-planner.md
│   └── 04-client-reporting-followup/
│       ├── P08-action-followup-reviewer.md
│       ├── P09-client-report-generator.md
│       └── P10-report-compliance-reviewer.md
│
├── test-data/                         ← Synthetic inputs and predefined answer keys
│
└── evaluations/                       ← Actual AI outputs and iteration comparisons
```

**Documentation:** Individual prompt files contain the complete reusable instructions, design details and version audit logs. The [Main Assessment Report](main-report-prompt-library.md) consolidates the selected final prompts and five required assessment fields. Test inputs and actual outputs are stored separately to make the evaluations reproducible.

---

## 3. Library Summary

| ID | Prompt | Workflow | Automation Potential | Risk | Status |
|---|---|---|---|---|---|
| P01 | [Client Brief Completeness & Consistency Checker](prompts/01-client-onboarding/P01-client-brief-checker.md) | WF01 | High | Low | |
| P02 | [Client Kick-Off & Clarification Planner](prompts/01-client-onboarding/P02-kickoff-planner.md) | WF01 | High | Medium | |
| P03 | [Campaign Objective & KPI Alignment Checker](prompts/02-campaign-planning/P03-kpi-alignment.md) | WF02 | High | Medium | |
| P04 | [Campaign Change & Budget Impact Planner](prompts/02-campaign-planning/P04-budget-impact-planner.md) | WF02 | Moderate for drafting; Low for execution | High | |
| P05 | [Campaign Data Quality & Readiness Reviewer](prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md) | WF03 | Medium | Medium | |
| P06 | [Campaign Performance & Anomaly Interpreter](prompts/03-campaign-monitoring/P06-performance-interpreter.md) | WF03 | High for drafting | Medium | |
| P07 | [Campaign Issue & Escalation Planner](prompts/03-campaign-monitoring/P07-issue-escalation-planner.md) | WF03 | Medium for triage; no autonomous escalation | High | |
| P08 | [Prior-Period Action Follow-Up Reviewer](prompts/04-client-reporting-followup/P08-action-followup-reviewer.md) | WF04 | Medium | Medium | |
| P09 | [Client Performance Report Generator](prompts/04-client-reporting-followup/P09-client-report-generator.md) | WF04 | High for drafting | High | |
| P10 | [Report Evidence & Compliance Reviewer](prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md) | WF04 | High for initial checking | Medium | |

**Automation potential:** Very High / High / Medium / Low — indicates how much of the activity could be supported or automated, subject to implementation constraints and human oversight.

**Risk levels:** High / Medium / Low — preliminary assessment of potential errors and their consequences. A low-risk classification does not automatically remove the need for human review.

*Ratings will be reviewed for consistency with the individual prompt entries.*

---

## 4. Prompt Chaining Map

The four workflows have distinct business triggers but can share validated information across the client-service lifecycle.

```text
WF01 — CLIENT ONBOARDING
New or revised client brief
        ↓
P01 — Brief Completeness & Consistency Checker
        ↓
Account Manager verification
        ↓
P02 — Kick-Off & Clarification Planner


WF02 — CAMPAIGN PLANNING & CHANGES
Approved client objectives / campaign change request
        ↓
P03 — Objective & KPI Alignment Checker
        ↓
P04 — Campaign Change & Budget Impact Planner
        ↓
Specialist review and required approvals


WF03 — CAMPAIGN MONITORING & ISSUE RESPONSE
Weekly review / identified campaign issue
        ↓
External data validation and KPI calculation
        ↓
P05 — Data Quality & Readiness Reviewer
        ↓
Marketing Analyst confirms data readiness
        ↓
P06 — Performance & Anomaly Interpreter
        ↓
P07 — Issue & Escalation Planner (if required)
        ↓
Digital Marketing Specialist review


WF04 — CLIENT REPORTING & FOLLOW-UP
Previous action register + verified campaign findings
        ↓
P08 — Prior-Period Action Follow-Up Reviewer
        ↓
P09 — Client Performance Report Generator
        ↓
P10 — Report Evidence & Compliance Reviewer
        ↓
Account Manager approval → Client delivery
```

For detailed workflow triggers, process diagrams and human-in-the-loop responsibilities, see the [Workflow Overview](workflows/workflow-overview.md) and individual workflow guides.

---

## 5. Prompting Strategies Used

| Strategy | Prompts | Purpose |
|---|---|---|
| RACE framework | P02, P04, P06, P09 | Define role, action, context and evaluation expectations |
| Structured extraction | P01, P05, P08 | Identify and organise supplied information |
| Conditional logic & branching | P01, P07, P08 | Handle missing information, exceptions and escalation |
| Grounding constraints | P01, P05, P06, P08, P09, P10 | Reduce unsupported claims and inferences |
| Structured / JSON output | P03, P05 | Improve consistency and potential downstream reuse |
| Fixed taxonomies | P05, P07, P08 | Standardise classifications and support objective testing |
| Prompt chaining | P01–P02, P03–P04, P05–P07, P08–P10 | Connect related tasks across a workflow |
| Client-specific variables | P02, P04, P09, P10 | Adapt reusable instructions to individual clients |
| Evidence verification | P08, P10 | Distinguish supported findings from unsupported claims |

*The techniques listed represent our proposed design and will be confirmed against the final tested prompt versions.*

---

## 6. Iteration Evidence

Each prompt will have a documented audit log showing the changes made, their observed effects and lessons learned. Actual model responses and evaluations will be preserved separately.

| Prompt | Versions Tested | Key Improvement |
|---|---|---|
| P01 | | |
| P02 | | |
| P03 | | |
| P04 | | |
| P05 | | |
| P06 | | |
| P07 | | |
| P08 | | |
| P09 | | |
| P10 | | |

Evidence will be added as testing progresses. The individual prompt files provide the audit trail, while the `evaluations/` folder contains the full test results.

---

## 7. References

- IAB Australia. (2026). *Internet advertising records strongest growth in four years, reaching $19.8 billion in FY26.* https://www.iabaustralia.com.au/news/internet-advertising-records-strongest-growth-in-four-years-reaching-19-8-billion-in-fy26/

- IAB Australia. (2026). *Internet advertising spend increases 11.5% to reach $18.4 billion in 2025.* https://www.iabaustralia.com.au/news/internet-advertising-spend-increases-11-5-to-reach-18-4-billion-in-2025-video-now-represents-29-of-total-expenditure/

Additional supporting research and source assessments will be maintained in the [Evidence Matrix](research/evidence-matrix.md).


