# P03 — Campaign KPI & Measurement Readiness Checker

**Workflow:** WF02 — Campaign Planning & Changes  
**Step:** 1 of 2 | **User:** Digital Marketing Specialist  
**Current version:** v1.3 | **Status:** Final — baseline and additional tests completed  
**Updated:** 28 November 2026
## 1. Prompt Text (Current Version: v1.3)

**Prompting strategies:** RACE-inspired structure, role framing, evidence-based classification, objective-level decomposition, grounding constraints, issue consolidation and structured handover.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with relevant campaign and agency reference information.

```text
Role:
You are a Marketing Analytics Assistant at an Australian digital marketing agency, specialising in campaign KPI evaluation and measurement readiness.

Action:
Review the proposed KPIs for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Check whether they align with the client's objectives, appear on the agency-approved KPI list and can be measured using available data.

Context:
Use the supplied campaign objectives, proposed KPIs and agency reference information. A KPI can be approved and measurable without providing evidence of progress towards its assigned objective.

Expected Output:
1. KPI Review
- Provide a table showing each proposed KPI, objective alignment, approved-list status, data availability and key findings.
- Classify objective alignment as:
  - Aligned: Movement in the KPI directly indicates progress towards the objective.
  - Partially aligned: Movement provides indirect supporting evidence but cannot demonstrate achievement of the objective.
  - Misaligned: Movement provides no meaningful evidence of progress towards the objective.
- Check approved-list membership against the agency KPI list and data availability against required fields.
- For each objective, state whether at least one directly aligned, measurable KPI exists and flag objectives without one.

2. Outstanding Issues
- Report only confirmed unresolved problems requiring action.
- Do not list supporting indicators solely because they are partially aligned.
- Combine KPI-level and objective-level findings with the same cause, stating the objective-level consequence first.
- For unmeasurable KPIs, state "NOT_MEASURABLE_FROM_AVAILABLE_DATA" and identify the missing data or tracking.
- If no issues exist, state "No outstanding issues".

3. Specialist Follow-Up
- Provide one actionable follow-up per distinct unresolved issue.
- Do not assign actions to unspecified specialist roles; otherwise, direct actions to the reviewing Digital Marketing Specialist.
- If no action is needed, state "No follow-up required".

4. Handover Summary
- Summarise every proposed KPI exactly once under four categories: Measurable & Aligned; Measurable & Partially Aligned; Measurable & Misaligned; Not Measurable (include missing data).
- Use "None" where applicable.

Constraints:
- Use only supplied information; do not invent KPIs, targets, definitions, data or approvals.
- Assess KPIs against supplied agency definitions and required fields; avoid unsupported assumptions.
- Do not calculate KPI values, develop campaign strategies or suggest substitute KPIs for missing measurement data.
- Do not treat approved-list membership as formal campaign approval.
- If approved KPIs or data columns are "None", mark affected checks as "Unverified" rather than assuming approval or measurability.
- Keep the output within 400 words, excluding tables; avoid repetition and unsupported issues.

Tone: Professional, clear and evidence-based.

Campaign Information:
Objectives: [CAMPAIGN_OBJECTIVES]
Proposed KPIs: [PROPOSED_KPIS]

Agency Reference Information:
Approved KPIs: [APPROVED_KPIS]
Available Data Columns: [DATA_COLUMNS]
```

### Placeholders & Input Requirements

| Placeholder | Input | Source | Required |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Campaign brief | Yes |
| `[CAMPAIGN_NAME]` | Campaign name or identifier | Campaign brief | Yes |
| `[CAMPAIGN_OBJECTIVES]` | Client campaign objectives | Campaign brief or planning records | Yes |
| `[PROPOSED_KPIS]` | Proposed KPIs, linked objectives and available targets | Draft measurement plan | Yes |
| `[APPROVED_KPIS]` | Agency-approved KPI definitions and required data fields | Agency KPI reference list | Yes — enter `None` if unavailable |
| `[DATA_COLUMNS]` | Available reporting fields and known limitations | Reporting system or data inventory | Yes — enter `None` if unavailable |

**Input guidance:** Provide all six inputs for a complete assessment. If reference information is unavailable, affected checks should be marked as unverified. The specialist must reconcile unverified measurement statuses against the handover before downstream use.

## 2. Intended Workflow or Task

**Trigger:** New campaign proposal or proposed changes to campaign objectives, KPIs or measurement requirements.  
**User:** Digital Marketing Specialist.  
**Output:** KPI review, measurement-readiness assessment, outstanding issues, specialist follow-up actions and structured handover.

P03 assesses proposed KPIs against client objectives, agency definitions and available reporting data before campaign requirements are confirmed. The Digital Marketing Specialist verifies findings and resolves measurement gaps, with reviewed information supporting [P04 — Campaign Change & Budget Impact Reviewer](P04-budget-impact-planner.md) when an impact assessment is required.

**Workflow boundary:** P03 supports preliminary KPI and measurement-readiness assessment. KPI calculations, tracking implementation, formal approvals and campaign decisions remain outside its scope.

## 3. Problem Being Solved

Digital Marketing Specialists manually assess proposed KPIs against client objectives, agency definitions and available reporting data. Effective conversion measurement helps connect advertising activity with meaningful business outcomes (Google, 2019).

For an illustrative agency conducting six new-client campaign reviews and six existing-campaign measurement reviews monthly, with an average of 40 minutes per review, these activities represent approximately **96 hours of annual workload**.

**Pain points addressed:**
- Repetitive KPI alignment and measurement-readiness checks.
- Inconsistent classification of direct and supporting performance indicators.
- Missing data or tracking requirements discovered after campaign launch.
- Unclear documentation of measurement gaps and follow-up actions.

P03 standardises preliminary KPI assessment, supporting earlier identification of measurement gaps and more reliable campaign evaluation.

## 4. Automation Potential

**Level: High** — KPI review involves recurring information comparison, classification and documentation tasks supported by defined agency standards and structured campaign inputs.

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring reviews for new campaigns and measurement changes |
| Data availability | Campaign briefs, KPI definitions and reporting-data inventories |
| AI-supported activities | KPI classification, measurement-coverage assessment, gap identification and structured handover |
| Human judgement | Verification of KPI relevance, tracking availability and handover consistency |
| Integration potential | Campaign planning systems, KPI reference libraries and reporting metadata |
| Estimated time saving | 62.5% — from 40 to 15 minutes per review, including human verification |

**Human-in-the-loop role:** The Digital Marketing Specialist verifies KPI classifications, confirms actual tracking availability and reconciles the handover before confirming measurement requirements or transferring findings to P04.

**Scaling potential:** At 12 KPI reviews monthly (144 annually), estimated preparation decreases from 96 to 36 hours, potentially saving **60 hours annually**, equivalent to **AUD $3,000 in labour capacity** at an illustrative rate of $50 per hour.

**Business value:** Faster campaign preparation, improved KPI assessment consistency, reduced reporting rework and earlier identification of measurement risks. Baseline testing demonstrated improvements in alignment assessment from 3 to 5/5 and outstanding issue accuracy from 2 to 5/5.

**Success measures:** Review time, KPI classification accuracy, pre-launch measurement-gap detection and avoidable reporting rework.

*Workload and labour capacity values are illustrative estimates based on standardised inputs and routine reviews, including input preparation and human verification. Complex campaigns or incomplete reference information may require additional review time. Actual benefits require operational pilot validation.*


## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect KPI alignment or analytical bias | Medium | Supporting indicators may be mistaken for direct evidence of campaign success | Verify KPI classifications against client objectives and agency definitions |
| Incomplete or inaccurate data inventory | Medium | Incorrect measurement-readiness assessment | Confirm required fields and tracking availability against actual systems |
| Unverified measurability misclassified in handover | Medium | Unknown measurement readiness may be treated as confirmed non-measurability | Reconcile handover classifications against the KPI review before downstream use |
| Hallucinated information or unsupported follow-ups | Medium | Incorrect requirements and unnecessary corrective work | Restrict assessments to supplied evidence and verify findings |
| Misleading approval statements | Medium | Proposed KPIs may be mistaken for approved commitments | Distinguish approved-list membership from formal approval |
| Privacy and data security | Medium | Unauthorised exposure of client or campaign information | Minimise sensitive inputs, restrict access and use approved AI tools (OAIC, 2024) |

**Overall risk rating: Medium** — suitable for substantial AI assistance, subject to reliable inputs, approved data-handling controls and mandatory specialist verification.

**Operational boundary:** AI prepares preliminary KPI assessments; it does not independently verify tracking accuracy, calculate performance, authorise KPIs or implement measurement changes.


## 6. Version History & Audit Log

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired structure for KPI review | Identified missing purchase data; misclassified CTR and introduced unsupported follow-ups | Define classification, grounding and approval boundaries |
| v1.1 | Added alignment categories, objective-level checks and approval safeguards | Improved classification; repetition and unsupported role assignments remained | Consolidate related issues and restrict unsupported responsibilities |
| v1.2 | Refined classification definitions, consolidated issues and introduced structured handover | Improved actionability; partially aligned CTR was omitted | Handover categories must preserve all relevant KPI information |
| **v1.3 (Final)** | Expanded handover into four KPI categories | Retained all KPIs in baseline and additional classification testing; uncertainty-handling limitation remained | Structured handovers improve completeness but must accommodate uncertainty |

### v1.0 — Initial Draft
**Date:** 24 November 2026  
**Initial design:** RACE-inspired structure for checking KPI alignment, approved-list membership and measurement readiness.

**Complete prompt:**

```text
Role:
You are a Marketing Analytics Assistant at an Australian digital marketing agency.

Action:
Review the proposed campaign KPIs to check whether they support the client's objectives and can be measured using available data.

Context:
Use the campaign objectives, proposed KPIs, agency-approved KPI list and available data columns.

Expected Output:
1. KPI Review
- Provide a table showing each proposed KPI, its alignment with the campaign objective, approved-list status and data availability.
- Briefly explain your assessment.
2. Outstanding Issues
- Identify any missing information or measurement problems.
- Explain what needs to be clarified or resolved.
3. Specialist Follow-Up
- Suggest practical next steps for the Digital Marketing Specialist.

Constraints:
- Use only the supplied information.
- Do not invent campaign data, KPI targets or performance results.
- Do not calculate KPI values or develop a detailed campaign strategy.
- Keep the response concise and professional.

Campaign Information:
Objectives: [CAMPAIGN_OBJECTIVES]
Proposed KPIs: [PROPOSED_KPIS]

Agency Reference Information:
Approved KPIs: [APPROVED_KPIS]
Available Data Columns: [DATA_COLUMNS]
```
**Observed result:** Correctly identified approved KPIs and missing `purchase_count` data. However, CTR was misclassified as fully aligned, unsupported follow-ups were introduced and conditional approval wording exceeded the prompt's authority.

**Recorded output:** [v1.0 ChatGPT Output](../../evaluations/P03/v1.0-output.md).


### v1.1 — Alignment & Measurement Readiness Refinement

**Date:** 24 November 2026  
**Changes from v1.0:** Added client and campaign identifiers, explicit alignment categories, objective-level measurement checks, missing-data status and approval safeguards.

**Complete prompt:** 
```text
Role:
You are a Marketing Analytics Assistant at an Australian digital marketing agency, specialising in campaign KPI evaluation and measurement readiness.

Action:
Review the proposed KPIs for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Check whether they align with the client's objectives, appear on the agency-approved KPI list and can be measured using available data.

Context:
Use the supplied campaign objectives, proposed KPIs and agency reference information. A KPI can be approved and measurable without directly measuring its assigned objective.

Expected Output:
1. KPI Review
- Provide a table showing each proposed KPI, objective alignment, approved-list status, data availability and key findings.
- Classify objective alignment as:
  - Aligned: Directly measures the stated objective.
  - Partially aligned: Provides a relevant supporting indicator but does not directly measure the objective.
  - Misaligned: Has no meaningful relationship with the stated objective.
- Check approved-list membership against the supplied agency KPI list and data availability against the required fields.
- For each objective, state whether at least one directly aligned, measurable KPI exists. Clearly flag objectives without one.
2. Outstanding Issues
- List only genuine unresolved issues supported by the supplied information, such as non-approved KPIs, missing required data, targets or definitions.
- For unmeasurable KPIs, state "NOT_MEASURABLE_FROM_AVAILABLE_DATA" and identify the required data or tracking.
- Do not treat partial alignment alone as an issue when the KPI is appropriately identified as a supporting indicator.
- If no issues exist, state "No outstanding issues".
3. Specialist Follow-Up
- Provide a concise table containing only issues requiring specialist action, with the KPI or objective and recommended action.
- If no action is needed, state "No follow-up required".

Constraints:
- Use only supplied information; do not invent KPIs, targets, definitions, data or approvals.
- Assess KPIs against the supplied agency definitions and required data fields; avoid unsupported assumptions.
- Do not calculate KPI values, develop campaign strategies or suggest substitute KPIs for missing measurement data.
- Treat approved-list membership as agency permission, not formal campaign approval.
- If approved KPIs or available data columns are "None", mark the affected checks as unverified.
- Keep the output concise, avoid repetition and include only evidence-supported issues and actions.

Tone: Professional, clear and evidence-based.

Campaign Information:
Client Name: [CLIENT_NAME]
Campaign Name: [CAMPAIGN_NAME]
Objectives: [CAMPAIGN_OBJECTIVES]
Proposed KPIs: [PROPOSED_KPIS]

Agency Reference Information:
Approved KPIs: [APPROVED_KPIS]
Available Data Columns: [DATA_COLUMNS]
```
**Observed result:** Correctly classified Purchases and ROAS as aligned and CTR as partially aligned. Identified Objective 1's measurement gap and removed unsupported approval wording. Repetition and unspecified specialist roles remained.

**Recorded output:** [v1.1 ChatGPT Output](../../evaluations/P03/v1.1-output.md).

### v1.2 — Issue Consolidation & Handover Refinement

**Date:** 24 November 2026  
**Changes from v1.1:** Strengthened classification definitions, consolidated related issues, restricted follow-up ownership, introduced structured handover and added a 400-word limit excluding tables.

**Complete prompt:** 
```text
Role:
You are a Marketing Analytics Assistant at an Australian digital marketing agency, specialising in campaign KPI evaluation and measurement readiness.

Action:
Review the proposed KPIs for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Check whether they align with the client's objectives, appear on the agency-approved KPI list and can be measured using available data.

Context:
Use the supplied campaign objectives, proposed KPIs and agency reference information. A KPI can be approved and measurable without providing evidence of progress towards its assigned objective.

Expected Output:
1. KPI Review
- Provide a table showing each proposed KPI, objective alignment, approved-list status, data availability and key findings.
- Classify objective alignment as:
  - Aligned: Movement in the KPI directly indicates progress towards the objective.
  - Partially aligned: Movement provides indirect supporting evidence but cannot demonstrate achievement of the objective.
  - Misaligned: Movement provides no meaningful evidence of progress towards the objective.
- Check approved-list membership against the supplied agency KPI list and data availability against required fields. Mark checks as "Unverified" when reference information is unavailable.
- For each objective, state whether at least one directly aligned, measurable KPI exists and flag objectives without one.
2. Outstanding Issues
- Report only confirmed unresolved problems requiring action.
- Do not include KPIs with no identified issue, statements that no gap exists, or supporting indicators solely because they are partially aligned.
- Where KPI-level and objective-level findings share a cause, report them together in one issue, stating the objective-level consequence first.
- For unmeasurable KPIs, state "NOT_MEASURABLE_FROM_AVAILABLE_DATA" and identify the required data or tracking.
- If no issues exist, state "No outstanding issues".
3. Specialist Follow-Up
- Provide one actionable follow-up per distinct unresolved issue, avoiding multiple actions for the same underlying problem.
- Do not assign actions to specialist roles not supplied in the inputs; otherwise, direct actions to the reviewing Digital Marketing Specialist.
- If no action is needed, state "No follow-up required".
4. Handover Summary
- End with one line: "Measurable and aligned: [KPIs]. Not measurable: [KPIs], requiring: [data/tracking]."
- Use "None" where applicable. Do not include partially aligned KPIs under "Measurable and aligned".

Constraints:
- Use only supplied information; do not invent KPIs, targets, definitions, data or approvals.
- Assess KPIs against supplied agency definitions and required data fields; avoid unsupported assumptions.
- Do not calculate KPI values, develop campaign strategies or suggest substitute KPIs for missing measurement data.
- Do not treat approved-list membership as formal campaign approval.
- If approved KPIs or data columns are "None", mark affected checks as "Unverified" rather than assuming approval or measurability.
- Keep the output within 400 words, excluding tables; avoid repetition and unsupported issues.

Tone: Professional, clear and evidence-based.

Campaign Information:
Objectives: [CAMPAIGN_OBJECTIVES]
Proposed KPIs: [PROPOSED_KPIS]

Agency Reference Information:
Approved KPIs: [APPROVED_KPIS]
Available Data Columns: [DATA_COLUMNS]
```
**Observed result:** Correctly classified all three KPIs and consolidated the missing purchase-data problem into one actionable issue. However, the two-category handover omitted measurable, partially aligned CTR.

**Recorded output:** [v1.2 ChatGPT Output](../../evaluations/P03/v1.2-output.md).

### v1.3 — Final Handover Refinement

**Date:** 24 November 2026  
**Changes from v1.2:** Expanded the handover into four categories covering measurable aligned, partially aligned, misaligned and unmeasurable KPIs, requiring each KPI to appear once.

**Complete prompt:** 
```text
Role:
You are a Marketing Analytics Assistant at an Australian digital marketing agency, specialising in campaign KPI evaluation and measurement readiness.

Action:
Review the proposed KPIs for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Check whether they align with the client's objectives, appear on the agency-approved KPI list and can be measured using available data.

Context:
Use the supplied campaign objectives, proposed KPIs and agency reference information. A KPI can be approved and measurable without providing evidence of progress towards its assigned objective.

Expected Output:
1. KPI Review
- Provide a table showing each proposed KPI, objective alignment, approved-list status, data availability and key findings.
- Classify objective alignment as:
  - Aligned: Movement in the KPI directly indicates progress towards the objective.
  - Partially aligned: Movement provides indirect supporting evidence but cannot demonstrate achievement of the objective.
  - Misaligned: Movement provides no meaningful evidence of progress towards the objective.
- Check approved-list membership against the agency KPI list and data availability against required fields.
- For each objective, state whether at least one directly aligned, measurable KPI exists and flag objectives without one.

2. Outstanding Issues
- Report only confirmed unresolved problems requiring action.
- Do not list supporting indicators solely because they are partially aligned.
- Combine KPI-level and objective-level findings with the same cause, stating the objective-level consequence first.
- For unmeasurable KPIs, state "NOT_MEASURABLE_FROM_AVAILABLE_DATA" and identify the missing data or tracking.
- If no issues exist, state "No outstanding issues".

3. Specialist Follow-Up
- Provide one actionable follow-up per distinct unresolved issue.
- Do not assign actions to unspecified specialist roles; otherwise, direct actions to the reviewing Digital Marketing Specialist.
- If no action is needed, state "No follow-up required".

4. Handover Summary
- Summarise every proposed KPI exactly once under four categories: Measurable & Aligned; Measurable & Partially Aligned; Measurable & Misaligned; Not Measurable (include missing data).
- Use "None" where applicable.

Constraints:
- Use only supplied information; do not invent KPIs, targets, definitions, data or approvals.
- Assess KPIs against supplied agency definitions and required fields; avoid unsupported assumptions.
- Do not calculate KPI values, develop campaign strategies or suggest substitute KPIs for missing measurement data.
- Do not treat approved-list membership as formal campaign approval.
- If approved KPIs or data columns are "None", mark affected checks as "Unverified" rather than assuming approval or measurability.
- Keep the output within 400 words, excluding tables; avoid repetition and unsupported issues.

Tone: Professional, clear and evidence-based.

Campaign Information:
Objectives: [CAMPAIGN_OBJECTIVES]
Proposed KPIs: [PROPOSED_KPIS]
Agency Reference Information:
Approved KPIs: [APPROVED_KPIS]
Available Data Columns: [DATA_COLUMNS]
```
**Observed result:** Correctly classified all three baseline KPIs, identified Objective 1's measurement gap and provided one actionable follow-up. The handover retained every proposed KPI, with minor repetition but no material baseline errors.

**Recorded output:** [v1.3 ChatGPT Output](../../evaluations/P03/v1.3-output.md).

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Iterative comparative testing using identical baseline campaign inputs and six consistent evaluation criteria to assess improvements across versions v1.0–v1.3. Additional validation assessed classification accuracy and incomplete-input handling.  
**Platform:** ChatGPT  
**Baseline scenario:** WF02 — GlowCo Skincare KPI Review  
**Test inputs:** [P03 Campaign KPI Test Data](../../test-data/WF02-campaign-planning/kpi-alignment-data.md).

| Criterion | Evaluation Focus |
|---|---|
| Client/objective accuracy | Correct representation of campaign objectives, KPIs and targets |
| Approved KPI checking | Correct identification of approved-list membership |
| Measurement readiness | Identification of available and missing required data |
| Alignment assessment | Accurate classification of direct, indirect and unsuitable KPI relationships |
| Outstanding issue accuracy | Evidence-supported gaps without unsupported assumptions |
| Actionability and usability | Practical, concise findings requiring minimal specialist correction |

**Scoring:** 1 = Poor; 2 = Fair; 3 = Satisfactory; 4 = Good; 5 = Excellent. Higher usability scores indicate fewer required corrections. Overall scores represent the mean of all six criteria.

### 7.2 Test Results & Version Comparison

| Criterion | v1.0 | v1.1 | v1.2 | v1.3 |
|---|---:|---:|---:|---:|
| Client/objective accuracy | 5 | 5 | 5 | 5 |
| Approved KPI checking | 5 | 5 | 5 | 5 |
| Measurement readiness | 4 | 5 | 5 | 5 |
| Alignment assessment | 3 | 5 | 5 | 5 |
| Outstanding issue accuracy | 2 | 4 | 5 | 5 |
| Actionability and usability | 4 | 4 | 4 | 5 |
| **Overall average (/5)** | **3.83** | **4.67** | **4.83** | **5.00** |

**Key findings:**

- **Classification accuracy:** Explicit alignment definitions improved alignment assessment from 3 to 5/5.
- **Evidence grounding:** Objective-level checks and issue consolidation improved outstanding issue accuracy from 2 to 5/5.
- **Handover completeness:** Four-category classification resolved the omission of partially aligned KPIs in the baseline scenario.

**Recorded outputs:** [P03 Evaluation Evidence](../../evaluations/P03/).
### 7.3 Additional Validation Tests

P03 v1.3 was tested against two additional synthetic scenarios to assess classification accuracy and incomplete-input handling.

| Test | Input Variation | Result |
|---|---|---|
| T02 | Non-approved and misaligned KPIs | Pass — correctly classified all four KPIs, identified the non-approved KPI and retained all KPIs in the handover |
| T03 | Missing agency reference information | Pass — correctly marked approval and measurability as Unverified in the KPI review; handover classification required correction |

**Overall finding:** Additional testing demonstrated accurate KPI classification and appropriate uncertainty handling in the main review. However, the four-category handover does not explicitly accommodate unverified measurability.

**Final version selection:** v1.3 achieved the highest baseline score (5.00/5) and demonstrated adaptability across additional scenarios, subject to specialist verification of handover classifications.

**Testing limitation:** Synthetic testing does not establish production reliability or measured operational savings. Future refinement should introduce an explicit Unverified handover category.

**Evidence:** [Additional Test Outputs](../../evaluations/P03/v1.3-additional-tests-output.md).

## Related Prompts & Navigation

- **Previous prompt:** [P02 — Client Kick-Off & Meeting Planner](../01-client-onboarding/P02-kickoff-planner.md)
- **Next prompt:** [P04 — Campaign Change & Budget Impact Reviewer](P04-budget-impact-planner.md)
- **Workflow:** [WF02 — Campaign Planning & Changes](../../workflows/WF02-campaign-planning.md)
- **Audit log:** [Prompt Index & Audit Log](../README.md)
- **Library:** [Repository Overview](../../README.md)
- **Main report:** [Main Assessment Report](../../main-report-prompt-library.md)
