# AI Prompt Library — Digital Marketing Agency Operations

> **BUS4005 | Assessment 1 — Prompt Library Portfolio**  
> **Prepared by:** Quy Kim Ngan Tran - 22615908  
> **Business field:** Digital Marketing Agency Operations  
> **Organisation type:** Small-to-medium Australian digital marketing agency  
> **Project started:** 20 November 2026  
> **Last updated:** 21 November 2026  
> **Portfolio status:** In development


## 1. What This Library Does

This library contains **10 reusable generative AI prompts across four digital marketing agency workflows**, supporting recurring and event-triggered business tasks:

1. **Client Onboarding:** Review client intake information and updates, identify missing or inconsistent details, draft personalised onboarding emails, and prepare tailored kick-off meetings.
2. **Campaign Planning & Changes:** Assess objective–KPI alignment and plan campaign changes within approved constraints.
3. **Campaign Monitoring & Issue Response:** Review data-validation results, interpret verified performance and support issue escalation.
4. **Client Reporting & Follow-Up:** Track previous actions, draft client reports and review evidence and reporting requirements.

The library aims to reduce repetitive work, improve consistency and support reliable client service delivery while retaining human oversight.

### Business Problem

Digital marketing agencies face repetitive client onboarding, campaign management and reporting tasks. This library proposes AI-assisted workflows to improve efficiency, consistency and decision support.

The illustrative agency manages **12 retainer clients**, with an estimated **339 hours of annual work** across four selected activities.

*Workload assumptions and supporting industry research are documented in the [Evidence Matrix](research/evidence-matrix.md).*


## 2. Folder Structure

```text
BUS4005-Marketing-Agency-Prompt-Library/
│
├── README.md                         ← Main library overview and index (you are here)
├── main-report-prompt-library.md     ← Main assessment report: 10 final prompts and evaluations
│
├── workflows/
│   ├── README.md                     ← Workflow summary and navigation
│   ├── WF01-client-onboarding.md
│   ├── WF02-campaign-planning.md
│   ├── WF03-campaign-monitoring.md
│   └── WF04-client-reporting-followup.md
│
├── prompts/
│   ├── README.md                     ← Prompt index and consolidated audit log
│   ├── 01-client-onboarding/
│   │   ├── P01-onboarding-email-drafter.md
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
├── evaluations/                      ← Actual AI outputs and versioned testing evidence
│
├── test-data/                        ← Synthetic test inputs and predefined answer keys
│
└── research/
    └── evidence-matrix.md           ← Industry research, assumptions and references
```

**Documentation:** The [Workflow Index](workflows/README.md) explains the four business processes. The [Prompt Index & Audit Log](prompts/README.md) summarises all ten prompts and their development history. Individual prompt files contain the five required assessment elements, version histories and evaluation summaries. Supporting test inputs, actual AI outputs and research evidence are maintained separately.



**Documentation:** Individual prompt files contain complete reusable instructions, design details and version audit logs. The [Main Assessment Report](main-report-prompt-library.md) consolidates the selected final prompts and five required assessment fields. Synthetic test inputs and actual evaluation outputs are stored separately.


## 3. Library Summary

| ID | Prompt | Workflow | Automation Potential | Risk | Status |
|---|---|---|---|---|---|
| P01 | [Client Onboarding & Clarification Email Drafter](prompts/01-client-onboarding/P01-onboarding-email-drafter.md) | WF01 | High for drafting | Medium | Drafted — not tested |
| P02 | [Client Kick-Off & Clarification Planner](prompts/01-client-onboarding/P02-kickoff-planner.md) | WF01 | High for drafting | Medium | |
| P03 | [Campaign Objective & KPI Alignment Checker](prompts/02-campaign-planning/P03-kpi-alignment.md) | WF02 | High for initial checking | Medium | |
| P04 | [Campaign Change & Budget Impact Planner](prompts/02-campaign-planning/P04-budget-impact-planner.md) | WF02 | Medium for planning; Low for execution | High | |
| P05 | [Campaign Data Quality & Readiness Reviewer](prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md) | WF03 | Medium | Medium | |
| P06 | [Campaign Performance & Anomaly Interpreter](prompts/03-campaign-monitoring/P06-performance-interpreter.md) | WF03 | High for drafting | Medium | |
| P07 | [Campaign Issue & Escalation Planner](prompts/03-campaign-monitoring/P07-issue-escalation-planner.md) | WF03 | Medium for triage; no autonomous escalation | High | |
| P08 | [Prior-Period Action Follow-Up Reviewer](prompts/04-client-reporting-followup/P08-action-followup-reviewer.md) | WF04 | Medium | Medium | |
| P09 | [Client Performance Report Generator](prompts/04-client-reporting-followup/P09-client-report-generator.md) | WF04 | High for drafting | High | |
| P10 | [Report Evidence & Compliance Reviewer](prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md) | WF04 | High for initial checking | Medium | |

**Automation potential:** High / Medium / Low — indicates the extent of AI-assisted work, subject to implementation constraints and human oversight.

**Risk levels:** High / Medium / Low — preliminary ratings based on potential errors and consequences. All client-facing outputs require appropriate human review.

*Ratings are provisional and will be reviewed during individual prompt evaluations.*


## 4. Prompt Chaining Map

The four workflows have distinct triggers but can exchange verified information across the client-service lifecycle.

```text
WF01 — CLIENT ONBOARDING
New Client Intake Form + Client Updates
         ↓
P01 — Onboarding & Clarification Email Drafter
         ↓
Account Manager reviews and sends email
         ↓
Confirmed information + outstanding questions
         ↓
P02 — Client Kick-Off & Meeting Planner
         ↓
Account Manager approves kick-off plan


WF02 — CAMPAIGN PLANNING & CHANGES
New campaign proposal / campaign change request
         ↓
P03 — Objective & KPI Alignment Checker
         ↓
Digital Marketing Specialist review
         ↓
P04 — Campaign Change & Budget Impact Planner
      (when planning changes or alternatives)
         ↓
Required budget, campaign and client approvals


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
Digital Marketing Specialist reviews response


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

**Workflow boundaries:**
- WF01 drafts onboarding communications and kick-off materials; campaign strategy, KPI selection and budget approval remain outside its scope.
- P03 can run independently; P04 is used when campaign changes, alternatives or budget impacts need assessment.
- P05 reviews precomputed validation findings, while calculations and data validation remain external to the AI prompt.
- P07 is conditional, and P10 provides an additional review rather than replacing final human approval.

For detailed triggers, process diagrams and human-in-the-loop responsibilities, see the [Workflow Index](workflows/README.md) and its four workflow guides.


## 5. Prompting Strategies Used

| Strategy | Prompts | Purpose |
|---|---|---|
| RACE framework | P02, P04, P06, P09 | Define role, action, context and evaluation expectations |
| Structured extraction | P01, P05, P08 | Organise intake information, validation findings and action evidence |
| Conditional logic & branching | P01, P04, P07, P08 | Handle unknowns, conditional actions, exceptions and escalation |
| Grounding constraints | P01, P03, P05, P06, P08, P09, P10 | Prevent unsupported conclusions and invented information |
| Structured / JSON output | P03, P05 | Support consistent review and downstream reuse |
| Fixed taxonomies | P01, P05, P07, P08 | Standardise classifications and support evaluation |
| Prompt chaining | P01–P02, P03–P04, P05–P07, P08–P10 | Transfer reviewed information between related tasks |
| Client-specific variables | P02, P04, P06, P09, P10 | Adapt reusable instructions to different clients and requirements |
| Evidence verification | P01, P08, P10 | Distinguish supported findings, contradictions and unsupported claims |

*These are proposed design techniques and will be confirmed against the final tested prompts.*


## 6. Iteration Evidence

Each prompt will have a version audit log documenting changes, observed effects and lessons learned. Actual model responses and evaluation results will be preserved separately.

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

Evidence will be added as testing progresses. Individual prompt files will document the audit trail, while `evaluations/` will contain actual test outputs and comparisons.

## 7. Supporting Evidence

Industry research, source assessments and illustrative workload assumptions are documented in the [Evidence Matrix](research/evidence-matrix.md).

The [Main Assessment Report](main-report-prompt-library.md) contains the business justification, evaluation and academic references.
