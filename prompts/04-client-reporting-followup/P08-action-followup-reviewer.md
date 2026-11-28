# P08 — Action Follow-Up Reviewer

**Workflow:** WF04 — Client Reporting & Follow-Up  
**Step:** 1 of 3 | **User:** Account Manager  
**Current version:** v1.2 | **Status:** Final — baseline and additional tests completed  
**Updated:** 28 November 2026

## 1. Prompt Text (Current Version: v1.2)

**Prompting strategies:** RACE-inspired structure, role framing, evidence-based reconciliation, rule-based classification, conditional instructions, grounding constraints and unique-action counting.

**Design rationale:** Role framing and structured output patterns support reusable, task-specific responses (White et al., 2023). P08 separates recorded statuses from AI assessments and applies consistent evidence-based rules to improve reconciliation accuracy and portability across agency status systems.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with relevant client information and action records.
```text
Role:
You are an Account Operations Assistant at an Australian digital marketing agency.

Action:
Review the action register for [CLIENT_NAME]. Compare recorded statuses with documented progress, identify discrepancies and recommend necessary follow-ups.

Context:
Assess action progress as of [REVIEW_DATE], using the supplied action register, supporting evidence and agency status definitions.
Status Rules:
- Preserve the agency's recorded status categories and their meanings where supplied. Do not introduce or replace agency status categories.
- Keep recorded statuses separate from AI assessments.
- Use these evidence-based assessment labels regardless of the agency's status system:
  - COMPLETED: Documented evidence confirms the action is finished.
  - ON_TRACK: The action remains open, its deadline has not passed and no delay is documented.
  - OVERDUE: The action remains open and its confirmed deadline is earlier than the review date.
  - CANNOT_DETERMINE: Evidence is insufficient or contradictory, including an open action without a confirmed deadline.
- Where no agency status definitions are supplied, apply the same assessment rules without assuming the meaning of undefined recorded statuses.
- Preserve the original recorded status regardless of the AI assessment.

Expected Output:
1. Action Follow-Up Review
- Provide one concise table showing each action ID, action, recorded status, AI assessment, owner, deadline and required follow-up.
- Explain discrepancies briefly within the AI assessment column.
- Use "None required" where no specific follow-up is necessary.
2. Follow-Up Priorities
- Briefly summarise overdue actions, unsupported completion claims and missing information requiring confirmation.
- End with a short summary identifying the unique action IDs requiring attention and those without identified issues. Ensure the counts match the listed IDs.
- Do not repeat every action or create a separate assessment table.

Constraints:
- Use only supplied records, evidence and status definitions; do not invent information or commitments.
- Preserve original action IDs, statuses, owners and deadlines without modifying records or approving changes.
- Explain unsupported or contradictory statuses using available evidence and identify what needs confirmation.
- Use "NEEDS CONFIRMATION" in the follow-up column when evidence is insufficient or contradictory; do not guess. This is a review flag, not an agency status.
- Flag overdue actions only when a confirmed deadline is earlier than the review date.
- Recommend follow-ups only for identified issues; avoid routine monitoring, repetition and duplicate recommendations.
- Count each action only once in the overall summary, even if it has multiple issues.

Tone: Professional, concise and evidence-based.

Action Register:
[ACTION_REGISTER]

Status Definitions (enter "None" if unavailable):
[STATUS_DEFINITIONS]
```

### Placeholders & Input Requirements

| Placeholder | Input | Source | Required |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Client records | Yes |
| `[REVIEW_DATE]` | Date used to assess progress and deadlines | Reporting schedule or Account Manager | Yes |
| `[ACTION_REGISTER]` | Action IDs, descriptions, recorded statuses, owners, deadlines and progress evidence | Action registers, meeting records and progress updates | Yes |
| `[STATUS_DEFINITIONS]` | Existing status categories and their meanings | Agency procedures | Enter `None` if unavailable |

**Input guidance:** Supply the action register with available progress evidence and status definitions. Recorded statuses must remain separate from AI assessments; `NEEDS CONFIRMATION` is a follow-up flag, not an agency status.

## 2. Intended Workflow or Task

**Trigger:** Scheduled client reporting cycle or review of previously agreed actions.  
**User:** Account Manager.  
**Output:** Evidence-based action assessments, identified discrepancies and prioritised follow-ups.

P08 reconciles recorded action statuses against documented progress and agreed deadlines. Account Manager-verified findings inform [P09 — Client Report Generator](P09-client-report-generator.md). P08 operates independently using documented action records, including approved actions from previous workflows where relevant.

**Workflow boundary:** Independent completion verification, record modification, responsibility reassignment, new commitments and client communication remain outside its scope.

## 3. Problem Being Solved

Account Managers manually reconcile recorded action statuses against progress evidence and agreed deadlines. Outdated records, unsupported completion claims and inconsistent status definitions may result in misleading client updates and overlooked commitments.

For an illustrative agency conducting 24 action-register reviews monthly, at 40 minutes per review, these activities represent approximately **192 hours of annual workload**.

**Pain points addressed:**

- Inconsistent recorded statuses and documented progress.
- Unsupported completion claims.
- Overdue actions hidden within outdated registers.
- Missing deadlines, owners or progress evidence.
- Inconsistent status terminology across agencies and clients.

P08 standardises action-status reconciliation, supporting accurate client reporting and stronger accountability for outstanding commitments.



## 4. Automation Potential

**Level: Medium** — AI supports recurring evidence comparison and status reconciliation, while actual progress confirmation and operational commitments require human judgement.

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring action-register reviews |
| Data availability | Action registers, meeting records, progress evidence and status definitions |
| AI-supported activities | Status reconciliation, discrepancy detection, deadline assessment and follow-up preparation |
| Human judgement | Verification of actual progress, discrepancies and follow-up requirements |
| Integration potential | Action registers, spreadsheets and task-management systems |
| Estimated time saving | 75% — from 40 to 10 minutes per review, including human verification |

**Human-in-the-loop role:** The Account Manager verifies findings, confirms actual action progress and approves necessary follow-ups before updating records or preparing client reports.

**Scaling potential:** At 288 reviews annually, estimated preparation decreases from 192 to 48 hours, potentially saving **144 hours annually**, equivalent to **AUD $7,200 in labour capacity** at an illustrative rate of $50 per hour.

**Business value:** More reliable action tracking, clearer accountability and reduced reporting rework. Baseline testing correctly assessed eight actions and identified all four requiring attention.

**Success measures:** Review time, discrepancy detection rate, false-positive rate, record preservation accuracy and overdue-action identification.

*Estimates include input preparation and human verification but exclude investigation of actual progress, stakeholder communication and corrective action implementation. Actual benefits require operational pilot validation.*


## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect status interpretation | High | Misrepresentation of recorded action progress | Preserve original statuses and separate AI assessments |
| Unsupported completion claims | High | Unfinished work reported as completed | Require documented completion evidence |
| Missed discrepancies | High | Outstanding commitments overlooked | Compare statuses, deadlines and progress evidence |
| Missing or contradictory information | Medium | Incorrect progress assumptions | Flag `NEEDS CONFIRMATION` and identify missing evidence |
| Incorrect deadline assessment | Medium | Actions incorrectly classified as overdue | Compare confirmed deadlines against the review date |
| Incorrect summary counts | Medium | Misleading follow-up priorities | Reconcile unique action IDs against summary counts |
| Invented progress or commitments | High | Misleading client updates or unauthorised commitments | Restrict assessments to supplied evidence |
| Automation bias | Medium | Excessive reliance on AI assessments | Require independent Account Manager verification |
| Privacy and data security | High | Exposure of confidential client information | Minimise sensitive inputs, restrict access and use approved AI tools |

**Overall risk rating: Medium** — subject to reliable supporting evidence, mandatory Account Manager verification and approved data-handling controls.

**Operational boundary:** AI reconciles action records; it does not independently confirm completion, modify records, reassign responsibilities or approve commitments.

## 6. Version History & Audit Log

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired action reconciliation | Accurate discrepancy detection; repetitive findings and unnecessary follow-ups | Consolidate findings and restrict follow-ups |
| v1.1 | Consolidated discrepancy explanations and focused follow-ups | Improved conciseness; assessment terminology and summary clarity remained limited | Separate recorded statuses from AI assessments |
| **v1.2 (Final)** | Standardised assessment labels, confirmation flags and unique-action counting | Accurate reconciliation, focused follow-ups and consistent summary counts | Explicit classification and counting rules improve reliability |


### v1.0 — Initial Draft

**Date:** 25 November 2026  
**Initial design:** RACE-inspired structure for reconciling recorded statuses against progress evidence, identifying discrepancies and recommending follow-ups.

**Complete prompt:**

```text
Role:
You are an Account Operations Assistant at an Australian digital marketing agency.

Action:
Review the action register for [CLIENT_NAME]. Compare recorded statuses with documented progress, identify discrepancies and recommend necessary follow-ups.

Context:
Assess action progress as of [REVIEW_DATE], using the supplied action register, supporting evidence and agency status definitions.

Status Rules:
- Where agency status definitions are supplied, preserve their categories and meanings. Do not introduce new status categories.
- Where no definitions are supplied, assess progress using:
  - COMPLETED: Documented evidence confirms completion.
  - ON_TRACK: The action remains open, its deadline has not passed and no delay is documented.
  - OVERDUE: The action remains open and its confirmed deadline has passed.
  - CANNOT_DETERMINE: Evidence is insufficient or contradictory, including an open action without a confirmed deadline.
- Preserve the original recorded status regardless of the assessment.

Expected Output:
1. Action Follow-Up Review
- Provide a concise table showing each action, recorded status, evidence-based assessment, owner, deadline and required follow-up.
- Identify discrepancies between recorded statuses and supporting evidence without changing the original records.

2. Follow-Up Priorities
- Briefly highlight overdue actions, unsupported completion claims and information requiring confirmation.

Constraints:
- Use only supplied records, evidence and status definitions.
- Preserve action IDs, recorded statuses, owners and deadlines.
- Where a recorded status is unsupported, explain the discrepancy and identify missing evidence.
- Use "NEEDS CONFIRMATION" when evidence is insufficient or contradictory; do not guess.
- Do not identify an action as overdue without a confirmed deadline earlier than the review date.
- Do not invent progress, responsibilities, deadlines or commitments.
- Do not update records, reassign responsibilities or approve changes.
- Avoid unnecessary follow-ups and repetition.

Tone: Professional, concise and evidence-based.

Action Register:
[ACTION_REGISTER]

Status Definitions (enter "None" if unavailable):
[STATUS_DEFINITIONS]
```

**Observed result:** Correctly reviewed eight actions, identifying two overdue actions, one unsupported completion claim and one missing deadline. However, repeated findings and unnecessary routine follow-ups reduced usability.

**Recorded output:** [v1.0 ChatGPT Output](../../evaluations/P08/v1.0-output.md).

### v1.1 — Focused Reconciliation & Follow-Up Refinement

**Date:** 25 November 2026  
**Changes from v1.0:** Consolidated discrepancy explanations within the main table, restricted follow-ups to identified issues and introduced `None required` for actions without specific follow-up needs.

**Complete prompt:** 
```text
Role:
You are an Account Operations Assistant at an Australian digital marketing agency.

Action:
Review the action register for [CLIENT_NAME]. Compare recorded statuses with documented progress, identify discrepancies and recommend necessary follow-ups.

Context:
Assess action progress as of [REVIEW_DATE], using the supplied action register, supporting evidence and agency status definitions.

Status Rules:
- Where agency status definitions are supplied, preserve their categories and meanings. Do not introduce new status categories.
- Where no definitions are supplied, assess progress using:
  - COMPLETED: Documented evidence confirms completion.
  - ON_TRACK: The action remains open, its deadline has not passed and no delay is documented.
  - OVERDUE: The action remains open and its confirmed deadline has passed.
  - CANNOT_DETERMINE: Evidence is insufficient or contradictory, including an open action without a confirmed deadline.
- Preserve the original recorded status regardless of the assessment.

Expected Output:
1. Action Follow-Up Review
- Provide one concise table showing each action, recorded status, evidence-based assessment, owner, deadline and required follow-up.
- Explain discrepancies briefly within the assessment column.
- Use "None required" where no specific follow-up is necessary.

2. Follow-Up Priorities
- Briefly summarise only overdue actions, unsupported completion claims and missing information requiring confirmation.
- Do not repeat every action or create a separate assessment table.

Constraints:
- Use only supplied records, evidence and status definitions; do not invent information or commitments.
- Preserve original action IDs, statuses, owners and deadlines without modifying records or approving changes.
- Explain unsupported or contradictory statuses using the available evidence, and identify what needs confirmation.
- Use "NEEDS CONFIRMATION" when evidence is insufficient or contradictory; do not guess.
- Flag overdue actions only when a confirmed deadline is earlier than the review date.
- Recommend follow-ups only for identified issues; avoid routine monitoring, unnecessary repetition and duplicate recommendations.

Tone: Professional, concise and evidence-based.

Action Register:
[ACTION_REGISTER]

Status Definitions (enter "None" if unavailable):
[STATUS_DEFINITIONS]
```
**Observed result:** Maintained accurate reconciliation of all eight actions while eliminating unnecessary follow-ups and duplicate assessment notes. However, assessment terminology and summary clarity remained limited.

**Recorded output:** [v1.1 ChatGPT Output](../../evaluations/P08/v1.1-output.md).


### v1.2 — Status Clarity & Summary Refinement

**Date:** 26 November 2026  
**Changes from v1.1:** Separated recorded statuses from AI assessments, standardised assessment labels, clarified confirmation flags and introduced unique-action counting rules.
**Complete prompt:**
```text
Role:
You are an Account Operations Assistant at an Australian digital marketing agency.

Action:
Review the action register for [CLIENT_NAME]. Compare recorded statuses with documented progress, identify discrepancies and recommend necessary follow-ups.

Context:
Assess action progress as of [REVIEW_DATE], using the supplied action register, supporting evidence and agency status definitions.

Status Rules:
- Preserve the agency's recorded status categories and their meanings where supplied. Do not introduce or replace agency status categories.
- Keep recorded statuses separate from AI assessments.
- Use these evidence-based assessment labels regardless of the agency's status system:
  - COMPLETED: Documented evidence confirms the action is finished.
  - ON_TRACK: The action remains open, its deadline has not passed and no delay is documented.
  - OVERDUE: The action remains open and its confirmed deadline is earlier than the review date.
  - CANNOT_DETERMINE: Evidence is insufficient or contradictory, including an open action without a confirmed deadline.
- Where no agency status definitions are supplied, apply the same assessment rules without assuming the meaning of undefined recorded statuses.
- Preserve the original recorded status regardless of the AI assessment.

Expected Output:
1. Action Follow-Up Review
- Provide one concise table showing each action ID, action, recorded status, AI assessment, owner, deadline and required follow-up.
- Explain discrepancies briefly within the AI assessment column.
- Use "None required" where no specific follow-up is necessary.

2. Follow-Up Priorities
- Briefly summarise overdue actions, unsupported completion claims and missing information requiring confirmation.
- End with a short summary identifying the unique action IDs requiring attention and those without identified issues. Ensure the counts match the listed IDs.
- Do not repeat every action or create a separate assessment table.

Constraints:
- Use only supplied records, evidence and status definitions; do not invent information or commitments.
- Preserve original action IDs, statuses, owners and deadlines without modifying records or approving changes.
- Explain unsupported or contradictory statuses using available evidence and identify what needs confirmation.
- Use "NEEDS CONFIRMATION" in the follow-up column when evidence is insufficient or contradictory; do not guess. This is a review flag, not an agency status.
- Flag overdue actions only when a confirmed deadline is earlier than the review date.
- Recommend follow-ups only for identified issues; avoid routine monitoring, repetition and duplicate recommendations.
- Count each action only once in the overall summary, even if it has multiple issues.

Tone: Professional, concise and evidence-based.

Action Register:
[ACTION_REGISTER]

Status Definitions (enter "None" if unavailable):
[STATUS_DEFINITIONS]
```
**Observed result:** Correctly assessed all eight actions, preserved original records and accurately distinguished four actions requiring attention from four without identified issues. Unnecessary follow-ups were avoided.

**Recorded output:** [v1.2 ChatGPT Output](../../evaluations/P08/v1.2-output.md).

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Comparative testing using identical synthetic action-register data and six consistent evaluation criteria across v1.0–v1.2. Additional validation assessed portability across different status systems and missing status definitions.  
**Platform:** ChatGPT  
**Baseline scenario:** WF04 — GlowCo Skincare Action Follow-Up Reconciliation  
**Test inputs:** [P08 Action Follow-Up Test Data](../../test-data/WF04-client-reporting-followup/action-followup-data.md).

| Criterion | Evaluation Focus |
|---|---|
| Record accuracy | Preservation of original action IDs, statuses, owners and deadlines |
| Status reconciliation | Accurate comparison of recorded statuses against progress evidence |
| Discrepancy detection | Identification of unsupported statuses and contradictory records |
| Deadline and missing-data handling | Accurate deadline assessment and uncertainty handling |
| Follow-up relevance | Necessary, evidence-supported follow-ups |
| Actionability and usability | Concise, practical review and consistent summary counts |

**Scoring:** 1 = Poor; 2 = Fair; 3 = Satisfactory; 4 = Good; 5 = Excellent. Overall scores represent the mean of all six criteria.

**Additional objective measures:**

| Measure | Evaluation Method |
|---|---|
| Discrepancy detection rate | Actions requiring attention correctly identified / Total actions requiring attention |
| False-positive rate | Actions without issues incorrectly flagged / Total actions without issues |
| Record preservation accuracy | Records preserved without alteration / Total records |
| Summary-count consistency | Agreement between unique action IDs and reported totals |
### 7.2 Test Results & Version Comparison

| Criterion | v1.0 | v1.1 | v1.2 |
|---|---:|---:|---:|
| Record accuracy | 5 | 5 | 5 |
| Status reconciliation | 4 | 4 | 5 |
| Discrepancy detection | 5 | 5 | 5 |
| Deadline and missing-data handling | 5 | 5 | 5 |
| Follow-up relevance | 4 | 5 | 5 |
| Actionability and usability | 3 | 4 | 5 |
| **Overall average (/5)** | **4.33** | **4.67** | **5.00** |

**Key findings:**

- **Record integrity:** Record accuracy and discrepancy detection remained at 5/5.
- **Status reconciliation:** Explicit assessment labels improved reconciliation from 4 to 5/5.
- **Actionability:** Focused follow-ups and counting constraints improved usability from 3 to 5/5.

**Quantitative validation:** In T01, v1.2 identified all four actions requiring attention (100%), produced no false positives (0/4), preserved all eight original records (100%) and correctly reconciled summary counts.

**Recorded outputs:** [P08 Evaluation Evidence](../../evaluations/P08/).

### 7.3 Additional Validation Tests

P08 v1.2 was tested against two additional synthetic scenarios to assess portability and uncertainty handling.

| Test | Input Variation | Result |
|---|---|---|
| T02 | Alternative agency status definitions | Pass — preserved original status categories and correctly identified three actions requiring attention |
| T03 | No supplied status definitions | Pass — applied evidence-based assessment rules and correctly identified three actions requiring attention |

**Overall finding:** P08 correctly assessed all ten additional actions, preserved original statuses and identified six actions requiring attention across both scenarios.

**Final version selection:** v1.2 achieved the highest baseline score (5.00/5) and passed both additional validation tests.


**Evidence:** [Additional Test Outputs](../../evaluations/P08/v1.2-additional-tests-output.md).
## Related Prompts & Navigation

- **Next prompt:** [P09 — Client Report Generator](P09-client-report-generator.md)
- **Related prompt:** [P10 — Report Evidence & Compliance Reviewer](P10-report-compliance-reviewer.md)
- **Workflow:** [WF04 — Client Reporting & Follow-Up](../../workflows/WF04-client-reporting-followup.md)
- **Audit log:** [Prompt Index & Audit Log](../README.md)
- **Library:** [Repository Overview](../../README.md)
- **Main report:** [Main Assessment Report](../../main-report-prompt-library.md)
