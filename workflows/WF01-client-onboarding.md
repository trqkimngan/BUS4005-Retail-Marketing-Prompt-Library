# WF01 — Client Onboarding

**Business function:** Client Account Management  
**Trigger:** New-client enquiry or intake submission  
**Workflow owner:** Account Manager  
**Workflow type:** Event-triggered  
**Prompts in this workflow:** P01, P02


## 1. Section Purpose

This workflow streamlines client onboarding by reviewing intake information and client updates, identifying missing or inconsistent details, drafting personalised onboarding emails and preparing tailored kick-off meetings.

For the illustrative agency, onboarding **two clients monthly** at **30 minutes of manual preparation each** represents approximately **12 hours annually** (scenario assumptions).

The workflow addresses three challenges:

- **Repetitive communication:** Manually drafting welcome and clarification emails.
- **Inconsistent follow-up:** Overlooking client updates or requesting information already provided.
- **Meeting preparation:** Organising client-specific discussion topics and next steps.

**Expected outcome:** An approved onboarding email and a tailored kick-off agenda with relevant questions and follow-up actions.

## 2. Prompt Chain Diagram

```text
     New Client Intake Form
         + Client Updates
                │
                ▼
  ┌─────────────────────────────────┐
  │ P01 — Client Onboarding &       │
  │       Clarification Email       │
  │       Drafter                   │
  └─────────────────────────────────┘
                │
                ▼
      Account Manager Reviews
          and Sends Email
                │
                ▼
Account Manager-Verified Information
       + Outstanding Questions
                │
                ▼
  ┌─────────────────────────────────┐
  │ P02 — Client Kick-Off &         │
  │       Meeting Planner           │
  └─────────────────────────────────┘
                │
                ▼
     Account Manager Approves
          Kick-Off Plan
```

**Prompt chaining:** P02 uses confirmed client information and outstanding questions identified during P01 and subsequent client correspondence to prepare a tailored kick-off plan.

**Conditional handling:** When important details are missing or contradictory, P01 drafts relevant clarification questions. Otherwise, it prepares a welcome and next-steps email. The Account Manager determines whether clarification must be resolved before the meeting.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Client intake received | Account Manager | Confirms the correct client information and relevant updates |
| P01 output | Account Manager | Verifies client details, clarification questions and email wording before sending |
| Client response | Account Manager | Confirms updated information and outstanding questions |
| P02 output | Account Manager | Reviews meeting agenda, discussion priorities and proposed actions |
| Kick-off preparation | Account Manager | Approves the final kick-off materials |

**Approval boundary:** AI drafts communication and meeting materials but does not independently contact clients, confirm requirements, approve budgets or initiate campaigns.

## 4. Prompts

| File | Prompt | Main Output | Status |
|---|---|---|---|
| [P01-onboarding-email-drafter.md](../prompts/01-client-onboarding/P01-onboarding-email-drafter.md) | Client Onboarding & Clarification Email Drafter | Personalised welcome or clarification email | Not started |
| [P02-kickoff-planner.md](../prompts/01-client-onboarding/P02-kickoff-planner.md) | Client Kick-Off & Meeting Planner | Tailored agenda, discussion questions and follow-up actions | Not started |

**Test inputs:** Synthetic New Client Intake Forms, follow-up correspondence and expected-output criteria will be maintained in `test-data/`. Actual AI responses and iteration results will be recorded in `evaluations/`.
