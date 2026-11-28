# Main Assessment Report — AI Prompt Library for Digital Marketing Agency Operations

> **BUS4005 | Assessment 1 — Prompt Library & Consultancy Pitch**  
> **Student:** Quy Kim Ngan Tran  
> **Business field:** Digital Marketing Agency Operations  
> **Organisation type:** Small-to-medium Australian digital marketing agency  
> **Model tested on:** OpenAI GPT-5.6 Luna
> **Last updated:** 28 November 2026  
> **Supporting portfolio:** [GitHub Repository](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library)


## Table of Contents

1. [Business Context & Purpose](#1-business-context--purpose)
2. [Proposed AI Solution & Prompt Library Design](#2-proposed-ai-solution--prompt-library-design)
3. [Structured Ten-Prompt Library](#3-structured-ten-prompt-library)
4. [Iterative Testing & Evaluation](#4-iterative-testing--evaluation)
5. [Business Value & Automation Potential](#5-business-value--automation-potential)
6. [Risks, Governance & Human Oversight](#6-risks-governance--human-oversight)
7. [Implementation Recommendation & Conclusion](#7-implementation-recommendation--conclusion)
8. [References](#references)


## 1. Introduction

Delivering effective digital marketing requires more than campaign strategy and creative execution. Behind every client engagement are recurring tasks involving information clarification, campaign assessment, performance interpretation and reporting (Wildali, 2025). Although essential to service delivery, these activities consume staff time that could otherwise be directed towards strategic and client-focused work. Generative AI offers opportunities to streamline such activities and improve marketing productivity (Harkness et al., 2023).

Against this backdrop, this report proposes a library of **10 reusable, tested and iteratively refined AI prompts across four business workflows**, designed for a small-to-medium Australian digital marketing agency managing multiple retainer clients.

Rather than replacing professional judgement, the proposed solution integrates AI-assisted drafting, analysis and verification into existing business processes to improve operational efficiency, consistency and evidence-based decision-making while retaining human oversight and accountability.


### 2.1 Solution Overview

The proposed library supports three complementary capabilities across the digital marketing client-service lifecycle: **generation, analysis and verification**. Its ten prompts can operate independently or through structured prompt chaining, enabling reviewed outputs to inform subsequent tasks.

Reusable input placeholders, business-specific constraints and structured output requirements support consistency and adaptability across clients. The solution focuses on AI-assisted workflow automation rather than autonomous execution, retaining human verification, professional judgement and operational approval.

### 2.2 Library Summary

**Table 1. Prompt Library Summary**

| ID | Prompt | Workflow | Automation Potential | Risk Level | Status |
|---|---|---|---|---|---|
| P01 | Client Onboarding & Clarification Email Drafter | WF01 — Client Onboarding | High — drafting and information extraction | Medium | v1.3 — Tested |
| P02 | Client Kick-Off & Meeting Planner | WF01 — Client Onboarding | High — meeting preparation | Medium | v1.2 — Tested |
| P03 | Campaign KPI & Measurement Readiness Checker | WF02 — Campaign Planning & Changes | High — initial alignment and readiness checks | Medium | v1.3 — Tested |
| P04 | Campaign Change & Budget Impact Reviewer | WF02 — Campaign Planning & Changes | Medium — impact assessment and planning | High | v1.2 — Tested |
| P05 | Campaign Data Quality & Readiness Reviewer | WF03 — Campaign Monitoring & Issue Response | Medium — data-readiness assessment | Medium | v1.3 — Tested |
| P06 | Campaign Performance & Anomaly Interpreter | WF03 — Campaign Monitoring & Issue Response | High — interpretation and insight drafting | Medium | v1.3 — Tested |
| P07 | Campaign Issue Response & Escalation Planner | WF03 — Campaign Monitoring & Issue Response | Medium — issue triage and response planning | High | v1.2 — Tested |
| P08 | Action Follow-Up Reviewer | WF04 — Client Reporting & Follow-Up | Medium — action-status reconciliation | Medium | v1.2 — Tested |
| P09 | Client Report Generator | WF04 — Client Reporting & Follow-Up | High — report drafting and synthesis | High | v1.2 — Tested |
| P10 | Report Evidence & Compliance Reviewer | WF04 — Client Reporting & Follow-Up | High — evidence and requirement checking | Medium | v1.3 — Tested |

**Automation potential** reflects the extent of AI assistance and human intervention required:

- **High:** AI performs most of the intended task, subject to human verification.
- **Medium:** AI supports substantial components but requires human judgement or validation.
- **Low:** AI provides limited assistance, with execution remaining predominantly human-led.

**Risk level** reflects the likelihood and potential business consequences of AI output errors:

- **High:** Significant financial, operational or reputational consequences.
- **Medium:** Moderate consequences, including rework or operational disruption.
- **Low:** Limited and readily reversible consequences.

These are qualitative, task-specific assessments rather than measured automation or risk rates. High automation potential does not imply autonomous execution; all prompts remain subject to defined human review and approval requirements.

**Supporting documentation:** [Prompt Index & Audit Log](prompts/README.md).

### 2.3 Workflow Architecture & Prompt Chaining

The four workflows are organised around the digital marketing agency client-service lifecycle, connecting client requirements, campaign planning, performance monitoring and reporting. Prompt chaining enables reviewed outputs to inform subsequent tasks, supporting consistency and reducing repetitive information handling.

**Figure 1. Prompt Chaining Architecture**

```text
WF01 — CLIENT ONBOARDING
P01 (Onboarding Email) → P02 (Kick-Off Planning)

WF02 — CAMPAIGN PLANNING & CHANGES
P03 (KPI Readiness) → P04 (Change & Budget Impact)

WF03 — CAMPAIGN MONITORING & ISSUE RESPONSE
P05 (Data Readiness) → P06 (Performance Interpretation) → P07 (Issue Response)

WF04 — CLIENT REPORTING & FOLLOW-UP
P08 (Action Review) → P09 (Report Generation) → P10 (Compliance Review)
```

**Workflow relationships:** The workflows represent a connected client-service lifecycle, where confirmed client requirements inform campaign planning, verified performance findings support reporting, and reporting outcomes inform future campaign decisions.

**Operational boundaries:** Prompts can operate independently or sequentially, depending on business needs and input availability. Information transfers are subject to human verification, while data validation, authoritative calculations, operational decisions and approvals remain outside autonomous AI execution.

**Supporting documentation:** [Workflow Overview](workflows) — detailed process maps, triggers, conditional logic, responsibilities and human approval checkpoints.
### 2.4 Prompting Strategies & Design Rationale

| Prompting Strategy | Applicable Prompts | Application & Design Rationale |
|---|---|---|
| RACE framework | | |
| Structured extraction | | |
| Conditional logic & branching | | |
| Grounding constraints | | |
| Structured / JSON output | | |
| Fixed taxonomies | | |
| Prompt chaining | | |
| Client-specific variables | | |
| Evidence verification | | |

<!-- Explain why these prompting techniques are appropriate for the selected business workflows, supported by relevant references. -->

---

## 3. Structured Ten-Prompt Library

This section presents the ten final tested prompts, organised by business workflow. Each prompt contains the five required assessment fields, with detailed development histories and evaluation evidence available in the individual prompt documentation.

### WF01 — Client Onboarding

**Workflow documentation:** [WF01 — Client Onboarding](workflows/WF01-client-onboarding.md)

### 3.1 P01 — Client Onboarding & Clarification Email Drafter

**Final version:** v1.3  
**Workflow:** WF01 — Client Onboarding

#### 01. Prompt Text

<!-- Insert the complete final tested prompt. -->

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P01 — Full Prompt Documentation, Version History & Evaluation](prompts/01-client-onboarding/P01-onboarding-email-drafter.md)

---

### 3.2 P02 — Client Kick-Off & Meeting Planner

**Final version:** v1.2  
**Workflow:** WF01 — Client Onboarding

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P02 — Full Prompt Documentation, Version History & Evaluation](prompts/01-client-onboarding/P02-kickoff-planner.md)

---

### WF02 — Campaign Planning & Changes

**Workflow documentation:** [WF02 — Campaign Planning & Changes](workflows/WF02-campaign-planning.md)

### 3.3 P03 — Campaign KPI & Measurement Readiness Checker

**Final version:** v1.3  
**Workflow:** WF02 — Campaign Planning & Changes

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P03 — Full Prompt Documentation, Version History & Evaluation](prompts/02-campaign-planning/P03-kpi-alignment.md)

---

### 3.4 P04 — Campaign Change & Budget Impact Reviewer

**Final version:** v1.2  
**Workflow:** WF02 — Campaign Planning & Changes

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P04 — Full Prompt Documentation, Version History & Evaluation](prompts/02-campaign-planning/P04-budget-impact-planner.md)

---

### WF03 — Campaign Monitoring & Issue Response

**Workflow documentation:** [WF03 — Campaign Monitoring & Issue Response](workflows/WF03-campaign-monitoring.md)

### 3.5 P05 — Campaign Data Quality & Readiness Reviewer

**Final version:** v1.3  
**Workflow:** WF03 — Campaign Monitoring & Issue Response

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P05 — Full Prompt Documentation, Version History & Evaluation](prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md)

---

### 3.6 P06 — Campaign Performance & Anomaly Interpreter

**Final version:** v1.3  
**Workflow:** WF03 — Campaign Monitoring & Issue Response

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P06 — Full Prompt Documentation, Version History & Evaluation](prompts/03-campaign-monitoring/P06-performance-interpreter.md)

---

### 3.7 P07 — Campaign Issue Response & Escalation Planner

**Final version:** v1.2  
**Workflow:** WF03 — Campaign Monitoring & Issue Response

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P07 — Full Prompt Documentation, Version History & Evaluation](prompts/03-campaign-monitoring/P07-issue-escalation-planner.md)

---

### WF04 — Client Reporting & Follow-Up

**Workflow documentation:** [WF04 — Client Reporting & Follow-Up](workflows/WF04-client-reporting-followup.md)

### 3.8 P08 — Action Follow-Up Reviewer

**Final version:** v1.2  
**Workflow:** WF04 — Client Reporting & Follow-Up

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P08 — Full Prompt Documentation, Version History & Evaluation](prompts/04-client-reporting-followup/P08-action-followup-reviewer.md)

---

### 3.9 P09 — Client Report Generator

**Final version:** v1.2  
**Workflow:** WF04 — Client Reporting & Follow-Up

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P09 — Full Prompt Documentation, Version History & Evaluation](prompts/04-client-reporting-followup/P09-client-report-generator.md)

---

### 3.10 P10 — Report Evidence & Compliance Reviewer

**Final version:** v1.3  
**Workflow:** WF04 — Client Reporting & Follow-Up

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P10 — Full Prompt Documentation, Version History & Evaluation](prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md)

---

## 4. Iterative Testing & Evaluation

### 4.1 Testing & Evaluation Methodology

<!-- Explain the testing environment, model, synthetic scenarios, reference answers, evaluation criteria, scoring methods and iterative refinement process. -->

### 4.2 Consolidated Iteration Results

| Prompt | Versions Tested | Key Refinement | Observed Effect | Lesson Learned |
|---|---|---|---|---|
| P01 | | | | |
| P02 | | | | |
| P03 | | | | |
| P04 | | | | |
| P05 | | | | |
| P06 | | | | |
| P07 | | | | |
| P08 | | | | |
| P09 | | | | |
| P10 | | | | |

### 4.3 Additional Testing & Validation

| Prompt | Additional Test Scenario | Evaluation Focus | Observed Result |
|---|---|---|---|
| | | | |

<!-- Summarise additional testing conducted beyond the baseline scenarios, including adaptability, missing information, alternative client requirements and exception handling. -->

### 4.4 Key Findings & Remaining Limitations

<!-- Critically evaluate observed improvements, effective prompting techniques, remaining weaknesses and implications for business use. -->

**Supporting evidence:**

- [Prompt Index & Audit Log](prompts/README.md)
- [Recorded AI Outputs & Evaluation Evidence](evaluations/)
- [Synthetic Test Data & Reference Answers](test-data/)

---

## 5. Business Value & Automation Potential

### 5.1 Operational & Strategic Value

| Workflow | Expected Operational Benefit | Expected Strategic Benefit |
|---|---|---|
| WF01 — Client Onboarding | | |
| WF02 — Campaign Planning & Changes | | |
| WF03 — Campaign Monitoring & Issue Response | | |
| WF04 — Client Reporting & Follow-Up | | |

### 5.2 Estimated Workload & Efficiency Opportunity

| Workflow | Workload Assumptions | Estimated Annual Workload | AI-Assisted Opportunity |
|---|---|---:|---|
| WF01 — Client Onboarding | | | |
| WF02 — Campaign Planning & Changes | | | |
| WF03 — Campaign Monitoring & Issue Response | | | |
| WF04 — Client Reporting & Follow-Up | | | |
| **Total** | | | |

<!-- Distinguish illustrative workload estimates, potential efficiency improvements and actual observed testing results. -->

### 5.3 Business Success Measures

| Business Objective | Proposed Performance Measure | Evaluation Approach |
|---|---|---|
| Operational efficiency | | |
| Output accuracy | | |
| Process consistency | | |
| Reduced rework | | |
| Staff usability | | |
| Responsible AI use | | |

**Supporting evidence:** [Research & Evidence](research/README.md)

---

## 6. Risks, Governance & Human Oversight

### 6.1 Cross-Workflow Risks & Mitigations

| Risk | Potential Business Consequence | Mitigation & Governance Control |
|---|---|---|
| Hallucination and unsupported claims | | |
| Incomplete or unreliable inputs | | |
| Client confidentiality and privacy | | |
| Overreliance on AI | | |
| Unauthorised commitments or operational actions | | |
| Inconsistent outputs | | |

### 6.2 Human Responsibilities & Approval Boundaries

| Workflow | Responsible Role | AI-Assisted Responsibilities | Human Approval Boundary |
|---|---|---|---|
| WF01 — Client Onboarding | Account Manager | | |
| WF02 — Campaign Planning & Changes | Digital Marketing Specialist | | |
| WF03 — Campaign Monitoring & Issue Response | Marketing Analyst / Digital Marketing Specialist | | |
| WF04 — Client Reporting & Follow-Up | Account Manager | | |

### 6.3 Solution Limitations

<!-- Discuss synthetic testing limitations, model variability, input dependencies, manual information transfer, integration requirements and the distinction between a tested prompt library and a production-ready automated system. -->

**Supporting documentation:** [Workflow Overview & Individual Workflow Guides](workflows/README.md)

---

## 7. Implementation Recommendation & Conclusion

### 7.1 Implementation Recommendation

| Stage | Recommended Action | Evaluation & Decision Criteria |
|---|---|---|
| Stage 1 — Controlled Pilot | | |
| Stage 2 — Evaluation & Refinement | | |
| Stage 3 — Conditional Scaling | | |

<!-- Recommend an appropriate adoption approach, considering business value, implementation readiness, human oversight and remaining risks. -->

### 7.2 Conclusion

<!-- Summarise the proposed solution, observed evaluation findings, business value, limitations and final recommendation. -->

---

## References

<!-- Insert verified APA 7 references in alphabetical order. Ensure every listed source corresponds to an in-text citation. -->

<!-- Reference categories:
- Digital marketing agency operations and industry context
- Business workload assumptions and operational challenges
- Prompt engineering frameworks and techniques
- Generative AI evaluation and model limitations
- AI governance, privacy and responsible use
- AI adoption and implementation
-->

**Supporting research documentation:** [Research & Evidence](research/README.md)
