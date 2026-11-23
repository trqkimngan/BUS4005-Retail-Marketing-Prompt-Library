# WF01 — Client Onboarding

**Business function:** Client Account Management  
**Trigger:** New-client enquiry or intake submission  
**Workflow owner:** Account Manager  
**Workflow type:** Event-triggered  
**Prompts in this workflow:** P01, P02

## 1. Section Purpose

This workflow streamlines client onboarding at a digital marketing agency, from initial enquiries to kick-off meeting preparation. It uses AI-assisted prompts to draft personalised client communications, track outstanding information and prepare tailored meeting plans.

The workflow addresses repetitive email drafting, inconsistent handling of client updates and time-consuming meeting preparation. Both prompts support faster, more consistent onboarding while retaining Account Manager review and approval.

**Expected outcome:** A reviewed onboarding email and internal note, followed by a client-specific kick-off agenda with discussion priorities and proposed follow-up actions.

## 2. Prompt Chain Diagram

```text
New Client Enquiry / Intake
       + Client Updates
              │
              ▼
┌───────────────────────────────┐
│ P01 — Onboarding Email        │
│       + Internal Note         │   (Initial enquiry stage)
└───────────────────────────────┘
              │
              ▼
   Account Manager Reviews
        and Sends Email
              │
              ▼
   Client Confirms Engagement
       + Further Updates
       + Updated Internal Note      (Before scheduled meeting)
       + Meeting Details            
              │
              ▼
┌───────────────────────────────┐
│ P02 — Kick-Off Planner        │
└───────────────────────────────┘
              │
              ▼
      Account Manager Reviews
      and Approves Plan
              │
              ▼
        Client Kick-Off
     + Confirmed Next Steps
```

**Prompt chaining:** P01 generates a draft onboarding email and internal note from client intake information and updates. Following client confirmation, the Account Manager updates the internal note with relevant developments. P02 uses this updated note, meeting details and an optional agency agenda to prepare a tailored kick-off plan.

**Conditional handling:** Missing or inconsistent information is flagged for clarification. Unresolved decisions, including those requiring absent decision-makers, remain visible in the meeting plan rather than being treated as approved.

## 3. Human-in-the-Loop Points

| Step | Human Action Required |
|---|---|
| Client intake | Account Manager verifies client information and updates |
| P01 output | Account Manager reviews and sends the email; verifies the internal note |
| Client confirmation | Account Manager updates the internal note and confirms meeting details |
| P02 output | Account Manager reviews discussion priorities, agenda timing, approval dependencies and proposed actions |
| Kick-off follow-up | Account Manager confirms agreed decisions, action owners and deadlines |

**Approval boundary:** AI drafts communication and meeting materials but does not independently contact clients, approve advertising budgets, confirm unresolved decisions or initiate campaigns.

## 4. Prompts

| File | Prompt | Status |
|---|---|---|
| [P01-onboarding-email-drafter.md](../prompts/01-client-onboarding/P01-onboarding-email-drafter.md) | Client Onboarding & Clarification Email Drafter | Tested — v1.3 |
| [P02-kickoff-planner.md](../prompts/01-client-onboarding/P02-kickoff-planner.md) | Client Kick-Off & Meeting Planner | Tested — v1.2 |

**Testing evidence:** Detailed prompt iterations, test data, results and additional validation are available in the individual prompt files and the [Prompt Index & Audit Log](../prompts/README.md).
