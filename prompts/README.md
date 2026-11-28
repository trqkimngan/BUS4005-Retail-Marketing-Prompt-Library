
# Prompt Index & Audit Log

This folder contains **10 reusable, tested and iteratively refined AI prompts across four digital marketing agency workflows**. Each prompt file documents the exact prompt text, intended workflow, problem being solved, automation potential, risks and limitations, alongside complete version histories and evaluation evidence.

## 1. Prompt Index
| Prompt | Workflow | Current Version | Status |
|---|---|---|---|
| [P01 — Client Onboarding & Clarification Email Drafter](01-client-onboarding/P01-onboarding-email-drafter.md) | WF01 | v1.3 | Final — baseline and additional tests completed |
| [P02 — Client Kick-Off & Meeting Planner](01-client-onboarding/P02-kickoff-planner.md) | WF01 | v1.2 | Final — baseline and additional tests completed |
| [P03 — Campaign KPI & Measurement Readiness Checker](02-campaign-planning/P03-kpi-alignment.md) | WF02 | v1.3 | Final — baseline tested |
| [P04 — Campaign Change & Budget Impact Reviewer](02-campaign-planning/P04-budget-impact-planner.md) | WF02 | v1.2 | Final — baseline and additional tests completed |
| [P05 — Campaign Data Quality & Readiness Reviewer](03-campaign-monitoring/P05-data-readiness-reviewer.md) | WF03 | v1.3 | Final — baseline and additional tests completed |
| [P06 — Campaign Performance & Anomaly Interpreter](03-campaign-monitoring/P06-performance-interpreter.md) | WF03 | v1.3 | Final — baseline tested |
| [P07 — Campaign Issue Response & Escalation Planner](03-campaign-monitoring/P07-issue-escalation-planner.md) | WF03 | v1.2 | Final — baseline tested |
| [P08 — Action Follow-Up Reviewer](04-client-reporting-followup/P08-action-followup-reviewer.md) | WF04 | v1.2 | Final — baseline and additional tests completed |
| [P09 — Client Report Generator](04-client-reporting-followup/P09-client-report-generator.md) | WF04 | v1.2 | Final — baseline and additional tests completed |
| [P10 — Report Evidence & Compliance Reviewer](04-client-reporting-followup/P10-report-compliance-reviewer.md) | WF04 | v1.3 | Final — baseline tested |

## 2. Consolidated Prompt Audit Log

This table summarises key design refinements and observed outcomes. Individual prompt files contain complete version histories, lessons learned, evaluation results and testing evidence.
| Prompt Version | Revision & Rationale | Observed Effect |
|---|---|---|
| P01 — v1.0 | Initial RACE-inspired structure for client communication | Accurate information handling; premature questions and lengthy notes |
| P01 — v1.1 | Refined subject guidance, questions and note requirements | Improved relevance and conciseness; technical questions remained |
| P01 — v1.2 | Defined workflow boundaries and strengthened update handling | Improved scope discipline and next-step guidance; note repetition remained |
| **P01 — v1.3 (Final)** | Improved enquiry responsiveness, note requirements and approval safeguards | Improved baseline score to 4.83/5; passed three additional tests |
| P02 — v1.0 | Initial RACE-inspired structure for meeting preparation | Relevant agenda and decision awareness; unclear priorities and action ownership |
| P02 — v1.1 | Added prioritisation, ownership, deadline guidance and output constraints | Improved accountability; limited talking points and unsupported deadlines remained |
| **P02 — v1.2 (Final)** | Refined agenda guidance, deadline grounding and approval boundaries | Improved baseline score to 4.83/5; passed two additional tests |
| P03 — v1.0 | Initial RACE-based KPI review | Misclassified CTR and introduced unsupported follow-ups |
| P03 — v1.1 | Added alignment categories and objective-level checks | Improved accuracy; repetition and unsupported roles remained |
| P03 — v1.2 | Consolidated issues and structured handover | Improved usability; omitted partially aligned CTR from handover |
| **P03 — v1.3 (Final)** | Expanded handover into four KPI categories | Retained all proposed KPIs and identified measurement gaps |
| P04 — v1.0 | Initial RACE-inspired structure for campaign change assessment | Accurate budget interpretation; repetitive findings and unsupported approval checks |
| P04 — v1.1 | Prioritised follow-ups and clarified mandatory approvals | Improved conciseness; operational ambiguity remained |
| **P04 — v1.2 (Final)** | Refined impact classifications, approval requirements and implementation safeguards | Achieved 5.00/5 in baseline testing; additional validation identified remaining status and approval limitations |
| P05 — v1.0 | Initial data-readiness assessment | Correct classifications; repeated issues and overlapping actions |
| P05 — v1.1 | Consolidated unresolved issues and limited follow-ups | Reduced duplication; omitted practical revalidation details |
| P05 — v1.2 | Added reporting implications and revalidation | Improved actionability; some repetition and unsupported approvals remained |
| **P05 — v1.3 (Final)** | Focused follow-ups and clarified reporting boundaries | Passed baseline and cross-client validation; preserved verified metrics |
| P06 — v1.0 | Initial performance and anomaly interpretation | Accurate findings; repetitive actions and unfocused handover |
| P06 — v1.1 | Consolidated anomalies and prioritised investigations | Reduced actions; broad investigations and repetition remained |
| P06 — v1.2 | Simplified interpretation and strengthened accuracy | Accurate insights; some investigations overlapped |
| **P06 — v1.3 (Final)** | Prioritised specific, high-value investigations | Produced two focused investigations without unsupported conclusions |
| P07 — v1.0 | Initial issue-response and escalation planning | Correct issue handling; repetitive actions and vague timing |
| P07 — v1.1 | Clarified ownership, timing and escalation | Improved coordination; repeated responsibilities remained |
| **P07 — v1.2 (Final)** | Consolidated actions and restricted unnecessary analysis | Clear ownership, deadlines and escalation safeguards |
| P08 — v1.0 | Initial action-status reconciliation | Detected key discrepancies; excessive repetition and follow-ups |
| P08 — v1.1 | Focused discrepancy reporting and follow-ups | Reduced duplication and unnecessary monitoring |
| **P08 — v1.2 (Final)** | Standardised AI assessments and summary counts | Accurate reconciliation; passed two additional status-handling tests |
| P09 — v1.0 | Initial audience-adaptive report generation | Accurate reporting; excessive length and internal notes |
| P09 — v1.1 | Added output-format control and concise reporting | Improved readability; repeated limitations remained |
| **P09 — v1.2 (Final)** | Refined action reporting and output boundaries | Clearer client reports; passed two format and audience tests |
| P10 — v1.0 | Initial evidence-based report review | Detected key issues; lengthy and repetitive findings |
| P10 — v1.1 | Focused findings and clarified approval boundaries | Improved clarity; optional details still misclassified |
| P10 — v1.2 | Distinguished corrections and improved approval wording | Clearer assessment; duplicate and overstated findings remained |
| **P10 — v1.3 (Final)** | Added client-specific review and stronger verification rules | Detected all seven issue groups; improved usability with minor classification limitations |


## 3. Evaluation & Supporting Evidence

Prompts were iteratively refined through comparative testing against task-specific evaluation criteria, including accuracy, evidence grounding, instruction compliance and usability. Selected prompts underwent additional validation to assess adaptability and exception handling.

**Supporting evidence:**

- **Individual prompt files:** Complete prompt documentation, version histories, evaluation criteria, results and lessons learned.
- **[Synthetic Test Data](../test-data/):** Business scenarios, test inputs and reference answers.
- **[Evaluation Evidence](../evaluations/):** Recorded AI outputs and version comparisons.
- **[GitHub Commit History](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/commits/main/):** Chronological record of prompt development and revisions.

**Testing limitation:** Synthetic testing demonstrates performance under the tested conditions, rather than production reliability or measured operational savings. Human verification remains essential before operational use.

**Consolidated assessment:** [Main Assessment Report](../main-report-prompt-library.md).
