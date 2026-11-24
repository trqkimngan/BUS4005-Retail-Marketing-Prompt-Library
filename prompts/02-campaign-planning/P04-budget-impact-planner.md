# P04 — Campaign Change & Budget Impact Reviewer

**Workflow:** WF02 — Campaign Planning & Changes  
**Step:** 2 of 2 | **User:** Digital Marketing Specialist  
**Current version:** v1.2 | **Status:** Final — baseline and additional tests completed
**Updated:** 24 November 2026


## 1. Prompt Text (Current Version: v1.2)

**Strategy:** RACE (Role–Action–Context–Expected Output), concise impact assessment, evidence grounding, prioritised actions and human approval safeguards.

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
| **v1.0** | Initial RACE prompt for campaign change summaries, impact assessment and recommended actions | Correct budget review and approval identification, but repetitive findings and unnecessary follow-ups (4.17/5) | Strong factual accuracy needs clearer prioritisation and concise reporting |
| **v1.1** | Limited follow-ups to three, reduced KPI repetition and clarified mandatory approvals versus suggested checks | Produced a shorter review with three prioritised actions, but some repetition and operational ambiguity remained (4.33/5) | Further refinement was needed to distinguish requirements from recommendations and maintain the review boundary |
| **v1.2** | Clarified impact-status labels, prioritised required actions and kept implementation conditional on approval | Produced a concise, accurate review with clear uncertainty and approval handling (5.00/5 on T01) | Explicit status distinctions and human approval safeguards improved usability |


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

**Observed result:** The output correctly identified the unchanged AUD $6,000 budget, reduced follow-up actions from five to three and clearly identified mandatory Account Manager approval. However, some budget and KPI findings were repeated, operational checks were not always distinguished from confirmed requirements, and implementation guidance extended beyond the review stage.

**Lesson learned:** Clearer evidence labels, action boundaries and reduced repetition could improve the review's usability.


### v1.2 — Final Impact Review Refinement

**Date:** 24 November 2026

**Reason for revision:** The v1.1 output remained somewhat repetitive and did not consistently separate confirmed requirements, suggested checks and implementation activities.

**Changes from v1.1:** Clarified confirmed, potential and unconfirmed impacts, prioritised mandatory approvals and unresolved checks, strengthened the approval boundary and reduced repetition.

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

**Test:** T01 — GlowCo Skincare Budget Reallocation Review, using the same inputs as previous versions.

**Observed result:** The output correctly identified the AUD $1,000 reallocation, unchanged AUD $6,000 monthly budget and required Account Manager approval. It clearly distinguished confirmed information from uncertain performance and operational impacts, retained relevant KPI findings and provided three prioritised actions. Implementation remained conditional on approval.

**Lesson learned:** Clear status labels and prioritised follow-ups improved the assessment without adding unnecessary complexity. No material errors were identified in the baseline test.

**Additional validation:** T02 confirmed correct handling of a total budget increase and multiple approval requirements. T03 confirmed appropriate budget interpretation when approval rules were unavailable, but revealed a tendency to treat suggested client confirmation as a requirement. These limitations remain subject to specialist review; v1.2 was retained without further changes.

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Iterative testing used the same synthetic GlowCo budget reallocation scenario (T01) across v1.0–v1.2. The final v1.2 prompt was additionally tested against a total budget increase (T02) and missing approval rules (T03) to assess generalisability and identify remaining limitations.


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
| Criterion | v1.0 (/5) | v1.1 (/5) | v1.2 (/5) |
|---|---:|---:|---:|
| Campaign and change accuracy | 5 | 5 | 5 |
| Budget accuracy | 5 | 5 | 5 |
| Impact assessment | 4 | 4 | 5 |
| Evidence grounding | 4 | 4 | 5 |
| Approval and risk handling | 4 | 4 | 5 |
| Actionability and usability | 3 | 4 | 5 |
| **Overall average (/5)** | **4.17** | **4.33** | **5.00** |

**v1.0 findings:** Correctly identified the budget reallocation and required approval, but repeated KPI findings, generated five follow-up actions and introduced an unsupported client-approval check.

**v1.1 findings:** Improved conciseness and reduced follow-ups to three actions. However, some findings were repeated, operational checks remained broad and implementation guidance was not clearly separated from the review stage.

**v1.2 findings:** Produced a concise impact assessment with confirmed, potential and unconfirmed information clearly distinguished. It identified the required Account Manager approval, retained relevant measurement limitations and provided three prioritised actions while keeping implementation conditional on authorisation.

**Overall finding:** P04 improved from **4.17/5 (v1.0)** to **4.33/5 (v1.1)** and **5.00/5 (v1.2)**. The final version demonstrated accurate budget interpretation, clearer impact reporting and appropriate approval safeguards. Scores reflect the GlowCo baseline only; more complex changes and incomplete approval information remain unvalidated.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P04/v1.0-output.md)
- [v1.1 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P04/v1.1-output.md)
- [v1.2 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P04/v1.2-output.md)


**Overall finding:** P04 improved from **4.17/5 (v1.0)** to **4.33/5 (v1.1)** and **5.00/5 (v1.2)** on the GlowCo baseline. The final version improved impact reporting, action prioritisation and approval safeguards. Additional tests identified minor limitations in impact-status classification and handling unspecified approval requirements.

### 7.3 Additional Validation 

| Test | Focus | Result | Key Finding |
|---|---|---|---|
| T02 — Total Budget Increase | Financial accuracy and multiple approvals | Pass | Correctly identified the $2,000 budget increase and both mandatory approvals; minor operational status inconsistency |
| T03 — Missing Approval Rules | Budget uncertainty and approval handling | Pass with limitation | Correctly distinguished budget limit and active allocation, but suggested client agreement as though it were required |

**T02 findings:** The output correctly identified the increase from AUD $6,000 to $8,000, required Account Manager approval and written client authorisation, and avoided unsupported performance forecasts. However, the required Google Ads budget update was labelled as a potential rather than confirmed operational impact.

**T03 findings:** The output correctly distinguished the unchanged AUD $4,000 budget limit from the proposed AUD $2,500 active allocation and identified the unresolved AUD $1,500. It did not invent a named approval authority, but presented client agreement as a required check despite approval rules being unavailable.

**Validation conclusion:** The additional tests support v1.2's usefulness across different budget-change scenarios. Human verification remains necessary, particularly when classifying operational impacts or interpreting missing approval rules. No further prompt revision was made.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P04/v1.0-output.md)
- [v1.1 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P04/v1.1-output.md)
- [v1.2 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P04/v1.2-output.md)
- [v1.2 Additional Test Outputs](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P04/v1.2-additional-tests-output.md)


## Related Prompts & Navigation
- **Previous:** [P03 — Campaign KPI & Measurement Readiness Checker](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/02-campaign-planning/P03-kpi-alignment.md)
- **Workflow:** [WF02 — Campaign Planning & Changes](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF02-campaign-planning.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
