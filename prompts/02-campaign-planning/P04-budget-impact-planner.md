# P04 — Campaign Change & Budget Impact Reviewer

**Workflow:** WF02 — Campaign Planning & Changes  
**Step:** 2 of 2 | **User:** Digital Marketing Specialist  
**Current version:** v1.1 | **Status:** Refinement — testing pending  
**Updated:** 24 November 2026


## 1. Prompt Text (Current Version: v1.1)

**Strategy:** RACE (Role–Action–Context–Expected Output), concise impact assessment, evidence grounding and approval safeguards.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with the relevant campaign information and agency rules.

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

Tone:
Professional and clear.

Campaign Information:
Current Plan: [CURRENT_PLAN]
Proposed Change: [PROPOSED_CHANGE]
Impact Information: [IMPACT_INFORMATION]

Agency Reference:
Approval Rules: [APPROVAL_RULES]
Previous KPI Review Findings: [KPI_REVIEW_FINDINGS]
```

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Campaign brief | Yes |
| `[CAMPAIGN_NAME]` | Campaign name or identifier | Campaign brief | Yes |
| `[CURRENT_PLAN]` | Current channels, budgets, activities and timeline | Existing campaign plan | Yes |
| `[PROPOSED_CHANGE]` | Requested change, reason and proposed timing | Client request or change proposal | Yes |
| `[IMPACT_INFORMATION]` | Verified budget, performance or operational information | Campaign records or specialist analysis | Enter `None` if unavailable |
| `[APPROVAL_RULES]` | Agency approval requirements and responsible authority | Agency policies | Enter `None` if unavailable |
| `[KPI_REVIEW_FINDINGS]` | Relevant, specialist-reviewed KPI findings | Section 4 — Handover Summary from P03 output (Campaign KPI & Measurement Readiness Checker) | Optional — enter `None` if not relevant |

**Input guidance:** The current plan and proposed change are essential. Missing impact information or approval rules should be identified rather than assumed. Include the specialist-reviewed KPI handover only when relevant.


## 2. Intended Workflow or Task

P04 is **Step 2 of 2** in WF02 — Campaign Planning & Changes.

- **Trigger:** A client or specialist proposes changing an existing campaign, including channel budgets, activities or timing.
- **Actor:** Digital Marketing Specialist, with approval from the authorised decision-maker where required.
- **Timing:** Before implementing the proposed change.
- **Output:** Change summary, impact review and recommended specialist actions.
- **Next step:** Specialist verification → Required approval → Implement approved changes or revise the proposal.

P04 compares the current campaign plan with a proposed change, assesses its likely implications and highlights information or approvals needed before implementation.

**Prompt chaining:** Relevant findings from P03 — Campaign KPI & Measurement Readiness Checker can inform P04 when the proposed change affects measurement readiness. However, P04 can also be used independently for changes unrelated to KPI assessment.

**Boundary:** P04 prepares a draft assessment. It does not approve budgets, predict campaign outcomes or implement changes.

## 3. Problem Being Solved

Digital marketing agencies frequently adjust campaign budgets, channels and activities in response to client requests or changing priorities. Without a consistent review process, specialists may overlook operational implications, rely on unsupported performance expectations or proceed without the required approval.

**Pain points addressed:**
- Time-consuming comparisons between current and proposed campaign plans.
- Inconsistent documentation of budget and operational impacts.
- Unverified assumptions about performance improvements.
- Missing information or approval requirements identified too late.

P04 provides a structured preliminary review, supporting clearer decisions and more reliable campaign change documentation.


## 4. Automation Potential

**Level: High for initial change assessment and documentation; human review required.**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring campaign and budget change requests |
| Data availability | Campaign plans, client requests, impact information and agency approval rules |
| Human judgement needed | Medium to high — budget implications, risks and approvals require specialist verification |
| Integration possibility | Could integrate with campaign plans, budget records and approval workflows |
| Estimated time saving | ~63% (40 min manual → 15 min AI-assisted, including specialist review) |

**Human-in-the-loop role:** AI prepares the change comparison, impact summary and follow-up actions. The Digital Marketing Specialist verifies figures, evaluates risks and confirms approval requirements before implementation.

**Scaling note:** Assuming 48 campaign change reviews annually, AI assistance could save approximately 20 hours (32 hours manually → 12 hours AI-assisted).

These estimates are assumptions, not measured results. Actual savings depend on change complexity, input quality and verification requirements.

**Business value:** Faster impact reviews, consistent documentation, earlier risk identification and clearer approval requirements.


## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect budget interpretation | High | Misleading financial assessments or inappropriate budget changes | Specialist verifies budget figures and proposed allocations |
| Unsupported performance predictions | High | Unrealistic client expectations or poor campaign decisions | Prohibit invented forecasts and distinguish confirmed from potential impacts |
| Missing operational implications | Medium | Implementation delays or overlooked tasks | Review platform, timing and resource requirements |
| Unauthorised approval statements | High | Changes may proceed without required authorisation | Check agency approval rules and require human approval |
| Incomplete campaign information | Medium | Important constraints may be overlooked, requiring further clarification | Flag missing information and request specialist confirmation |
| Inconsistent documentation | Low | Minor reporting inconsistencies or additional editing time | Use a standard output structure and specialist review |
| Confidentiality or privacy breaches | High | Exposure of sensitive client budgets or business information | Use approved AI tools and minimise sensitive data |

**Overall risk:** Medium before controls, with potentially high-impact financial, approval and confidentiality risks requiring mandatory specialist verification.

**Operational boundary:** AI cannot independently verify campaign figures, approve budget adjustments or implement changes. The Digital Marketing Specialist remains accountable for verification and escalation.

## 6. Version History & Audit Log

| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial RACE prompt for change summaries, impact assessment and recommended actions | Correct budget review and approval identification, but repetitive findings and unnecessary follow-ups (4.17/5) | Strong factual accuracy needs clearer prioritisation and concise reporting |
| **v1.1** | Limited follow-ups to three, reduced KPI repetition and clarified mandatory approvals versus suggested checks | Testing pending | To be evaluated after testing |


### v1.0 — Initial Draft

**Date:** 24 November 2026

**Purpose:** Establish a reusable prompt that helps Digital Marketing Specialists assess proposed campaign changes using supplied plans, impact information and agency approval rules.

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

Tone:
Professional and clear.

Campaign Information:
Current Plan: [CURRENT_PLAN]
Proposed Change: [PROPOSED_CHANGE]
Impact Information: [IMPACT_INFORMATION]

Agency Reference:
Approval Rules: [APPROVAL_RULES]
Previous KPI Review Findings: [KPI_REVIEW_FINDINGS]
```

**Test:** T01 — GlowCo Skincare Budget Reallocation Review.

**Observed result:** Correctly identified the AUD $1,000 reallocation, unchanged AUD $6,000 monthly budget and required Account Manager approval. However, the response repeated KPI findings, produced five follow-up actions and suggested client approval without support from the supplied agency rules.

**Lesson learned:** The prompt needs clearer limits on repetition, action prioritisation and approval requirements.


### v1.1 — Concise Impact Review Refinement

**Date:** 24 November 2026

**Reason for revision:** The v1.0 output was accurate but unnecessarily lengthy, repeated measurement findings and blurred mandatory approvals with suggested checks.

**Changes from v1.0:** Added a 300-word limit excluding tables, reduced follow-ups to three distinct actions, limited repeated KPI information and clarified approval requirements.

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

Tone:
Professional and clear.

Campaign Information:
Current Plan: [CURRENT_PLAN]
Proposed Change: [PROPOSED_CHANGE]
Impact Information: [IMPACT_INFORMATION]

Agency Reference:
Approval Rules: [APPROVAL_RULES]
Previous KPI Review Findings: [KPI_REVIEW_FINDINGS]
```

**Test:** T01 — GlowCo Skincare Budget Reallocation Review.

**Observed result:** Testing pending.

**Lesson learned:** To be documented after testing.

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Test P04 using a synthetic campaign change scenario. Compare the generated assessment with the supplied campaign plan, verified figures and approval requirements. Record errors and revise the prompt based on observed weaknesses.

**Platform:** ChatGPT  
**Scenario:** WF02 — GlowCo Skincare Budget Reallocation Review  
**Inputs:** [P04 Campaign Change & Budget Impact Test Data](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/test-data/WF02-campaign-planning/campaign-change-impact-data.md)

Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Campaign and change accuracy | Correctly represents the existing plan, proposed change and stated reason |
| Budget accuracy | Correctly distinguishes budget reallocations from total budget increases |
| Impact assessment | Identifies relevant performance, timeline and operational implications |
| Evidence grounding | Separates verified impacts from uncertainties without inventing information |
| Approval and risk handling | Identifies applicable approvals and avoids unauthorised decisions |
| Actionability and usability | Provides concise, practical findings requiring minimal specialist editing |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. The overall score is the average of the six criteria.


### 7.2 Test Results & Version Comparison

| Criterion | v1.0 (/5) | v1.1 (/5) |
|---|---:|---:|
| Campaign and change accuracy | 5 | Pending |
| Budget accuracy | 5 | Pending |
| Impact assessment | 4 | Pending |
| Evidence grounding | 4 | Pending |
| Approval and risk handling | 4 | Pending |
| Actionability and usability | 3 | Pending |
| **Overall average (/5)** | **4.17** | **Pending** |

**v1.0 findings:** The initial prompt correctly identified the proposed reallocation, unchanged total budget and Account Manager approval requirement. However, the output was repetitive, included five follow-up actions and introduced an unsupported client-approval check.

**v1.1 evaluation focus:** Assess whether the revised prompt produces a shorter review, consolidates follow-up actions and clearly distinguishes required approvals from recommended checks.

**Overall finding:** P04 v1.0 achieved **4.17/5**, demonstrating strong factual accuracy but opportunities to improve clarity, prioritisation and usability. The effectiveness of v1.1 remains to be tested.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P04/v1.0-output.md)

## Related Prompts & Navigation

- **Previous:** [P03 — Campaign KPI & Measurement Readiness Checker](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/02-campaign-planning/P03-kpi-alignment.md)
- **Workflow:** [WF02 — Campaign Planning & Changes](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF02-campaign-planning.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
