# WF01 — Client Onboarding

**Business function:** Client Account Management  
**Trigger:** New-client enquiry or intake submission  
**Workflow owner:** Account Manager  
**Workflow type:** Event-triggered  
**Prompts in this workflow:** P01, P02


## 1. Section Purpose

This workflow standardises client onboarding by reviewing core client information, identifying missing or inconsistent details, and preparing tailored kick-off materials.

For the illustrative agency, onboarding **two clients per month** at **30 minutes of manual preparation each** represents approximately **12 hours annually** (scenario assumptions).

The workflow addresses three challenges:

- **Incomplete information:** Missing, contradictory or undecided client details.
- **Inconsistent preparation:** Important clarification questions may be overlooked.
- **Repetitive administration:** Manual intake reviews and kick-off planning.

**Expected outcome:** A verified onboarding information register, prioritised clarification questions and an approved kick-off agenda.

## 2. Prompt Chain Diagram

```text
New-client enquiry / intake
            │
            ▼
P01 · Onboarding Information
    & Consistency Checker
            │
            ▼
Account Manager verifies
findings and information gaps
            │
     ┌──────┴──────────┐
     │                 │
Sufficient for     Clarification
kick-off planning     required
     │                 │
     │                 ▼
     │          Request information
     │          and recheck P01
     │                 │
     ◄─────────────────┘
     │
     ▼
P02 · Client Kick-Off
    & Clarification Planner
     │
     ▼
Account Manager reviews
and approves materials
     │
     ▼
Approved kick-off plan
```

**Prompt chaining:** P02 uses the original client intake and Account Manager-verified P01 findings. Information classified as `MISSING`, `UNDECIDED` or `CONTRADICTORY` informs the meeting questions without being treated as confirmed facts.

Not all unresolved information blocks a kick-off meeting. The Account Manager decides whether clarification is needed beforehand or can be addressed during the meeting.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Client intake received | Account Manager | Confirms authorised inputs and the correct client information |
| P01 output | Account Manager | Verifies information classifications, genuine contradictions and feasibility concerns |
| Clarification decision | Account Manager | Determines whether to request information before the meeting |
| P02 output | Account Manager | Reviews the agenda, prioritised questions and follow-up tasks |
| Client communication | Account Manager | Approves and sends kick-off materials |

**Approval boundary:** AI supports information review and meeting preparation but does not independently contact clients, confirm requirements, approve budgets or initiate campaign activities.

## 4. Prompts

| File | Prompt | Main Output | Status |
|---|---|---|---|
| [P01-onboarding-consistency-checker.md](../prompts/01-client-onboarding/P01-onboarding-consistency-checker.md) | Client Onboarding Information & Consistency Checker | Onboarding information register, contradictions and clarification needs | Not started |
| [P02-kickoff-planner.md](../prompts/01-client-onboarding/P02-kickoff-planner.md) | Client Kick-Off & Clarification Planner | Tailored meeting agenda, prioritised questions and follow-up tasks | Not started |

**P01 scope:** Uses an eight-field core intake checklist and classifies information as `PRESENT`, `MISSING`, `UNDECIDED`, `CONTRADICTORY` or `NOT_APPLICABLE`. Feasibility concerns are recorded separately from genuine contradictions.

**Test inputs:** Synthetic client intake examples and predefined answer keys will be maintained in `test-data/`. Actual prompt responses and iteration results will be documented in `evaluations/`.
