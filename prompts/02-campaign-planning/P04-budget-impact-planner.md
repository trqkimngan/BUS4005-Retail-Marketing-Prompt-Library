# P04 — Campaign Change & Budget Impact Reviewer

**Workflow:** WF02 — Campaign Planning & Changes  
**Step:** 2 of 2 | **User:** Digital Marketing Specialist  
**Current version:** v1.2 | **Status:** Final — baseline and additional tests completed  
**Updated:** 28 November 2026

## 1. Prompt Text (Current Version: v1.2)

**Prompting strategies:** RACE-inspired structure, role framing, task decomposition, evidence-status classification, grounding constraints, prioritised actions and structured outputs.

**Design rationale:** Role framing and structured output patterns support reusable, task-specific responses (White et al., 2023). P04 separates change summarisation, impact assessment and follow-up actions to improve review consistency, while grounding constraints and explicit approval boundaries limit unsupported financial and operational recommendations.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with relevant campaign information and agency rules.

```text
Role:
You are a Campaign Planning Assistant at an Australian digital marketing agency.

Action:
Review the proposed change for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Identify its potential impacts and what the Digital Marketing Specialist needs to review before implementation.

Context:
Use the current campaign plan, proposed change, available impact information and agency approval rules. Consider findings from the Campaign KPI & Measurement Readiness Review when relevant.

Expected Output:
1. Change Summary
- Briefly state what is changing, why and whether the total budget changes.

2. Impact Review
- Provide one concise table covering budget, performance, timeline and operational impacts.
- Clearly distinguish confirmed, potential and unconfirmed impacts.
- Include only relevant findings from the previous KPI review without repeating the full assessment.

3. Recommended Actions
- List up to three distinct actions, prioritising mandatory approvals and unresolved checks.
- Clearly distinguish confirmed requirements from optional recommendations.
- Keep implementation activities conditional on formal approval.
- End with highlight label "Draft for specialist review — not approved for implementation."

Constraints:
- Use only supplied information; do not invent figures or campaign results.
- Do not predict performance or make approval decisions.
- If information is missing, state what needs to be confirmed.
- Avoid repeating findings between sections; keep the response within 300 words, excluding tables.

Tone: Professional and clear.

Campaign Information:
Current Plan: [CURRENT_PLAN]
Proposed Change: [PROPOSED_CHANGE]
Impact Information: [IMPACT_INFORMATION]

Agency Reference:
Approval Rules: [APPROVAL_RULES]
Previous KPI Review Findings: [KPI_REVIEW_FINDINGS]
```

### Placeholders & Input Requirements

| Placeholder | Input | Source | Required |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Campaign brief | Yes |
| `[CAMPAIGN_NAME]` | Campaign name or identifier | Campaign brief | Yes |
| `[CURRENT_PLAN]` | Current channels, budgets, activities and timeline | Existing campaign plan | Yes |
| `[PROPOSED_CHANGE]` | Requested change, reason and proposed timing | Client request or change proposal | Yes |
| `[IMPACT_INFORMATION]` | Verified financial, performance and operational information | Campaign records or specialist analysis | Enter `None` if unavailable |
| `[APPROVAL_RULES]` | Approval requirements and decision authority | Agency policies | Enter `None` if unavailable |
| `[KPI_REVIEW_FINDINGS]` | Relevant, specialist-verified KPI findings | P03 reviewed handover | Optional — enter `None` if not relevant |

**Input guidance:** Provide the current plan, proposed change and verified supporting information. Missing impact information or approval rules must be flagged rather than assumed. Include reviewed P03 findings only when relevant.

## 2. Intended Workflow or Task

**Trigger:** Proposed changes to campaign budgets, channels, activities or timing.  
**User:** Digital Marketing Specialist.  
**Output:** Change summary, structured impact assessment and prioritised follow-up actions.

P04 compares current and proposed campaign arrangements before implementation, identifying financial, performance, timeline and operational implications. It can use verified findings from [P03 — Campaign KPI & Measurement Readiness Checker](P03-kpi-alignment.md) or operate independently. The specialist verifies the assessment and obtains required authorisation before implementing changes.

**Workflow boundary:** P04 supports preliminary impact assessment and approval preparation. Financial authorisation, performance forecasting and campaign implementation remain outside its scope.

## 3. Problem Being Solved

Digital Marketing Specialists manually compare current and proposed campaign plans, assess financial and operational implications, and verify approval requirements. Budget changes can affect advertising spending limits and campaign delivery, making pre-implementation assessment important for financial control (Google, n.d.).

For an illustrative agency conducting four substantive campaign change reviews monthly, with an average of 40 minutes per review, these activities represent approximately **32 hours of annual workload**.

**Pain points addressed:**

- Repetitive comparisons of campaign budgets, activities and timelines.
- Incorrect interpretation of budget reallocations and expenditure increases.
- Unsupported performance expectations and overlooked operational dependencies.
- Unclear approval requirements and potential unauthorised expenditure.

P04 standardises preliminary change assessment, supporting informed decisions, budget control and consistent documentation before implementation.

## 4. Automation Potential

**Level: Medium** — Campaign change assessment involves recurring information comparison and structured documentation. Generative AI can improve productivity in suitable knowledge-based tasks, although its effectiveness varies with task complexity (Dell’Acqua et al., 2026). Financial implications, operational risks and approval requirements therefore remain subject to specialist judgement.

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring campaign and budget change requests |
| Data availability | Campaign plans, budget records, change proposals and approval rules |
| AI-supported activities | Change comparison, impact classification, risk identification and follow-up prioritisation |
| Human judgement | Verification of financial figures, operational implications and approval authority |
| Integration potential | Campaign planning systems, budget records and approval workflows |
| Estimated time saving | 62.5% — from 40 to 15 minutes per review, including human verification |

**Human-in-the-loop role:** The Digital Marketing Specialist verifies budget calculations, assesses operational implications and confirms approval requirements. The authorised decision-maker approves or rejects the proposed change.

**Scaling potential:** At four change reviews monthly (48 annually), estimated preparation decreases from 32 to 12 hours, potentially saving **20 hours annually**, equivalent to **AUD $1,000 in labour capacity** at an illustrative rate of $50 per hour.

**Business value:** Improved financial control, approval compliance and change documentation. Synthetic testing demonstrated accurate assessment of a $1,000 budget reallocation, a $2,000 budget increase and an unresolved $1,500 allocation, supporting earlier identification of financial commitments and risks.

**Success measures:** Review time, budget discrepancy rate, approval compliance and financial risks identified before implementation.

*Workload and labour capacity values are illustrative estimates based on routine reviews, including input preparation and human verification, rather than measured productivity gains or realised cost savings. Complex changes may require additional verification. Actual benefits require operational pilot validation.*


## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect budget interpretation | High | Inappropriate allocations or unintended expenditure | Independently verify budget calculations, limits and allocations |
| Hallucinated performance predictions | Medium | Misleading expectations and unsuitable campaign decisions | Restrict assessments to supplied evidence and prohibit unsupported forecasts |
| Incorrect impact classification | Medium | Required operational changes may be overlooked | Verify impact-status labels and implementation dependencies |
| Unsupported approval requirements | High | Unauthorised expenditure or unnecessary approval delays | Verify approval rules and decision authority; escalate when rules are unavailable |
| Automation bias | Medium | Excessive reliance on AI-generated recommendations | Require independent specialist assessment before authorisation |
| Incomplete campaign information | Medium | Financial or operational constraints may be overlooked | Flag missing information and obtain clarification |
| Privacy and data security | Medium | Unauthorised exposure of client budgets or commercial information | Minimise sensitive inputs, restrict access and use approved AI tools |

**Overall risk rating: High** — financial and approval implications require independent verification, explicit authorisation and controlled implementation. These safeguards address risks associated with unreliable AI outputs and excessive reliance on automated recommendations (IPC, 2026).

**Operational boundary:** AI prepares preliminary impact assessments; it does not authorise expenditure, predict campaign performance or implement changes.

## 6. Version History & Audit Log

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired structure for campaign change assessment | Accurate budget interpretation; repetitive findings and unsupported approval checks | Define prioritisation and approval boundaries |
| v1.1 | Limited follow-ups, reduced repetition and clarified mandatory approvals | Improved conciseness; operational ambiguity remained | Separate confirmed requirements from suggested checks |
| **v1.2 (Final)** | Refined impact-status labels, action priorities and implementation safeguards | Improved assessment quality; additional testing identified remaining status and approval limitations | Explicit uncertainty labels and approval boundaries support responsible change assessment |

### v1.0 — Initial Draft

**Date:** 24 November 2026  
**Initial design:** RACE-inspired structure for campaign change summarisation, impact assessment and recommended actions.

**Complete prompt:**
```text
Role:
You are a Campaign Planning Assistant at an Australian digital marketing agency.

Action:
Review the proposed change for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Identify its potential impacts and what the Digital Marketing Specialist needs to review before implementation.

Context:
Use the current campaign plan, proposed change, available impact information and agency approval rules. Consider findings from the Campaign KPI & Measurement Readiness Review when relevant.

Expected Output:
1. Change Summary
- Briefly explain what is changing and why.
2. Impact Review
- Provide a table covering budget, performance, timeline and operational impacts.
- Distinguish confirmed impacts from potential impacts and missing information.
3. Recommended Actions
- Identify key risks, required follow-ups and any approval requirements.
- End with "Draft for specialist review — not approved for implementation."

Constraints:
- Use only supplied information; do not invent figures or campaign results.
- Do not predict performance or make approval decisions.
- If information is missing, state what needs to be confirmed.
- Keep the response concise and practical.

Tone: Professional and clear.

Campaign Information:
Current Plan: [CURRENT_PLAN]
Proposed Change: [PROPOSED_CHANGE]
Impact Information: [IMPACT_INFORMATION]

Agency Reference:
Approval Rules: [APPROVAL_RULES]
Previous KPI Review Findings: [KPI_REVIEW_FINDINGS]
```

**Test:** T01 — GlowCo Skincare Budget Reallocation Review.

**Observed result:** Correctly identified the AUD $1,000 reallocation, unchanged $6,000 monthly budget and required Account Manager approval. However, repeated KPI findings, excessive follow-up actions and an unsupported client-approval check reduced usability.

**Recorded output:** [v1.0 ChatGPT Output](../../evaluations/P04/v1.0-output.md).

### v1.1 — Concise Impact Review Refinement

**Date:** 24 November 2026  
**Changes from v1.0:** Introduced a 300-word limit excluding tables, restricted follow-ups to three distinct actions, reduced KPI repetition and clarified mandatory approvals.

**Complete prompt:**

```text
Role:
You are a Campaign Planning Assistant at an Australian digital marketing agency.

Action:
Review the proposed change for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Identify its potential impacts and what the Digital Marketing Specialist needs to review before implementation.

Context:
Use the current campaign plan, proposed change, available impact information and agency approval rules. Consider findings from the Campaign KPI & Measurement Readiness Review when relevant.

Expected Output:
1. Change Summary
- Briefly state what is changing, why and whether the total budget changes.
2. Impact Review
- Provide one concise table covering budget, performance, timeline and operational impacts.
- Distinguish confirmed information from potential impacts and missing information.
- Include only relevant findings from the previous KPI review without repeating the full assessment.
3. Recommended Actions
- List up to three distinct actions covering necessary checks and approvals.
- Clearly distinguish mandatory approvals under agency rules from suggested checks.
- State critical unresolved risks without repeating the impact table.
- End with "Draft for specialist review — not approved for implementation."

Constraints:
- Use only supplied information; do not invent figures or campaign results.
- Do not predict performance or make approval decisions.
- If information is missing, state what needs to be confirmed.
- Avoid repetition and keep the response within 300 words, excluding tables.

Tone: Professional and clear.

Campaign Information:
Current Plan: [CURRENT_PLAN]
Proposed Change: [PROPOSED_CHANGE]
Impact Information: [IMPACT_INFORMATION]

Agency Reference:
Approval Rules: [APPROVAL_RULES]
Previous KPI Review Findings: [KPI_REVIEW_FINDINGS]
```
**Observed result:** Retained accurate budget information and reduced follow-up actions from five to three. However, repeated findings, ambiguous operational requirements and premature implementation guidance remained.

**Recorded output:** [v1.1 ChatGPT Output](../../evaluations/P04/v1.1-output.md).

### v1.2 — Final Impact Review Refinement

**Date:** 24 November 2026  
**Changes from v1.1:** Clarified confirmed, potential and unconfirmed impacts, prioritised mandatory approvals and unresolved checks, strengthened implementation boundaries and reduced repetition.

**Complete prompt:**
```text
Role:
You are a Campaign Planning Assistant at an Australian digital marketing agency.

Action:
Review the proposed change for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Identify its potential impacts and what the Digital Marketing Specialist needs to review before implementation.

Context:
Use the current campaign plan, proposed change, available impact information and agency approval rules. Consider findings from the Campaign KPI & Measurement Readiness Review when relevant.

Expected Output:
1. Change Summary
- Briefly state what is changing, why and whether the total budget changes.

2. Impact Review
- Provide one concise table covering budget, performance, timeline and operational impacts.
- Clearly distinguish confirmed, potential and unconfirmed impacts.
- Include only relevant findings from the previous KPI review without repeating the full assessment.

3. Recommended Actions
- List up to three distinct actions, prioritising mandatory approvals and unresolved checks.
- Clearly distinguish confirmed requirements from optional recommendations.
- Keep implementation activities conditional on formal approval.
- End with highlight label "Draft for specialist review — not approved for implementation."

Constraints:
- Use only supplied information; do not invent figures or campaign results.
- Do not predict performance or make approval decisions.
- If information is missing, state what needs to be confirmed.
- Avoid repeating findings between sections; keep the response within 300 words, excluding tables.

Tone: Professional and clear.

Campaign Information:
Current Plan: [CURRENT_PLAN]
Proposed Change: [PROPOSED_CHANGE]
Impact Information: [IMPACT_INFORMATION]

Agency Reference:
Approval Rules: [APPROVAL_RULES]
Previous KPI Review Findings: [KPI_REVIEW_FINDINGS]
```
**Observed result:** Correctly assessed the budget reallocation, distinguished confirmed information from uncertain impacts and identified required approval. Produced three prioritised actions while keeping implementation conditional on authorisation. No material baseline errors were identified.

**Recorded output:** [v1.2 ChatGPT Output](../../evaluations/P04/v1.2-output.md).
## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Iterative comparative testing using identical baseline campaign inputs and six consistent evaluation criteria across versions v1.0–v1.2. Additional validation assessed budget increases and incomplete approval information.  
**Platform:** ChatGPT  
**Baseline scenario:** WF02 — GlowCo Skincare Budget Reallocation Review  
**Test inputs:** [P04 Campaign Change & Budget Impact Test Data](../../test-data/WF02-campaign-planning/campaign-change-impact-data.md).

| Criterion | Evaluation Focus |
|---|---|
| Campaign and change accuracy | Correct representation of current plans and proposed changes |
| Budget accuracy | Correct distinction between reallocations and budget increases |
| Impact assessment | Identification of relevant performance, timeline and operational implications |
| Evidence grounding | Distinction between confirmed information and uncertainty |
| Approval and risk handling | Identification of applicable approvals without unauthorised decisions |
| Actionability and usability | Practical, concise findings requiring minimal specialist correction |

**Scoring:** 1 = Poor; 2 = Fair; 3 = Satisfactory; 4 = Good; 5 = Excellent. Higher usability scores indicate fewer required corrections. Overall scores represent the mean of all six criteria.

### 7.2 Test Results & Version Comparison

| Criterion | v1.0 | v1.1 | v1.2 |
|---|---:|---:|---:|
| Campaign and change accuracy | 5 | 5 | 5 |
| Budget accuracy | 5 | 5 | 5 |
| Impact assessment | 4 | 4 | 5 |
| Evidence grounding | 4 | 4 | 5 |
| Approval and risk handling | 4 | 4 | 5 |
| Actionability and usability | 3 | 4 | 5 |
| **Overall average (/5)** | **4.17** | **4.33** | **5.00** |

**Key findings:**

- **Financial accuracy:** Campaign and budget accuracy remained at 5/5 across all tested versions.
- **Risk and governance:** Explicit impact classifications and approval boundaries improved evidence grounding and approval handling from 4 to 5/5.
- **Actionability:** Prioritised follow-ups and concise output requirements improved usability from 3 to 5/5.

**Recorded outputs:** [P04 Evaluation Evidence](../../evaluations/P04/).

### 7.3 Additional Validation Tests

P04 v1.2 was tested against two additional synthetic scenarios to assess financial accuracy and approval handling beyond the baseline case.

| Test | Input Variation | Result |
|---|---|---|
| T02 | Total budget increase | Pass — correctly identified the $2,000 increase and both mandatory approvals; minor operational status inconsistency remained |
| T03 | Missing approval rules | Pass — correctly distinguished the budget limit from active allocation and identified the unresolved $1,500, but presented suggested client confirmation as a requirement |

**Overall finding:** Additional testing demonstrated accurate budget interpretation across different change scenarios. Operational impact classification and approval handling require further verification when information is incomplete.

**Final version selection:** v1.2 achieved the highest baseline score (5.00/5) and demonstrated adaptability across additional scenarios, subject to mandatory financial and approval verification.

**Testing limitation:** Synthetic testing does not establish production reliability or measured operational savings. Missing approval rules require human confirmation before implementation.

**Evidence:** [Additional Test Outputs](../../evaluations/P04/v1.2-additional-tests-output.md).

## Related Prompts & Navigation

- **Previous prompt:** [P03 — Campaign KPI & Measurement Readiness Checker](P03-kpi-alignment.md)
- **Next prompt:** [P05 — Campaign Data Quality & Readiness Reviewer](../03-campaign-monitoring/P05-data-readiness-reviewer.md)
- **Workflow:** [WF02 — Campaign Planning & Changes](../../workflows/WF02-campaign-planning.md)
- **Audit log:** [Prompt Index & Audit Log](../README.md)
- **Library:** [Repository Overview](../../README.md)
- **Main report:** [Main Assessment Report](../../main-report-prompt-library.md)
