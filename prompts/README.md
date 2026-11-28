# Prompt Index & Audit Log

This folder contains **10 reusable, tested and iteratively refined AI prompts across four digital marketing agency workflows**. Individual prompt files document prompt texts, business applications, automation potential, risks, version histories and evaluation evidence.

## 1. Prompt Index

| Prompt | Workflow | Final Version |
|---|---|---|
| [P01 — Client Onboarding & Clarification Email Drafter](01-client-onboarding/P01-onboarding-email-drafter.md) | WF01 | v1.3 |
| [P02 — Client Kick-Off & Meeting Planner](01-client-onboarding/P02-kickoff-planner.md) | WF01 | v1.2 |
| [P03 — Campaign KPI & Measurement Readiness Checker](02-campaign-planning/P03-kpi-alignment.md) | WF02 | v1.3 |
| [P04 — Campaign Change & Budget Impact Reviewer](02-campaign-planning/P04-budget-impact-planner.md) | WF02 | v1.2 |
| [P05 — Campaign Data Quality & Readiness Reviewer](03-campaign-monitoring/P05-data-readiness-reviewer.md) | WF03 | v1.3 |
| [P06 — Campaign Performance & Anomaly Interpreter](03-campaign-monitoring/P06-performance-interpreter.md) | WF03 | v1.3 |
| [P07 — Campaign Issue Response & Escalation Planner](03-campaign-monitoring/P07-issue-escalation-planner.md) | WF03 | v1.2 |
| [P08 — Action Follow-Up Reviewer](04-client-reporting-followup/P08-action-follow-up-reviewer.md) | WF04 | v1.2 |
| [P09 — Client Report Generator](04-client-reporting-followup/P09-client-report-generator.md) | WF04 | v1.2 |
| [P10 — Report Evidence & Compliance Reviewer](04-client-reporting-followup/P10-report-compliance-reviewer.md) | WF04 | v1.3 |

**Testing status:** All ten prompts have completed baseline and additional scenario testing.

**Business assessment:** Refer to the [Main Assessment Report](../main-report-prompt-library.md) for the consolidated business evaluation, workflow architecture and implementation recommendations. Individual prompt files provide detailed operational assessments, automation potential, risks, design refinements and testing results.

## 2. Consolidated Prompt Audit Log

The library comprises **35 evaluated versions and 25 documented revisions**. The following table summarises the development process; complete prompt versions and evaluation evidence are available in the individual prompt files.

| Prompt Version | Key Refinement | Observed Effect |
|---|---|---|
| P01 — v1.0 | Initial RACE-inspired email drafting | Accurate information; premature questions and lengthy notes |
| P01 — v1.1 | Refined subject, questions and notes | Improved relevance; technical questions remained |
| P01 — v1.2 | Defined scope and update-handling rules | Improved scope discipline; note repetition remained |
| **P01 — v1.3** | Refined responsiveness and approval safeguards | Improved quality and adaptability (4.83/5) |
| P02 — v1.0 | Initial meeting preparation | Relevant agenda; unclear priorities and ownership |
| P02 — v1.1 | Added priorities, ownership and deadlines | Improved accountability; unsupported deadlines remained |
| **P02 — v1.2** | Refined agenda and approval boundaries | Improved agenda usability and accountability (4.83/5) |
| P03 — v1.0 | Initial KPI review | Misclassified CTR and introduced unsupported follow-ups |
| P03 — v1.1 | Added alignment and objective-level checks | Improved accuracy; repetition remained |
| P03 — v1.2 | Consolidated issues and structured handover | Improved usability; partially aligned KPI omitted |
| **P03 — v1.3** | Expanded handover categories | Improved KPI coverage and measurement assessment (5.00/5) |
| P04 — v1.0 | Initial campaign change assessment | Accurate budget interpretation; repetitive findings |
| P04 — v1.1 | Prioritised actions and clarified approvals | Improved conciseness; operational ambiguity remained |
| **P04 — v1.2** | Refined impact classifications and safeguards | Improved impact and approval assessment (5.00/5) |
| P05 — v1.0 | Initial data-readiness review | Accurate classifications; repetitive findings |
| P05 — v1.1 | Consolidated issues and follow-ups | Reduced duplication; limited revalidation guidance |
| P05 — v1.2 | Added reporting implications and revalidation | Improved actionability; unnecessary actions remained |
| **P05 — v1.3** | Refined follow-ups and reporting boundaries | Improved readiness classification and handover (5.00/5) |
| P06 — v1.0 | Initial performance interpretation | Accurate findings; repetitive investigations |
| P06 — v1.1 | Consolidated findings and prioritised actions | Reduced repetition; broad investigations remained |
| P06 — v1.2 | Refined interpretation and accuracy | Accurate insights; overlapping investigations remained |
| **P06 — v1.3** | Focused high-value investigations | Improved analytical relevance and usability (5.00/5) |
| P07 — v1.0 | Initial issue-response planning | Correct issue handling; repetitive actions |
| P07 — v1.1 | Clarified ownership, timing and escalation | Improved coordination; repeated responsibilities remained |
| **P07 — v1.2** | Consolidated actions and restricted scope | Improved accountability and escalation planning (5.00/5) |
| P08 — v1.0 | Initial action-status reconciliation | Detected discrepancies; unnecessary follow-ups |
| P08 — v1.1 | Focused discrepancy reporting | Reduced duplication and unnecessary monitoring |
| **P08 — v1.2** | Standardised assessments and unique-action counting | Improved reconciliation and summary accuracy (5.00/5) |
| P09 — v1.0 | Initial client report generation | Accurate reporting; excessive length and internal notes |
| P09 — v1.1 | Added format and conciseness controls | Improved readability; repeated limitations remained |
| **P09 — v1.2** | Refined action reporting and output boundaries | Improved client-facing report usability (4.83/5) |
| P10 — v1.0 | Initial evidence-based report review | Detected all seven issue groups; repetitive findings |
| P10 — v1.1 | Focused findings and approval boundaries | Improved clarity; optional details misclassified |
| P10 — v1.2 | Separated correction categories | Improved approval assessment; duplicate findings remained |
| **P10 — v1.3** | Strengthened client-specific verification | Improved finding precision and usability (4.83/5) |

*Scores represent final baseline evaluations using task-specific criteria.*

## 3. Evaluation & Supporting Evidence

All ten prompts underwent comparative baseline testing and additional scenario validation. Detailed evaluation criteria, results, limitations and lessons learned are documented in the individual prompt files.

**Supporting documentation:**

- **[Individual Prompt Files](#1-prompt-index):** Complete prompt texts, business applications, automation assessments, risks, version histories and detailed evaluations.
- **[Synthetic Test Data](../test-data/):** Business scenarios, test inputs and reference information.
- **[Evaluation Evidence](../evaluations/):** Recorded AI outputs and testing results.
- **[GitHub Commit History](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/commits/main/):** Chronological record of prompt development and revisions.
- **[Main Assessment Report](../main-report-prompt-library.md):** Consolidated solution design, business value, governance and implementation recommendations.

**Testing limitation:** Synthetic testing demonstrates scenario-specific effectiveness rather than production reliability or measured operational savings. Human verification remains essential.
