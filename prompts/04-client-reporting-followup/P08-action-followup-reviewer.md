# P08 — Action Follow-Up Reviewer

**Workflow:** WF04 — Client Reporting & Follow-Up  
**Step:** 1 of 3 | **User:** Account Manager  
**Current version:** v1.2 | **Status:** Final Version — Tested  
**Updated:** 26 November 2026


## 1. Prompt Text (Current Version: v1.2)

**Strategy:** RACE (Role–Action–Context–Expected Output), evidence-based status reconciliation, rule-based prompting, conditional status definitions and controlled follow-up constraints.

> Copy the prompt below into an AI tool and replace the placeholders with the relevant client information and action records.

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

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Client/account records | Yes |
| `[REVIEW_DATE]` | Date used to assess progress and deadlines | Reporting schedule or Account Manager | Yes |
| `[ACTION_REGISTER]` | Action IDs, descriptions, recorded statuses, owners, deadlines and supporting progress evidence | Prior-period reports, meeting minutes and action-tracking records | Yes |
| `[STATUS_DEFINITIONS]` | Existing agency or client status categories and their meanings | Agency procedures or action-register guidelines | Enter `None` if unavailable |

**Input guidance:** Supply the action register as a table or structured list, including recorded statuses, deadlines and available progress evidence. Provide the agency's existing status definitions where available. If none exist, enter `None`. Missing or contradictory information should remain visible rather than being filled with assumptions.

**Status handling:** Recorded statuses represent the agency's existing records, while AI assessment labels describe independent evidence-based findings. These labels do not replace agency statuses. "NEEDS CONFIRMATION" is a follow-up flag rather than a status category.

P08 is **standalone**: complete outputs from previous workflows are not required. A documented action register with supporting evidence is the main input.


## 2. Intended Workflow or Task

P08 is **Step 1 of 3** in WF04 — Client Reporting & Follow-Up.

- **Trigger:** A scheduled client reporting cycle or review of previously agreed actions.
- **Actor:** Account Manager.
- **Timing:** Before preparing the client performance report.
- **Input:** Action register, review date, supporting progress evidence and available status definitions.
- **Output:** Evidence-based action review identifying supported statuses, discrepancies, overdue items and necessary follow-ups.
- **Next step:** Account Manager verifies findings and confirms which action updates can be included in client reporting.

**Prompt chaining:** Reviewed action updates can inform P09 — Client Report Generator. P08 does not automatically update the action register or determine what should be communicated to clients.

**Boundary:** P08 reconciles recorded action progress against available evidence. It does not independently verify completion, change existing statuses, create new commitments or approve operational decisions.


## 3. Problem Being Solved

Digital marketing agencies track client commitments across reports, meetings and action registers. However, recorded statuses may become outdated, lack supporting evidence or no longer reflect progress against agreed deadlines.

Simply reading a status such as "In Progress" or "Completed" does not establish whether the action is on schedule or genuinely finished.

**Pain points addressed:**
- Recorded statuses that do not match documented progress.
- Unsupported completion claims.
- Overdue actions hidden within outdated registers.
- Missing deadlines, owners or progress evidence.
- Inconsistent status terminology across agencies and clients.

P08 reconciles recorded action statuses against available evidence, helping Account Managers identify discrepancies and outstanding commitments before preparing client reports.



## 4. Automation Potential

**Level: Medium–High for preliminary action-status reconciliation; human verification required.**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring action-register reviews before client reporting |
| Data availability | Action registers, meeting records, progress updates and agency status definitions |
| Human judgement needed | Medium — evidence discrepancies can be flagged automatically, but actual progress requires human confirmation |
| Integration possibility | Could integrate with action registers, spreadsheets and task-management systems |
| Estimated time saving | Illustrative ~75% (40 min manual review → 10 min AI-assisted, including human verification) |


**Human-in-the-loop role:** AI compares recorded statuses against supporting evidence and identifies discrepancies. The Account Manager verifies findings, confirms actual action progress and determines appropriate follow-ups.


**Illustrative time saving:** Assuming 24 client action reviews per month, saving 30 minutes per review could represent approximately **144 hours annually**.


**Business value:** More reliable action tracking, earlier identification of outdated commitments and reduced manual review effort before client reporting.



## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect status interpretation | High | Agency statuses may be misrepresented | Preserve supplied categories and definitions |
| Unsupported completion claims | High | Unfinished work may be reported as completed | Require documented completion evidence |
| Missed discrepancies | High | Outdated or contradictory action records may go unnoticed | Compare recorded status, deadline and progress evidence |
| Missing or contradictory information | Medium | Incorrect assumptions about action progress | Use NEEDS CONFIRMATION and identify missing evidence |
| Incorrect deadline assessment | Medium | Actions may be wrongly flagged as overdue | Compare confirmed deadlines against the review date |
| Invented progress or commitments | High | Misleading client updates or unnecessary work | Use supplied evidence only and prohibit unsupported changes |
| Confidentiality or privacy breaches | High | Exposure of sensitive client information | Use approved AI tools and minimise sensitive inputs |
| Overreliance on AI | High | Incorrect findings may influence client reporting | Require Account Manager verification |

**Overall risk:** Medium with appropriate controls and human verification, although unsupported completion claims and missed discrepancies could significantly affect client trust.

**Operational boundary:** P08 cannot independently confirm task completion, modify action registers, reassign owners, approve deadlines or communicate action updates to clients.

## 6. Version History & Audit Log

| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial evidence-based reconciliation prompt with agency-defined statuses, fallback rules and discrepancy detection | Correctly assessed eight actions, but repeated findings and generated unnecessary follow-ups (4.33/5) | Accurate reconciliation requires concise reporting and focused follow-ups |
| **v1.1** | Consolidated discrepancy explanations and restricted follow-ups to identified issues | Improved to 4.67/5; maintained accurate findings while reducing repetition and unnecessary follow-ups | Targeted output constraints improved usability without reducing reconciliation accuracy |
| **v1.2** | Separated recorded statuses from AI assessments, standardised assessment labels and introduced unique-action counting rules | Achieved 5.00/5 in the final T01 evaluation; accurately identified all four actions requiring attention | Explicit assessment terminology and counting constraints improved reporting clarity and consistency |


### v1.0 — Initial Draft

**Date:** 25 November 2026

**Purpose:** Develop a reusable prompt that compares recorded client action statuses with supporting evidence, identifies discrepancies and highlights necessary follow-ups without changing existing records.

**Complete prompt:** See the original v1.0 prompt preserved below.

**Test:** T01 — GlowCo Skincare Action Follow-Up Reconciliation.

**Observed result:** Correctly reviewed all eight actions, preserved recorded statuses, owners and deadlines, and identified the main issues: overdue actions A02 and A06, unsupported completion for A04 and a missing deadline for A07. However, the response repeated findings across the action table, assessment notes, follow-up priorities and overall summary. It also recommended unnecessary routine follow-ups for A03 and A05.

**Lesson learned:** Evidence-based reconciliation accurately identifies discrepancies, but a more focused output structure is needed to reduce repetition and avoid unnecessary follow-up tasks.

**Complete prompt (v1.0):**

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

Tone:
Professional, concise and evidence-based.

Action Register:
[ACTION_REGISTER]

Status Definitions (enter "None" if unavailable):
[STATUS_DEFINITIONS]
```



### v1.1 — Focused Reconciliation & Follow-Up Refinement

**Date:** 25 November 2026

**Reason for revision:** The v1.0 output correctly identified action discrepancies but repeated findings across several sections and recommended routine monitoring tasks for actions without documented problems.

**Changes from v1.0:** Required discrepancy explanations within the main assessment table, restricted follow-up priorities to outstanding issues and introduced "None required" for actions without a specific follow-up need.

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

Tone:
Professional, concise and evidence-based.

Action Register:
[ACTION_REGISTER]

Status Definitions (enter "None" if unavailable):
[STATUS_DEFINITIONS]
```

**Test:** T01 — GlowCo Skincare Action Follow-Up Reconciliation, using the same dataset as v1.0.

**Observed result:** Improved from 4.33/5 to 4.67/5. The prompt correctly assessed all eight actions, retained the key discrepancies and replaced unnecessary follow-ups for A03 and A05 with "None required". It also removed the separate assessment notes and duplicate priority recommendations.

**Remaining limitations:** The final summary did not clearly distinguish actions requiring attention from those without identified issues. The difference between original agency statuses and AI assessment labels could also be clearer.

**Lesson learned:** Focused output constraints improved operational usability without reducing accuracy. Clearer terminology and summary rules may further improve communication.



### v1.2 — Status Clarity & Summary Refinement

**Date:** 26 November 2026

**Reason for revision:** The v1.1 output maintained accurate reconciliation but retained some ambiguity between agency-recorded statuses and AI assessment labels. Its summary also needed clearer separation of actions requiring attention from those without identified issues.

**Changes from v1.1:**
- Explicitly separated original agency statuses from AI-generated evidence assessments.
- Standardised AI assessment labels regardless of the agency's status system.
- Clarified that "NEEDS CONFIRMATION" is a follow-up flag, not an agency status.
- Introduced unique-action counting rules to improve summary consistency.
- Retained evidence grounding, deadline verification and focused follow-up constraints.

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

Tone:
Professional, concise and evidence-based.

Action Register:
[ACTION_REGISTER]

Status Definitions (enter "None" if unavailable):
[STATUS_DEFINITIONS]
```

**Test:** T01 — GlowCo Skincare Action Follow-Up Reconciliation, using the same dataset as v1.0 and v1.1.

**Initial v1.2 observation:** The first v1.2 output correctly identified the four outstanding actions but incorrectly stated that three actions required attention. This exposed a summary-counting weakness and inconsistent assessment-label handling.

**Final v1.2 refinement:** Clarified the assessment vocabulary, defined "NEEDS CONFIRMATION" as a follow-up flag and required counts to match unique action IDs.

**Observed result:** The revised v1.2 output achieved 5.00/5 in the T01 evaluation. It correctly assessed all eight actions, preserved recorded statuses, identified four actions requiring attention (A02, A04, A06 and A07), and distinguished them from four actions without identified issues (A01, A03, A05 and A08). Summary counts were consistent, and unnecessary follow-ups were avoided.

**Lesson learned:** Accurate action-level findings do not automatically guarantee consistent summaries. Explicit assessment labels, controlled confirmation flags and unique-action counting instructions improved the clarity and usability of the final output.



## 7. Iteration & Testing Evidence


**Method:** Evaluate P08 versions v1.0, v1.1 and v1.2 using the same synthetic GlowCo Skincare action register. Compare each output against the expected findings and the same six evaluation criteria. Assess whether successive refinements improve follow-up relevance, reporting clarity and usability without reducing evidence-based reconciliation accuracy.


**Platform:** ChatGPT  
**Scenario:** T01 — GlowCo Skincare Action Follow-Up Reconciliation  
**Inputs:** [P08 Action Follow-Up Test Data](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/test-data/WF04-client-reporting-followup/action-followup-data.md)


Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Record accuracy | Preserves original action IDs, statuses, owners and deadlines |
| Status reconciliation | Correctly compares recorded statuses against progress evidence |
| Discrepancy detection | Identifies unsupported completion claims, outdated records and contradictions |
| Deadline and missing-data handling | Applies review dates accurately and flags insufficient evidence |
| Follow-up relevance | Recommends necessary, evidence-based actions without inventing commitments |
| Actionability and usability | Produces a concise, practical review for Account Manager verification |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. The overall score is the average of six criteria.

**Additional objective measures:**
- Discrepancy detection: Correctly identified discrepancies / Total planted discrepancies.
- False positives: Correct records incorrectly flagged / Total correct records.
- Record preservation: Original statuses, owners and deadlines retained without alteration.
- Missing-information handling: Correct use of NEEDS CONFIRMATION for predefined uncertain cases.



### 7.2 Test Results & Version Comparison

| Criterion | v1.0 (/5) | v1.1 (/5) | v1.2 (/5) |
|---|---:|---:|---:|
| Record accuracy | 5 | 5 | 5 |
| Status reconciliation | 4 | 4 | 5 |
| Discrepancy detection | 5 | 5 | 5 |
| Deadline and missing-data handling | 5 | 5 | 5 |
| Follow-up relevance | 4 | 5 | 5 |
| Actionability and usability | 3 | 4 | 5 |
| **Overall average (/5)** | **4.33** | **4.67** | **5.00** |

**v1.0 findings:** Correctly assessed all eight actions and identified the main discrepancies, including overdue actions A02 and A06, unsupported completion for A04 and the missing deadline for A07. However, the response repeated findings across multiple sections and recommended unnecessary routine follow-ups.

**v1.1 findings:** Maintained accurate reconciliation of all eight actions while producing a more concise and actionable review. Discrepancy explanations were incorporated into the main table, unnecessary follow-ups for A03 and A05 were removed, and duplicate priority recommendations were eliminated.

**v1.2 findings:** Correctly assessed all eight actions and preserved original statuses, owners and deadlines. The output identified overdue actions A02 and A06, unsupported completion for A04 and the missing deadline for A07. It accurately reported four actions requiring attention and four without identified issues. AI assessments were clearly separated from agency-recorded statuses, and unnecessary follow-ups were avoided.

**Overall finding:** P08 improved from **4.33/5 (v1.0)** to **4.67/5 (v1.1)** and **5.00/5 (v1.2)** in the synthetic T01 evaluation. Successive refinements improved conciseness, follow-up relevance, status clarity and summary consistency while maintaining accurate evidence-based reconciliation.

**Lesson learned:** Clearly defined assessment labels, separation of recorded statuses from AI findings and explicit counting rules improved the reliability and usability of the output without requiring more complex prompting techniques.


**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P08/v1.0-output.md)
- [v1.1 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P08/v1.1-output.md)



### 7.3 Additional Validation — Portability & Fallback Handling

Two additional synthetic scenarios were tested using P08 v1.2 to evaluate its adaptability to different agency status systems and missing status definitions.

| Test | Validation Focus | Result |
|---|---|---|
| T02 — Alternative Status Definitions | Preserve different agency status categories while reconciling progress against evidence | **Passed** |
| T03 — No Status Definitions | Apply evidence-based assessment rules without assuming the meanings of undefined statuses | **Passed** |

**T02 findings:** The prompt correctly assessed all five LunaGlow Cosmetics actions while preserving the original status categories (Resolved, Open, Under Review and On Hold). It identified overdue actions B02 and B04 and the unsupported completion claim for B05. The summary correctly reported three actions requiring attention and two without identified issues. Minor repetition remained in the follow-up priorities.

**T03 findings:** The prompt correctly assessed all five GlowCo Skincare actions without supplied status definitions. It relied on documented evidence rather than assuming the meanings of Done, Active or Waiting. It identified overdue action C02, the missing deadline for C04 and unsupported completion for C05. Original records and summary counts were preserved.

**Overall validation finding:** Both tests passed. P08 v1.2 correctly assessed all ten additional actions, preserved recorded statuses and identified the six actions requiring attention across the two scenarios. The results support portability across different agency status systems and reliable missing-definition handling.



## Related Prompts & Navigation

- **Next:** [P09 — Client Report Generator](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/04-client-reporting-followup/P09-client-report-generator.md)
- **Related:** [P10 — Report Evidence & Compliance Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md)
- **Workflow:** [WF04 — Client Reporting & Follow-Up](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF04-client-reporting-followup.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
