
# Prompt Index & Audit Log

This folder contains **10 reusable AI prompts across four digital marketing agency workflows**. Each prompt file documents its instructions, intended business application, automation potential, risks, version history and testing evidence.

## 1. Prompt Index

| Prompt | Workflow | Current Version | Status |
|---|---|---|---|
| [P01 — Onboarding Email Drafter](01-client-onboarding/P01-onboarding-email-drafter.md) | WF01 | v1.3 | Final — baseline and additional tests completed |
| [P02 — Kick-Off Planner](01-client-onboarding/P02-kickoff-planner.md) | WF01 | v1.2 | Final — baseline and additional tests completed |
| [P03 — Campaign KPI & Measurement Readiness Checker](02-campaign-planning/P03-kpi-alignment.md) | WF02 | v1.3 | Final — baseline tested |
| [P04 — Campaign Change & Budget Impact Reviewer](02-campaign-planning/P04-budget-impact-planner.md) | WF02 | v1.2 | Final — baseline and additional tests completed |
| [P05 — Data Readiness Reviewer](03-campaign-monitoring/P05-data-readiness-reviewer.md) | WF03 | — | Not started |
| [P06 — Performance Interpreter](03-campaign-monitoring/P06-performance-interpreter.md) | WF03 | — | Not started |
| [P07 — Issue Escalation Planner](03-campaign-monitoring/P07-issue-escalation-planner.md) | WF03 | — | Not started |
| [P08 — Action Follow-Up Reviewer](04-client-reporting-followup/P08-action-followup-reviewer.md) | WF04 | — | Not started |
| [P09 — Client Report Generator](04-client-reporting-followup/P09-client-report-generator.md) | WF04 | — | Not started |
| [P10 — Report Compliance Reviewer](04-client-reporting-followup/P10-report-compliance-reviewer.md) | WF04 | — | Not started |



## 2. Consolidated Prompt Audit Log

This table summarises key revisions and outcomes. Refer to each individual prompt file for complete version histories, observed results and testing evidence.

| Prompt Version | Key Change | Observed Effect / Lesson |
|---|---|---|
| P01 — v1.0 | Initial RACE prompt | Established the email and internal-note structure; clearer grounding needed |
| P01 — v1.1 | Improved information handling | Better clarity; distinguish confirmed and missing details |
| P01 — v1.2 | Refined client-update handling | Improved consistency; prioritise updated information |
| **P01 — v1.3 (Final)** | Strengthened communication and safeguards | Passed 3 additional tests; handled incomplete, unstructured and updated inputs |
| P02 — v1.0 | Initial RACE meeting planner | 3.67/5; prioritisation and ownership needed improvement |
| P02 — v1.1 | Added priorities and accountability | 4.50/5; stronger agenda guidance and deadline grounding needed |
| **P02 — v1.2 (Final)** | Refined agenda, deadlines and approval handling | 4.83/5; passed 2 additional validation tests |
| P03 — v1.0 | Initial RACE-based KPI review | 3.83/5; misclassified CTR and generated unsupported follow-ups |
| P03 — v1.1 | Added alignment categories and objective-level checks | 4.67/5; improved accuracy but repeated findings and introduced unsupported roles |
| P03 — v1.2 | Consolidated issues and added structured handover | 4.83/5; improved usability but omitted partially aligned CTR from handover |
| **P03 — v1.3 (Final)** | Expanded handover into four KPI categories | 5.00/5 on baseline; retained all proposed KPIs and identified measurement gaps |
| P04 — v1.0 | Initial campaign change and impact review | 4.17/5; accurate budgets but repetitive actions and approval ambiguity |
| P04 — v1.1 | Prioritised follow-ups and clarified approval requirements | 4.33/5; more concise but some repetition and operational ambiguity remained |
| **P04 — v1.2 (Final)** | Clarified impact status, approvals and implementation boundaries | 5.00/5 on baseline; passed T02 and T03 with minor limitations identified |


### Evidence Organisation

- **Individual prompt files:** Complete prompt instructions, business evaluations, version histories and testing comparisons.
- **[`test-data/`](../test-data/):** Synthetic client information and test scenarios.
- **[`evaluations/`](../evaluations/):** Recorded AI-generated outputs and evaluation findings.
- **GitHub commit history:** Chronological record of prompt development and revisions.

**Evaluation approach:** Prompts are developed iteratively, with outputs reviewed for accuracy, relevance, usability and business risks. Additional validation scenarios assess performance beyond the primary test case. Human review remains required before operational use.
