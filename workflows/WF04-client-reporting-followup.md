# WF04 — Client Reporting & Follow-Up

**Business function:** Client Performance Reporting and Account Management  
**Trigger:** Scheduled reporting period or campaign closure  
**Workflow owner:** Account Manager  
**Workflow type:** Recurring and event-triggered  
**Prompts in this workflow:** P08, P09, P10  
**Last updated:** 27 November 2026



## 1. Section Purpose

This workflow supports client reporting through three activities: reviewing documented action progress, drafting evidence-based campaign reports and checking report accuracy and compliance before delivery.

For the illustrative agency, **12 clients receiving monthly reports** at **60 minutes of preparation per report** represent approximately **144 hours of reporting preparation annually**. 
The workflow addresses three challenges:

- **Weak action follow-up:** Previous commitments may be incorrectly classified as completed, overdue or on track without sufficient evidence.
- **Repetitive reporting:** Account Managers repeatedly convert verified campaign findings and action updates into client-facing reports.
- **Reporting errors:** Drafts may contain unsupported claims, omitted disclosures, prohibited metrics or cross-client information.

**Expected outcome:** An evidence-based action-status review, a client-specific draft report and a documented quality review identifying any corrections required before human approval.



## 2. Prompt Chain Diagram

```text
       Client Reporting Cycle
                 |
                 v
     Verified Reporting Data
       & Action Register
                 |
                 v
 +----------------------------------+
 | P08 — Action Follow-Up           |
 |       Reviewer                   |
 +----------------------------------+
                 |
                 v
     Account Manager Verifies
          Action Statuses
                 |
                 v
 +----------------------------------+
 | P09 — Client Report              |
 |       Generator                  |
 +----------------------------------+
                 |
                 v
 +----------------------------------+
 | P10 — Report Evidence            |
 |       & Compliance Reviewer      |
 +----------------------------------+
                 |
                 v
       Account Manager Reviews
         & Approves Delivery
```

**Prompt chaining:** P08 reviews documented action progress against recorded statuses and supporting evidence. P09 converts verified campaign results and confirmed action updates into a client-facing report adapted to the audience, template and requested format. P10 reviews the draft against reference information to identify factual errors, unsupported claims, missing requirements and unapproved commitments.

**Workflow flexibility:** Each prompt can operate independently when equivalent information is supplied. Missing or unverified information must not be presented as confirmed, and required corrections must be resolved before report approval.

**Human oversight:** The Account Manager verifies action progress, reviews AI findings and approves the final report. AI does not modify action records, approve commitments or distribute client reports.

## 3. Human-in-the-Loop Points

| Step | Responsible Role | Human Action Required |
|---|---|---|
| Reporting inputs | Marketing Analyst | Confirms reporting data, metric readiness and documented limitations |
| P08 output | Account Manager | Verifies action classifications, deadlines and missing progress evidence |
| P09 output | Account Manager | Reviews the draft narrative, reported figures, action updates and client requirements |
| P10 output | Account Manager | Resolves inaccurate or unsupported claims, missing requirements, undisclosed limitations and confidentiality concerns |
| Final report | Account Manager | Approves and delivers the client-facing report after required corrections |

**Approval boundary:** AI supports action-status classification, report drafting and quality review. It cannot independently verify source evidence, certify compliance, approve client commitments or deliver reports without authorised human review.


## 4. Prompts

| File | Prompt | Main Output | Primary Strategy | Status |
|---|---|---|---|---|
| [P08-action-followup-reviewer.md](../prompts/04-client-reporting-followup/P08-action-followup-reviewer.md) | Action Follow-Up Reviewer | Evidence-based action assessments, discrepancies and follow-ups | Rule-based status reconciliation and evidence checking | v1.2 — Final; baseline and additional tests passed |
| [P09-client-report-generator.md](../prompts/04-client-reporting-followup/P09-client-report-generator.md) | Client Report Generator | Audience-adapted, evidence-grounded client report | RACE, template-guided generation and audience adaptation | v1.2 — Final; baseline and additional tests passed |
| [P10-report-compliance-reviewer.md](../prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md) | Report Evidence & Compliance Reviewer | Required corrections, optional improvements and approval-readiness assessment | Evidence-based verification and checklist prompting | v1.3 — Final; baseline tested |

**Test inputs:** Synthetic action registers, progress evidence, verified campaign reporting briefs, client reporting preferences and draft reports maintained in `test-data/WF04-client-reporting-followup/`.
