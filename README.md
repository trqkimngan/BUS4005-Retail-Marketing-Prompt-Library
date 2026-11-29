# AI Prompt Library — Digital Marketing Agency Operations

> **BUS4005 | Assessment 1 — Prompt Library & Consultancy Pitch**  
> **Student:** Quy Kim Ngan Tran - 22615908    
> **Business field:** Digital Marketing Agency Operations  
> **Organisation type:** Small-to-medium Australian digital marketing agency  
> **AI platform used for testing:** OpenAI ChatGPT    
> **Portfolio status:** Completed — 10 prompts developed and tested    
> **Last updated:** 29 November 2026

## 1. What This Library Does

This library contains **10 reusable, tested and iteratively refined AI prompts across four digital marketing agency workflows**:

1. **Client Onboarding:** Client information reconciliation, communication drafting and kick-off preparation.
2. **Campaign Planning & Changes:** KPI alignment, measurement readiness and campaign change assessment.
3. **Campaign Monitoring & Issue Response:** Data-readiness review, performance interpretation and issue-response planning.
4. **Client Reporting & Follow-Up:** Action reconciliation, client report generation and evidence verification.

The proposed solution aims to improve operational efficiency, consistency and evidence-based decision-making while retaining human verification, professional judgement and approval.

All ten prompts underwent baseline and additional scenario testing, resulting in **35 evaluated versions and 25 documented revisions**.

## 2. Repository Structure & Navigation

### [Main Assessment Report — Structured Ten-Prompt Library](main-report-prompt-library.md)

The primary assessment document presenting the ten-prompt library, workflow architecture, prompting strategies, iterative evaluation, business value, responsible AI governance and implementation recommendations.

### Folder Structure
```text
BUS4005-Retail-Marketing-Prompt-Library/
│
├── README.md                         ← Portfolio overview and navigation (you are here)
├── main-report-prompt-library.md     ← Main assessment report and final prompt library
│
├── workflows/                        ← Detailed workflow design, triggers and approval boundaries
│   ├── README.md                     ← Workflow overview and prompt chaining
│   ├── WF01-client-onboarding.md
│   ├── WF02-campaign-planning.md
│   ├── WF03-campaign-monitoring.md
│   └── WF04-client-reporting-followup.md
│
├── prompts/                          ← Full prompt documentation, version histories and evaluations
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
├── evaluations/                      ← Recorded AI outputs and versioned testing evidence
└── test-data/                        ← Synthetic test scenarios and predefined answer keys
```

## 3. Supporting Documentation & Evidence

- **[Main Assessment Report](main-report-prompt-library.md):** Consolidated solution design, business evaluation, governance and implementation recommendations.
- **[Prompt Index & Audit Log](prompts/README.md):** Navigation to all ten prompts and consolidated development history.
- **[Individual Prompt Documentation](prompts/):** Complete prompt texts, intended workflows, operational problems, automation potential, risks, version histories and detailed evaluations.
- **[Workflow Guides](workflows/README.md):** Process maps, triggers, prompt chaining, conditional logic and human approval boundaries.
- **[Synthetic Test Data](test-data/):** Business scenarios, test inputs and reference information.
- **[Evaluation Evidence](evaluations/):** Recorded AI outputs and versioned testing results.
- **[GitHub Commit History](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/commits/main/):** Chronological record of development and revisions.
- **[References](main-report-prompt-library.md#references):** Scholarly and industry sources supporting the proposed solution.

**Testing limitation:** Synthetic testing demonstrates prompt performance under evaluated conditions but does not establish production reliability or actual operational savings. Human verification and approval remain essential.
