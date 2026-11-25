# P08 — Action Follow-Up Reviewer

**Workflow:** WF04 — Client Reporting & Follow-Up  
**Step:** 1 of 3 | **User:** Account Manager  
**Current version:** v1.0 | **Status:** Initial Draft — Testing Pending  
**Updated:** 25 November 2026

## 1. Prompt Text (Current Version: v1.0)

**Strategy:** Rule-based classification, evidence grounding, controlled status categories and missing-information handling.

> Copy the prompt below into an AI tool and replace the placeholders with the relevant client information and action register.

```text
Role:
You are an Account Operations Assistant at an Australian digital marketing agency.

Action:
Review the action register for [CLIENT_NAME]. Classify the current status of each action and identify necessary follow-ups.

Context:
Use the supplied review date, action records, deadlines and documented progress evidence.

Classification Rules:
- COMPLETED: Evidence confirms the action is finished.
- ON_TRACK: The action remains open, its deadline has not passed and no delay is documented.
- OVERDUE: The action remains open and its deadline has passed.
- CANNOT_DETERMINE: Information is insufficient or contradictory, including an open action with no recorded deadline.

Expected Output:
1. Action Status Review
- Provide one concise table showing each action, status, recorded owner, deadline, supporting evidence and required follow-up.
2. Follow-Up Priorities
- Briefly identify overdue actions and items requiring confirmation.

Constraints:
- Use only supplied records and evidence.
- Preserve action IDs, owners and deadlines as recorded.
- Do not assume an action is completed without supporting evidence.
- Do not treat missing deadlines as overdue.
- Do not invent progress, owners, deadlines or reasons for delays.
- Do not reassign responsibilities, approve changes or create new commitments.
- Avoid unnecessary follow-ups for confirmed completed actions.
- Keep the response concise and practical.

Tone:
Professional, clear and evidence-based.

Client: [CLIENT_NAME]
Review Date: [REVIEW_DATE]
Action Register: [ACTION_REGISTER]
```

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Client/account records | Yes |
| `[REVIEW_DATE]` | Date used to assess action deadlines | Reporting schedule or Account Manager | Yes |
| `[ACTION_REGISTER]` | Action IDs, descriptions, owners, deadlines, current records and supporting progress evidence | Prior-period reports, meeting minutes and action-tracking records | Yes |

**Input guidance:** Provide the action register as a table or structured list. Include available action IDs, recorded owners, deadlines and progress evidence. Clearly identify missing or contradictory information instead of filling gaps with assumptions.

P08 is **standalone**: complete outputs from previous workflows are not required. A documented action register with sufficient supporting evidence is the main input.

## 2. Intended Workflow or Task

P08 is **Step 1 of 3** in WF04 — Client Reporting & Follow-Up.

- **Trigger:** A scheduled client reporting cycle or a review of previously agreed actions.
- **Actor:** Account Manager.
- **Timing:** Before drafting the client performance report.
- **Input:** Prior-period action register, review date and documented progress evidence.
- **Output:** Classified action statuses, supporting evidence and necessary follow-up priorities.
- **Next step:** Account Manager verifies the classifications and prepares confirmed action updates for client reporting.

**Prompt chaining:** After Account Manager verification, relevant action updates can inform P09 — Client Report Generator. Only confirmed statuses and appropriately qualified outstanding information should be passed forward.

**Boundary:** P08 reviews previously documented actions. It does not create new campaign recommendations, confirm undocumented progress, reassign responsibilities or determine escalation requirements.

## 3. Problem Being Solved

Digital marketing agencies often track client commitments across campaign reports, meetings and action registers. Before preparing a new client report, Account Managers need to establish which actions have been completed, remain open, are overdue or lack sufficient status information.

Without a consistent review process, incomplete actions may be reported as finished, overdue items may be overlooked and missing deadlines may lead to incorrect assumptions.

**Pain points addressed:**
- Manual review of action progress across reporting periods.
- Inconsistent classification of completed, open and overdue actions.
- Missing or contradictory progress evidence.
- Unclear follow-up priorities before client reporting.
- Risk of communicating unsupported action-status updates.

P08 supports a consistent, evidence-based action review so Account Managers can identify outstanding work and prepare more reliable client reporting updates.

## 4. Automation Potential

**Level: Medium–High for preliminary action-status classification; human verification required.**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring action reviews before client reporting |
| Data availability | Action registers, meeting notes and documented progress updates |
| Human judgement needed | Medium — classifications follow defined rules, but evidence and follow-up priorities require review |
| Integration possibility | Could connect with client action registers, spreadsheets and task-management systems |
| Estimated time saving | Illustrative ~50% (20 min manual review → 10 min AI-assisted, including human review) |

**Human-in-the-loop role:** AI classifies action records and identifies potential follow-ups. The Account Manager verifies the supporting evidence, confirms action statuses and determines which updates can be included in client reporting.

**Illustrative time saving:** Assuming 12 client action reviews per month, saving 10 minutes per review could represent approximately **24 hours annually**.

These are scenario assumptions, not measured results. The estimate covers action-register review and does not include investigation, stakeholder follow-up or report preparation.

**Business value:** More consistent action-status reporting, reduced manual review effort and clearer identification of outstanding client commitments.

## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect status classification | High | Completed, overdue or open actions may be misreported | Apply defined classification rules and require Account Manager verification |
| Unsupported completion claims | High | Client may be informed that unfinished work is complete | Require documented completion evidence |
| Missing or contradictory records | Medium | Incorrect assumptions about progress or deadlines | Use CANNOT_DETERMINE and flag information requiring confirmation |
| Incorrect deadline handling | Medium | Actions may be falsely classified as overdue | Compare recorded deadlines with the supplied review date |
| Invented owners or follow-ups | Medium | Unclear accountability or unnecessary work | Preserve recorded responsibilities and recommend only evidence-based follow-ups |
| Confidentiality or privacy breaches | High | Exposure of client information | Use approved AI tools and minimise sensitive inputs |
| Overreliance on AI | High | Incorrect action updates may reach client reports | Human verification before reporting or operational decisions |

**Overall risk:** Medium with appropriate controls, although unsupported completion claims and incorrect classifications could affect client trust and accountability.

**Operational boundary:** P08 cannot independently verify task completion, establish missing evidence, update action-management systems, approve new deadlines or communicate action statuses to clients.

## 6. Version History & Audit Log

| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial rule-based prompt with four controlled status categories, evidence grounding and follow-up requirements | Testing pending | To be documented after baseline testing |

### v1.0 — Initial Draft

**Date:** 25 November 2026

**Purpose:** Establish a reusable prompt that classifies documented client action statuses, identifies outstanding follow-ups and supports accurate reporting without inventing progress or deadlines.

**Complete prompt:** See Section 1 — Prompt Text (Current Version: v1.0).

**Test:** T01 — GlowCo Skincare Prior-Period Action Follow-Up Review (planned).

**Observed result:** Testing pending.

**Lesson learned:** To be documented after testing.

**Planned refinement:** If the initial test reveals ambiguous classifications or inconsistent handling of missing evidence, consider adding a small number of contrasting few-shot examples and measure their impact against the same dataset.

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Test P08 v1.0 using a synthetic GlowCo Skincare action register containing completed, open, overdue and insufficiently documented actions. Compare classifications against a predefined answer key, evaluate the output against six criteria and document any weaknesses before refining the prompt.

**Platform:** ChatGPT  
**Scenario:** T01 — GlowCo Skincare Prior-Period Action Follow-Up Review  
**Inputs:** Synthetic action register and expected classifications — to be prepared.

Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Action and record accuracy | Preserves action descriptions, IDs, owners and recorded deadlines |
| Status classification accuracy | Applies the four status categories according to the supplied rules |
| Deadline handling | Correctly identifies overdue actions and handles missing or current-date deadlines |
| Evidence grounding | Avoids invented progress, unsupported completion claims and assumptions |
| Follow-up relevance | Identifies necessary follow-ups without creating unnecessary work |
| Actionability and usability | Produces a concise, structured review suitable for Account Manager verification |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. The overall score is the average of six criteria.

**Additional objective measures:**
- Classification accuracy: Correct classifications / Total actions.
- Missing-information handling: Correctly flagged uncertain cases / Total predefined uncertain cases.
- Unsupported status claims: Number of classifications relying on invented or unsupported evidence.
- Output compliance: Whether all required fields and status categories are used correctly.

### 7.2 Test Results & Version Comparison

| Criterion | v1.0 (/5) |
|---|---:|
| Action and record accuracy | Pending |
| Status classification accuracy | Pending |
| Deadline handling | Pending |
| Evidence grounding | Pending |
| Follow-up relevance | Pending |
| Actionability and usability | Pending |
| **Overall average (/5)** | **Pending** |

**v1.0 findings:** Testing pending.

**Overall finding:** To be documented following the initial evaluation.

**Evidence:** Test inputs, expected classifications and generated outputs will be linked after testing.

## Related Prompts & Navigation

- **Next:** [P09 — Client Report Generator](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/04-client-reporting-followup/P09-client-report-generator.md)
- **Related:** [P10 — Report Evidence & Compliance Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md)
- **Workflow:** [WF04 — Client Reporting & Follow-Up](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF04-client-reporting-followup.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
