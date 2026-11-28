# WF04 — Client Reporting & Follow-Up

**Business function:** Client Performance Reporting and Account Management  
**Trigger:** Scheduled reporting period or campaign closure  
**Workflow owner:** Account Manager  
**Workflow type:** Recurring and event-triggered  
**Prompts:** P08, P09, P10  
**Last updated:** 28 November 2026

## 1. Workflow Purpose

This workflow supports client reporting through action-status reconciliation, evidence-based report generation and quality review. It addresses inaccurate action updates, repetitive report preparation, unsupported claims and reporting errors.

**Expected outcome:** A reviewed action assessment, client-specific draft report and documented quality review identifying required corrections before human approval.

## 2. Prompt Chain Diagram

```text
          Client Reporting Cycle
                     │
                     ▼
         Verified Reporting Data
         + Action Register & Evidence
                     │
                     ▼
    ┌──────────────────────────────────┐
    │ P08 — Action Follow-Up           │
    │       Reviewer                   │
    └──────────────────────────────────┘
                     │
                     ▼
         Account Manager Verifies
              Action Updates
                     │
                     ▼
    ┌──────────────────────────────────┐
    │ P09 — Client Report              │
    │       Generator                  │
    └──────────────────────────────────┘
                     │
                     ▼
         Account Manager Reviews
               Draft Report
                     │
                     ▼
    ┌──────────────────────────────────┐
    │ P10 — Report Evidence            │
    │       & Compliance Reviewer      │
    └──────────────────────────────────┘
                     │
                     ▼
         Account Manager Verifies
              Review Findings
                     │
                     ▼
          Required Corrections
             & Final Approval
                     │
                     ▼
           Client Report Delivery
```

**Prompt chaining:** Reviewed P08 action updates and verified campaign findings inform P09 report generation. P10 reviews the draft report against supporting evidence and applicable reporting requirements.

**Conditional execution:** Each prompt can operate independently when equivalent inputs are available. Unverified information must not be presented as confirmed, and required corrections must be resolved before final approval and delivery.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Reporting inputs | Marketing Analyst | Confirm reporting data, metric readiness and documented limitations |
| P08 output | Account Manager | Verify action assessments, recorded statuses, deadlines and supporting evidence |
| P09 output | Account Manager | Review report narrative, figures, action updates and client requirements |
| P10 output | Account Manager | Verify review findings, distinguish required corrections from optional improvements and resolve confirmed issues |
| Final report | Account Manager | Confirm required corrections, approve and deliver the client-facing report |

**Approval boundary:** AI supports action-status reconciliation, report drafting and quality review but cannot independently verify source evidence, modify action records, certify compliance, approve commitments or distribute client reports.

## 4. Prompts

| Prompt | Main Output | Final Version |
|---|---|---|
| [P08 — Action Follow-Up Reviewer](../prompts/04-client-reporting-followup/P08-action-followup-reviewer.md) | Evidence-based action assessments, discrepancies and follow-ups | v1.2 |
| [P09 — Client Report Generator](../prompts/04-client-reporting-followup/P09-client-report-generator.md) | Audience-adapted, evidence-grounded client report | v1.2 |
| [P10 — Report Evidence & Compliance Reviewer](../prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md) | Required corrections, optional improvements and approval-readiness assessment | v1.3 |

**Testing status:** Baseline and additional tests completed.

**Supporting evidence:** [Test Data](../test-data/WF04-client-reporting-followup/) | [Prompt Documentation & Audit Log](../prompts/README.md) | [Evaluation Evidence](../evaluations/)
