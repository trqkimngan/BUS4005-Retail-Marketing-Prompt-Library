# WF04 — Client Reporting & Follow-Up

**Business function:** Client Performance Reporting and Account Management  
**Trigger:** Scheduled reporting period or campaign closure  
**Workflow owner:** Account Manager  
**Workflow type:** Recurring and event-triggered  
**Prompts in this workflow:** P08, P09, P10

## 1. Section Purpose

This workflow standardises client reporting by reviewing previous commitments, drafting evidence-based performance reports and checking reports before delivery.

For the illustrative agency, **12 clients receiving monthly reports** at **60 minutes of preparation per report** represent approximately **144 hours annually** (scenario assumptions).

The workflow addresses three challenges:

- **Weak action follow-up:** Previous recommendations may be reported as completed without sufficient evidence.
- **Repetitive reporting:** Staff repeatedly convert verified campaign data into client-specific reports.
- **Reporting errors:** Drafts may contain unsupported explanations, inaccurate statements or non-compliant content.

**Expected outcome:** A reviewed action-status register and a client-specific performance report supported by verified evidence and approved for delivery.

## 2. Prompt Chain Diagram

```text
     Reporting period / campaign closure
                    │
                    ▼
  ┌──────────────────────────────────┐
  │ P08 — Prior-Period Action        │
  │       Follow-Up Reviewer         │
  └──────────────────────────────────┘
                    │
                    ▼
      Account Manager Verifies
             Action Statuses
                    │
                    ▼
  ┌──────────────────────────────────┐
  │ P09 — Client Performance         │
  │       Report Generator           │
  └──────────────────────────────────┘
                    │
                    ▼
  ┌──────────────────────────────────┐
  │ P10 — Report Evidence            │
  │       & Compliance Reviewer      │
  └──────────────────────────────────┘
                    │
                    ▼
      Account Manager Final Review
              & Client Delivery
```

**Prompt chaining:** P08 reviews previous actions against documented evidence. P09 combines verified action statuses, approved performance findings and client-specific reporting requirements into a draft report. P10 checks the draft against source evidence and applicable requirements.

**Review requirement:** Issues identified by P10 must be resolved and affected content rechecked before the Account Manager approves delivery.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Reporting inputs | Marketing Analyst | Confirms the accuracy and readiness of reporting data |
| P08 output | Account Manager | Verifies action statuses, overdue items and deviations |
| P09 output | Account Manager | Reviews the report narrative, client requirements and recommendations |
| P10 output | Account Manager | Resolves flagged errors, unsupported statements and confidentiality concerns |
| Final report | Account Manager | Approves and delivers the client-facing report |

**Approval boundary:** AI assists with status assessment, drafting and checking but cannot certify compliance, invent evidence, send reports or approve client-facing communication independently.

## 4. Prompts

| File | Prompt | Main Output | Status |
|---|---|---|---|
| [P08-action-followup-reviewer.md](../prompts/04-client-reporting-followup/P08-action-followup-reviewer.md) | Prior-Period Action Follow-Up Reviewer | Evidence-based action statuses, overdue flags and deviations | Not started |
| [P09-client-report-generator.md](../prompts/04-client-reporting-followup/P09-client-report-generator.md) | Client Performance Report Generator | Draft client-specific performance report | Not started |
| [P10-report-compliance-reviewer.md](../prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md) | Report Evidence & Compliance Reviewer | Evidence and compliance issue register with proposed corrections | Not started |

**Test inputs:** Synthetic prior-period action registers, follow-up evidence, verified reporting packs, client-specific reporting requirements and draft reports, maintained in `test-data/`.
