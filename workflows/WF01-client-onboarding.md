# WF01 — Client Onboarding

**Business function:** Client Account Management  
**Trigger:** New-client enquiry or intake submission  
**Workflow owner:** Account Manager  
**Workflow type:** Event-triggered  
**Prompts:** P01, P02  
**Last updated:** 28 November 2026

## 1. Workflow Purpose

This workflow streamlines initial client communication and kick-off preparation through AI-assisted information reconciliation, email drafting and meeting planning. It addresses repetitive administrative work, inconsistent client updates and unresolved onboarding requirements.

**Expected outcome:** A reviewed onboarding email and internal note, followed by a client-specific kick-off plan with prioritised discussion topics and proposed follow-up actions.


## 2. Prompt Chain Diagram

```text
       New Client Enquiry / Intake
              + Client Updates
                     │
                     ▼
      ┌──────────────────────────────┐
      │ P01 — Onboarding Email       │
      │       + Internal Note        │
      └──────────────────────────────┘
                     │
                     ▼
          Account Manager Reviews
             and Sends Email
                     │
                     ▼
          Client Confirms Engagement
              + Further Updates
              + Updated Internal Note
              + Meeting Details
                     │
                     ▼
      ┌──────────────────────────────┐
      │ P02 — Kick-Off Planner       │
      └──────────────────────────────┘
                     │
                     ▼
          Account Manager Reviews
             and Approves Plan
                     │
                     ▼
               Client Kick-Off
            + Confirmed Next Steps
```

**Prompt chaining:** The reviewed P01 internal note, subsequent client updates and meeting details inform P02. An agency agenda may also be supplied where available.

**Conditional execution:** P02 follows confirmed client engagement. Missing information and unresolved decisions remain subject to human clarification and approval.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Client intake | Account Manager | Verify client information and updates |
| P01 output | Account Manager | Verify the internal note, approve and send the email |
| Client confirmation | Account Manager | Update the internal note and confirm meeting details |
| P02 output | Account Manager | Verify priorities, agenda timing, approval dependencies and proposed actions |
| Kick-off follow-up | Account Manager | Confirm agreed decisions, owners and deadlines |

**Approval boundary:** AI drafts communication and meeting materials but does not independently contact clients, approve budgets, confirm unresolved decisions or initiate campaigns.

## 4. Prompts

| Prompt | Main Output | Final Version |
|---|---|---|
| [P01 — Client Onboarding & Clarification Email Drafter](../prompts/01-client-onboarding/P01-onboarding-email-drafter.md) | Client email and internal onboarding note | v1.3 |
| [P02 — Client Kick-Off & Meeting Planner](../prompts/01-client-onboarding/P02-kickoff-planner.md) | Discussion priorities, timed agenda and follow-up actions | v1.2 |

**Testing status:** Baseline and additional tests completed.

**Supporting evidence:** [Test Data](../test-data/WF01-client-onboarding/) | [Prompt Documentation & Audit Log](../prompts/README.md) | [Evaluation Evidence](../evaluations/)
