# P07 — Campaign Issue Response & Escalation Planner

**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Step:** 3 of 3 | **User:** Marketing Analyst / Account Manager  
**Current version:** v1.2 | **Status:** Final — baseline and additional tests completed  
**Updated:** 28 November 2026

## 1. Prompt Text (Current Version: v1.2)

**Prompting strategies:** RACE-inspired structure, role framing, conditional output formatting, evidence grounding, rule-based escalation, action prioritisation and explicit approval boundaries.

**Design rationale:** Role framing and structured output patterns support reusable, task-specific responses (White et al., 2023). P07 consolidates response actions and applies supplied escalation rules to improve coordination while preserving human decision authority.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with relevant client and issue information.

```text
Role:
You are a Campaign Operations Analyst at an Australian digital marketing agency.

Action:
Review the reported campaign issues for [CLIENT_NAME] and prepare a practical response and escalation plan.

Context:
Use the supplied issue evidence, staff responsibilities, deadlines, business impact and agency escalation procedures.

Expected Output:
Prepare one concise issue-response plan. Use a single action table for multiple issues or a short checklist for one issue. Include next steps, proposed owners, follow-up timing and escalation conditions. Briefly flag only missing information essential to the next decision.

Constraints:
- Use only supplied evidence, agency roles and escalation rules.
- Do not invent causes, severity levels, deadlines or escalation thresholds.
- Recommend only necessary response actions; do not turn missing analytical evidence into additional tasks unless required by supplied procedures.
- Where no deadline is supplied, indicate that follow-up timing needs confirmation.
- Do not approve escalations, contact stakeholders or implement changes.
- Keep actions and escalation conditions in the main plan; avoid repetitive summaries.

Tone: Professional, practical and evidence-based.

Issue Data:
[ISSUE_DATA]
```

### Placeholders & Input Requirements

| Placeholder | Input | Source | Required |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Campaign records | Yes |
| `[ISSUE_DATA]` | Issue details, supporting evidence, business impact, status, available roles, deadlines and escalation rules | Reviewed P05/P06 findings, issue records and agency procedures | Yes |

**Input guidance:** Provide a concise, analyst-reviewed issue brief. Label unavailable roles, deadlines or escalation rules as `Not provided`. Complete P05 or P06 outputs are not required.


## 2. Intended Workflow or Task

**Trigger:** Identified campaign issue requiring coordinated follow-up or escalation consideration.  
**User:** Marketing Analyst / Account Manager.  
**Output:** Consolidated response plan, proposed owners, follow-up timing and escalation conditions.

P07 converts reviewed findings from [P05 — Campaign Data Quality & Readiness Reviewer](P05-data-readiness-reviewer.md), [P06 — Campaign Performance & Anomaly Interpreter](P06-performance-interpreter.md) or equivalent issue records into a practical response plan. Authorised staff confirm responsibilities and approve necessary actions.

**Workflow boundary:** Root-cause investigation, final responsibility assignment, escalation approval, stakeholder communication and corrective action implementation remain outside its scope.


## 3. Problem Being Solved

Campaign issues require coordinated responses, clear ownership and appropriate escalation. Inconsistent response planning may delay corrective actions, create accountability gaps and result in premature client communication.
For an illustrative agency handling eight qualifying issues monthly, at 40 minutes per response plan, these activities represent approximately **64 hours of annual workload**.

**Pain points addressed:**

- Fragmented issue information across reports and internal records.
- Unclear actions, ownership and follow-up timing.
- Inconsistent application of escalation procedures.
- Premature communication of unverified causes or impacts.
- Disproportionate responses to campaign issues.

P07 standardises issue-response planning, supporting timely intervention, clearer accountability and consistent escalation practices.


## 4. Automation Potential

**Level: Medium** — AI can consolidate issue evidence and prepare response plans, while business impact assessment, responsibility assignment and escalation decisions require human judgement.

| Dimension | Assessment |
|---|---|
| Repetitiveness | Medium — recurring issues with varying complexity |
| Data availability | Reviewed issue summaries, campaign records and agency procedures |
| AI-supported activities | Response planning, proposed ownership, follow-up scheduling and escalation-rule application |
| Human judgement | Verification of evidence, business impact, responsibilities and escalation requirements |
| Integration potential | Issue registers, task-management systems and escalation workflows |
| Estimated time saving | 62.5% — from 40 to 15 minutes per issue, including human verification |

**Human-in-the-loop role:** Authorised staff verify issue evidence, confirm responsibilities and deadlines, and approve escalation, communication or corrective actions.

**Scaling potential:** At 96 qualifying issues annually, estimated preparation decreases from 64 to 24 hours, potentially saving **40 hours annually**, equivalent to **AUD $2,000 in labour capacity** at $50 per hour.

**Business value:** More consistent issue coordination, clearer accountability and reduced risk of inappropriate escalation. Baseline testing demonstrated correct application of four agency escalation rules across three concurrent campaign issues.

**Success measures:** Response preparation time, ownership accuracy, escalation-rule compliance and overdue follow-up actions.

*Estimates include input preparation and human verification but exclude root-cause investigations, stakeholder communication and corrective action implementation. Actual benefits require operational pilot validation.*

## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Invented escalation rules or severity | High | Premature, delayed or inappropriate escalation | Apply supplied procedures and flag missing criteria |
| Unsupported causes or impacts | High | Inappropriate decisions or inaccurate client communication | Distinguish verified evidence from uncertainties |
| Incorrect ownership or deadlines | Medium | Missed follow-ups and unclear accountability | Verify proposed owners and confirm deadlines |
| Inappropriate response scope | Medium | Excessive workload or inadequate intervention | Match response detail to issue complexity and evidence |
| Missing operational information | Medium | Delayed or unsuitable response decisions | Flag missing roles, deadlines and escalation rules |
| Automation bias | High | Unauthorised escalation or operational actions | Require independent human assessment and approval |
| Privacy and data security | High | Exposure of confidential client information | Minimise sensitive inputs, restrict access and use approved AI tools |

**Overall risk rating: High** — escalation and response decisions may have material operational, financial or reputational consequences, requiring independent verification and explicit human approval.

**Operational boundary:** AI proposes response actions and escalation conditions; it does not assign final responsibilities, approve escalation, contact stakeholders or implement changes.

## 6. Version History & Audit Log

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired issue-response plan | Accurate issue handling; repetitive sections and vague follow-up timing | Consolidate actions and clarify timing |
| v1.1 | Specified actions, ownership, timing and escalation conditions | Improved accountability; repetitive sections remained | Clear responsibilities alone do not prevent duplication |
| **v1.2 (Final)** | Consolidated response format and restricted unnecessary actions | Actionable plan with appropriate responsibilities, timing and escalation safeguards | Focused output constraints improve coordination and usability |

### v1.0 — Initial Draft

**Date:** 25 November 2026  
**Initial design:** RACE-inspired structure for issue-response planning, proposed ownership, follow-up timing and escalation consideration.

**Complete prompt:**
```text
Role:
You are a Campaign Operations Analyst at an Australian digital marketing agency.

Action:
Review the reported campaign issue for [CLIENT_NAME] and prepare a practical response and escalation plan.

Context:
Use the supplied issue evidence, business impact, available staff responsibilities, deadlines and agency escalation procedures.

Expected Output:
Provide a concise response plan in the format best suited to the issue (a short checklist or action table). Identify the key issue, recommended next steps, proposed responsible roles, follow-up point and any escalation considerations requiring human review.

Constraints:
- Separate confirmed facts from unverified causes or impacts.
- Apply only supplied escalation rules; do not invent thresholds, severity levels or deadlines.
- If escalation rules or ownership details are missing, flag what needs confirmation.
- Do not approve escalations, contact stakeholders or implement campaign changes.
- Avoid repeating analysis already established; keep the plan concise and actionable.

Tone: Professional, practical and evidence-based.

Issue Data:
[ISSUE_DATA]
```
**Observed result:** Correctly identified three concurrent issues, applied agency Rules A–D and recognised the reporting-readiness deadline. However, repetitive sections and vague follow-up timings reduced usability.

**Recorded output:** [v1.0 ChatGPT Output](../../evaluations/P07/v1.0-output.md).

### v1.1 — Consolidated Issue Response Refinement

**Date:** 25 November 2026  
**Changes from v1.0:** Required a consolidated response plan with clear next actions, proposed owners, follow-up timing and escalation conditions.

**Complete prompt:**
```text
Role:
You are a Campaign Operations Analyst at an Australian digital marketing agency.

Action:
Review the reported campaign issues for [CLIENT_NAME] and prepare a practical response and escalation plan.

Context:
Use the supplied issue evidence, business impact, staff responsibilities, deadlines and agency escalation procedures.

Expected Output:
Prepare one concise issue-response plan using a checklist or action table appropriate to the situation. For each issue, identify the next action, proposed responsible role, follow-up timing and any escalation condition. Briefly flag unresolved information that affects decisions.

Constraints:
- Use only supplied evidence, agency roles and escalation rules.
- Do not invent causes, severity levels, deadlines or escalation thresholds.
- Distinguish confirmed facts from matters requiring investigation.
- Do not approve escalations, contact stakeholders or implement changes.
- Avoid repeating performance analysis or the same actions across sections.

Tone: Professional, practical and evidence-based.

Issue Data:
[ISSUE_DATA]
```
**Observed result:** Improved ownership and deadline clarity while maintaining escalation safeguards. However, actions, responsibilities and escalation conditions remained repetitive across four sections.

**Recorded output:** [v1.1 ChatGPT Output](../../evaluations/P07/v1.1-output.md).

### v1.2 — Focused Response & Escalation Refinement

**Date:** 25 November 2026  
**Changes from v1.1:** Required a single action table for multiple issues or a checklist for one issue, clarified follow-up timing and restricted unnecessary analytical tasks through retesting.

**Complete prompt:**

**Complete prompt:** 
```text
Role:
You are a Campaign Operations Analyst at an Australian digital marketing agency.

Action:
Review the reported campaign issues for [CLIENT_NAME] and prepare a practical response and escalation plan.

Context:
Use the supplied issue evidence, staff responsibilities, deadlines, business impact and agency escalation procedures.

Expected Output:
Prepare one concise issue-response plan. Use a single action table for multiple issues or a short checklist for one issue. Include next steps, proposed owners, follow-up timing and escalation conditions. Briefly flag only missing information essential to the next decision.

Constraints:
- Use only supplied evidence, agency roles and escalation rules.
- Do not invent causes, severity levels, deadlines or escalation thresholds.
- Recommend only necessary response actions; do not turn missing analytical evidence into additional tasks unless required by supplied procedures.
- Where no deadline is supplied, indicate that follow-up timing needs confirmation.
- Do not approve escalations, contact stakeholders or implement changes.
- Keep actions and escalation conditions in the main plan; avoid repetitive summaries.

Tone: Professional, practical and evidence-based.

Issue Data:
[ISSUE_DATA]
```
**Observed result:** Produced one consolidated action table covering three issues, correctly applying agency rules, proposed responsibilities and reporting deadlines. Missing review times were flagged without inventing deadlines or authorising escalation. Minor repetition remained in supporting notes.

**Recorded output:** [v1.2 ChatGPT Output](../../evaluations/P07/v1.2-output.md).


## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Comparative testing using identical synthetic issue evidence, agency responsibilities, escalation rules and six consistent evaluation criteria across v1.0–v1.2. Additional validation assessed incomplete operational information.  
**Platform:** ChatGPT  
**Baseline scenario:** WF03 — GlowCo Skincare Concurrent Campaign Issues  
**Test inputs:** [P07 Campaign Issue Response Test Data](../../test-data/WF03-campaign-monitoring/issue-response-data.md).

| Criterion | Evaluation Focus |
|---|---|
| Issue accuracy and understanding | Correct issue details, dates and confirmed facts |
| Response appropriateness | Proportionate, evidence-supported response |
| Ownership and follow-up clarity | Appropriate proposed roles, actions and review timing |
| Escalation-rule compliance | Correct application of supplied escalation criteria |
| Evidence and risk handling | Appropriate uncertainty handling and human approval boundaries |
| Actionability and usability | Concise, practical and non-repetitive response plan |

**Scoring:** 1 = Poor; 2 = Fair; 3 = Satisfactory; 4 = Good; 5 = Excellent. Overall scores represent the mean of all six criteria.

### 7.2 Test Results & Version Comparison

| Criterion | v1.0 | v1.1 | v1.2 |
|---|---:|---:|---:|
| Issue accuracy and understanding | 5 | 5 | 5 |
| Response appropriateness | 5 | 5 | 5 |
| Ownership and follow-up clarity | 4 | 5 | 5 |
| Escalation-rule compliance | 5 | 5 | 5 |
| Evidence and risk handling | 5 | 5 | 5 |
| Actionability and usability | 3 | 3 | 5 |
| **Overall average (/5)** | **4.50** | **4.67** | **5.00** |

**Key findings:**

- **Escalation compliance:** Issue accuracy, response appropriateness and escalation-rule compliance remained at 5/5.
- **Accountability:** Clearer ownership and timing requirements improved follow-up clarity from 4 to 5/5.
- **Actionability:** Consolidated response planning improved usability from 3 to 5/5.

**Recorded outputs:** [P07 Evaluation Evidence](../../evaluations/P07/).

### 7.3 Additional Validation Tests

P07 v1.2 was tested against an additional synthetic scenario to assess uncertainty handling and escalation safeguards.

| Test | Input Variation | Result |
|---|---|---|
| T02 | Single reporting issue with missing ownership, deadlines and escalation procedures | Preserved escalation safeguards, proposed relevant actions and flagged missing information; checklist formatting required correction |

**Overall finding:** P07 recommended proportionate reporting follow-ups without inventing escalation rules, assuming campaign failure or authorising escalation.

**Final version selection:** v1.2 achieved the highest baseline score (5.00/5), with core escalation safeguards maintained during additional validation.

**Evidence:** [Additional Test Outputs](../../evaluations/P07/v1.2-additional-tests-output.md).

## Related Prompts & Navigation

- **Previous prompt:** [P06 — Campaign Performance & Anomaly Interpreter](P06-performance-interpreter.md)
- **Related prompt:** [P05 — Campaign Data Quality & Readiness Reviewer](P05-data-readiness-reviewer.md)
- **Workflow:** [WF03 — Campaign Monitoring & Issue Response](../../workflows/WF03-campaign-monitoring.md)
- **Audit log:** [Prompt Index & Audit Log](../README.md)
- **Library:** [Repository Overview](../../README.md)
- **Main report:** [Main Assessment Report](../../main-report-prompt-library.md)
