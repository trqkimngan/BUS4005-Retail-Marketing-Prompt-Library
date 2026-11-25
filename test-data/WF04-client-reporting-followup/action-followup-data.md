# P08 — Action Follow-Up Review Test Data

**Purpose:** Synthetic client action records, progress evidence and agency status definitions for testing P08 — Action Follow-Up Reviewer.

**Scenario:** T01 — GlowCo Skincare Action Follow-Up Reconciliation

## 1. Review Context

```text
Client: GlowCo Skincare
Campaign: Online Sales Campaign
Review date: 25 November 2026
Reporting cycle: November 2026

Purpose: Review previously agreed campaign actions before preparing the next client performance report.

Reviewer: Account Manager

Review instructions:
- Assess action progress using the supplied records and evidence.
- Preserve existing action statuses, owners and deadlines.
- Identify discrepancies, overdue commitments and missing evidence.
- Do not assume that a recorded status accurately reflects progress.
```

## 2. Agency Status Definitions

```text
The agency uses the following action-register statuses:

Completed:
The action has been recorded as finished.

In Progress:
The action has started but has not been recorded as completed.

Pending:
The action has been recorded as not yet started.

Blocked:
The action has been recorded as unable to progress because of an identified dependency or obstacle.

These statuses describe what is recorded in the action register. They are not independently verified evidence of actual progress.

The Account Manager must confirm any discrepancy before updating the register.
```

## 3. Prior-Period Action Register

| Action ID | Action | Recorded Status | Owner | Deadline |
|---|---|---|---|---|
| A01 | Update Google Ads negative keyword list | Completed | Google Ads Specialist | 10 Nov 2026 |
| A02 | Investigate Google Ads click decline | In Progress | Google Ads Specialist | 12 Nov 2026 |
| A03 | Prepare replacement Meta Ads creative | In Progress | Meta Ads Specialist | 28 Nov 2026 |
| A04 | Reconcile purchase tracking data | Completed | Analytics Lead | 17 Nov 2026 |
| A05 | Review the client reporting template | Pending | Account Manager | 30 Nov 2026 |
| A06 | Confirm revised campaign landing-page content | Blocked | Content Specialist | 20 Nov 2026 |
| A07 | Document the weekly campaign reporting process | In Progress | Marketing Analyst | Not recorded |
| A08 | Archive the previous campaign performance report | Completed | Account Manager | 14 Nov 2026 |

## 4. Documented Progress Evidence

```text
A01 — Google Ads Negative Keyword Update
- Updated negative keyword list uploaded on 9 November 2026.
- Google Ads Specialist confirmed completion in the task register on 10 November.
- No unresolved issues recorded.

A02 — Google Ads Click Decline Investigation
- Last progress note recorded on 3 November 2026.
- No investigation findings or subsequent progress updates are available.
- Recorded deadline was 12 November 2026.
- Action remains marked In Progress.

A03 — Meta Ads Replacement Creative
- Replacement creative draft uploaded on 23 November 2026.
- Meta Ads Specialist confirmed that creative review is underway.
- No documented delay or blocker.
- Deadline is 28 November 2026.

A04 — Purchase Tracking Reconciliation
- Action register shows Completed.
- Analytics Lead's latest note, dated 18 November, states that Google Ads purchase-event reconciliation remains unresolved.
- No completed reconciliation report or confirmation is available.
- No revised completion deadline has been documented.

A05 — Client Reporting Template Review
- Recorded status is Pending.
- No work has started.
- Deadline is 30 November 2026.
- No delay or issue has been documented.

A06 — Landing-Page Content Confirmation
- Content Specialist submitted revised content on 15 November 2026.
- Client approval was still outstanding as of 24 November.
- The action remains marked Blocked.
- Recorded deadline was 20 November 2026.
- No revised deadline has been agreed.

A07 — Weekly Reporting Process Documentation
- Action register shows In Progress.
- Draft documentation was uploaded on 19 November 2026.
- No deadline is recorded.
- No completion confirmation is available.

A08 — Previous Campaign Report Archive
- Completed report was uploaded to the approved archive on 13 November 2026.
- Account Manager confirmed archival completion on 14 November.
- No further action is outstanding.
```

## 5. Known Record Limitations

```text
- A02 has no documented progress after 3 November and its recorded deadline has passed.
- A04 is recorded as Completed, but the latest supporting evidence indicates that reconciliation remains unresolved.
- A06 remains blocked by client approval and its recorded deadline has passed.
- A07 has documented progress but no recorded deadline.
- No updated deadlines or completion confirmations are available beyond those explicitly provided.
- Missing records must not be treated as evidence of completion.
- The AI must not change recorded statuses or assume that an action has been resolved.
```

**Data note:** All client details, action records, dates and supporting evidence are fictional. This dataset is designed to test evidence-based status reconciliation, discrepancy detection, deadline handling and follow-up accuracy rather than campaign performance analysis.
