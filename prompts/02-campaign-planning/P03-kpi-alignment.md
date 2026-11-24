# P03 — Campaign KPI & Measurement Readiness Checker

**Workflow:** WF02 — Campaign Planning & Changes  
**Step:** 1 of 2 | **User:** Digital Marketing Specialist  
**Current version:** v1.3 | **Status:** Final — baseline tested  
**Updated:** 24 November 2026


## 1. Prompt Text (Current Version: v1.3)

**Strategy:** RACE (Role–Action–Context–Expected Output), evidence-based KPI classification, objective-level measurement checking, issue consolidation and structured handover.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with the relevant campaign and agency reference information.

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

Tone:
Professional, clear and evidence-based.

Campaign Information:
Objectives: [CAMPAIGN_OBJECTIVES]
Proposed KPIs: [PROPOSED_KPIS]

Agency Reference Information:
Approved KPIs: [APPROVED_KPIS]
Available Data Columns: [DATA_COLUMNS]
```

### Placeholders and Input Requirements
| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Campaign brief | Yes |
| `[CAMPAIGN_NAME]` | Campaign name or identifier | Campaign brief | Yes |
| `[CAMPAIGN_OBJECTIVES]` | Client campaign objectives | Campaign brief or planning records | Yes |
| `[PROPOSED_KPIS]` | Proposed KPIs, linked objectives and available targets | Draft campaign measurement plan | Yes |
| `[APPROVED_KPIS]` | Agency-approved KPI definitions and required data fields | Agency KPI reference list | Yes — enter `None` if unavailable |
| `[DATA_COLUMNS]` | Available reporting columns and known limitations | Reporting system or data inventory | Yes — enter `None` if unavailable |

**Input guidance:** All six inputs are expected for a complete KPI review. If the approved KPI list or data columns are unavailable, enter `None`. P03 should perform a partial assessment and mark affected checks as unverified rather than make assumptions.

## 2. Intended Workflow or Task
P03 is **Step 1 of 2** in WF02 — Campaign Planning & Changes.

- **Trigger:** New campaign proposal or proposed changes to campaign objectives, KPIs or measurement arrangements.
- **Actor:** Digital Marketing Specialist (reviews and verifies the assessment).
- **Timing:** Before confirming campaign measurement requirements or implementing relevant changes.
- **Output:** KPI review, outstanding measurement issues and proposed specialist follow-up actions.
- **Next step:** Specialist review → Resolve or clarify measurement gaps → Confirm KPI readiness or consider required changes.
  
P03 checks whether proposed KPIs align with client objectives, appear on the agency-approved list and can be measured using available data. It also identifies objectives without a directly aligned, measurable KPI, highlighting gaps that could prevent meaningful campaign performance evaluation.

**Prompt chaining:** Reviewed P03 findings can inform P04 — Campaign Change & Budget Impact Reviewer when a proposed campaign or budget change requires an impact assessment. P04 also requires verified figures and applicable approval information. Not every P03 finding automatically triggers P04.

**Boundary:** P03 supports KPI and measurement-readiness checking. It does not calculate campaign performance, implement tracking, authorise KPIs or make campaign decisions.

## 3. Problem Being Solved

Digital marketing agencies must ensure that campaign KPIs reflect client objectives and can be measured using available reporting data. However, proposed KPIs may be indirectly related to an objective or depend on tracking information that is unavailable.

For example, a purchase KPI may directly measure an online-sales objective but cannot be reported if purchase-event data is missing. Discovering such problems after campaign launch can lead to reporting delays, rework and client dissatisfaction.

**Pain points addressed:**
- Repetitive checking of proposed KPIs against campaign objectives and agency definitions.
- Inconsistent assessment of direct versus supporting performance indicators.
- Missing data or tracking requirements discovered too late.
- Unclear documentation of measurement gaps and follow-up actions.

P03 addresses these challenges through a consistent KPI review that identifies alignment and data gaps, assesses measurement coverage for each objective and recommends specialist follow-up, subject to human verification.

## 4. Automation Potential
**Level: High for initial KPI checking and documentation; human review required.**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — applicable to new campaigns and changes to existing measurement plans |
| Data availability | Campaign briefs, approved KPI definitions and reporting-data inventories |
| Human judgement needed | Medium — KPI alignment and tracking feasibility require specialist validation |
| Integration possibility | Could integrate with campaign briefs, KPI reference lists and reporting metadata |
| Efficiency potential | AI-assisted preparation could reduce review time by approximately 50% |

**Human-in-the-loop role:** AI prepares the initial KPI assessment, identifies measurement gaps and structures follow-up actions. The Digital Marketing Specialist focuses on verifying findings, confirming data availability and making final decisions rather than preparing the entire review manually.

**Illustrative time saving:** If a specialist normally spends **40 minutes** reviewing and documenting a campaign's KPIs, AI-assisted preparation could potentially reduce this to **20 minutes**, including human verification. This would save approximately **20 minutes per review**, allowing more time for campaign analysis and client planning.

These figures are illustrative assumptions, not measured results. Actual savings depend on campaign complexity, input quality and verification requirements.

**Business value:** Faster KPI reviews, more consistent documentation, earlier identification of measurement gaps and more specialist time for higher-value activities.


## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect KPI alignment | Medium | Supporting metrics may be mistaken for direct evidence of campaign success | Specialist verifies whether each KPI directly or indirectly measures its objective |
| Incomplete data inventory | High | Unmeasurable KPIs may be incorrectly accepted, causing reporting failures | Verify reporting fields and tracking availability against actual systems |
| Unsupported outstanding issues | Low | Unnecessary clarification work and minor preparation delays | Check that identified issues are supported by supplied information |
| Misleading approval statements | Medium | Proposed KPIs may be mistaken for formally approved commitments | Distinguish agency-approved KPI definitions from formal client approval |
| Invented information or calculations | Medium | Incorrect reporting assumptions or unnecessary rework | Restrict outputs to supplied inputs and prohibit unsupported calculations |
| Confidentiality or privacy breaches | High | Sensitive client or campaign information could be exposed | Use approved AI tools and minimise sensitive data |

**Overall risk:** Medium, assuming reliable inputs, appropriate data controls and mandatory specialist review.

**Operational boundary:** AI cannot independently verify tracking accuracy, authorise KPI commitments, implement reporting changes or approve campaign decisions.


## 6. Version History & Audit Log
| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial RACE-based KPI review using campaign objectives, approved KPIs and available data columns | Identified missing purchase data, but misclassified CTR, generated speculative follow-ups and implied conditional approval (3.83/5) | Clearer alignment, grounding and approval boundaries were needed |
| **v1.1** | Added explicit alignment categories, objective-level measurement checking, source-grounded issues, missing-data status and approval safeguards | Correctly classified CTR and identified Objective 1's measurement gap; some repetition and unsupported role assignments remained (4.67/5) | More precise instructions improved measurement assessment, but issue consolidation and action ownership needed refinement |
| **v1.2** | Introduced evidence-based alignment definitions, consolidated issues, grounded follow-up ownership and a structured handover summary | Produced one clear measurement issue and actionable follow-up, but omitted measurable, partially aligned CTR from the handover (4.83/5) | A two-category handover can lose important KPI information |
| **v1.3** | Expanded the handover to four KPI categories and required each KPI to appear once | Correctly retained ROAS, CTR and Purchases in the handover, resolving the v1.2 information-loss issue (5.00/5) | Explicit handover categories preserve KPI measurement and alignment status for specialist review |


### v1.0 — Initial Draft
**Date:** 24 November 2026
**Purpose:** Establish a reusable prompt for checking whether proposed campaign KPIs align with client objectives and available reporting data.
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

**Test:** GlowCo Skincare — Campaign KPI Review.

**Observed result:** The prompt correctly identified all three approved KPIs and flagged missing `purchase_count` data. However, it classified CTR as fully aligned despite describing an engagement metric, introduced unsupported clarification tasks and repeated findings. **"Conditionally approved for measurement"** also implied authority beyond its scope.

**Lesson learned:** Clearer alignment classifications, evidence-based findings and approval boundaries were needed.


### v1.1 — Alignment and Measurement Readiness Refinement
**Date:** 24 November 2026

**Reason for revision:** The v1.0 output misclassified CTR, generated unsupported clarification tasks and implied approval authority. The prompt also lacked client and campaign identifiers, limiting traceability across multiple campaign reviews.

**Changes from v1.0:** Added client and campaign identifiers, explicit KPI alignment categories, objective-level measurement coverage, a standard missing-data status, stronger grounding rules, approval safeguards and concise issue reporting.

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

Tone:
Professional, clear and evidence-based.

Campaign Information:
Client Name: [CLIENT_NAME]
Campaign Name: [CAMPAIGN_NAME]
Objectives: [CAMPAIGN_OBJECTIVES]
Proposed KPIs: [PROPOSED_KPIS]

Agency Reference Information:
Approved KPIs: [APPROVED_KPIS]
Available Data Columns: [DATA_COLUMNS]
```

**Test:** GlowCo Skincare — Online Sales Campaign, using the same KPI definitions, objectives and available columns as v1.0.
**Observed result:** The prompt correctly classified Purchases and ROAS as Aligned and CTR as Partially aligned. It identified missing `purchase_count` data and explicitly recognised that Objective 1 lacked a directly aligned, measurable KPI. Unsupported clarification tasks and approval language were removed. However, related findings were repeated, and follow-up actions introduced specialist roles not supplied in the inputs.
**Lesson learned:** Objective-level checks and stronger grounding improved measurement-readiness assessment. Further refinement could consolidate related issues and avoid unsupported role assignments.


### v1.2 — Issue Consolidation and Handover Refinement

**Date:** 24 November 2026

**Reason for revision:** The v1.1 output repeated related measurement findings and assigned follow-up actions to specialist roles not supplied in the inputs. A clearer handover was also needed to support specialist-reviewed use of P03 findings in WF02.

**Changes from v1.1:** Strengthened evidence-based alignment definitions, consolidated related issues, restricted follow-up ownership to supplied roles, added a structured handover summary and introduced a 400-word limit excluding tables.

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

Tone:
Professional, clear and evidence-based.

Campaign Information:
Objectives: [CAMPAIGN_OBJECTIVES]
Proposed KPIs: [PROPOSED_KPIS]

Agency Reference Information:
Approved KPIs: [APPROVED_KPIS]
Available Data Columns: [DATA_COLUMNS]
```

**Test:** GlowCo Skincare — Online Sales Campaign, using the same objectives, proposed KPIs, approved definitions and available data as previous versions.

**Observed result:** The prompt correctly classified all three KPIs and identified that Objective 1 lacked a directly aligned, measurable KPI. It consolidated the missing purchase-data problem into one outstanding issue and generated a single actionable follow-up without inventing specialist roles. However, the two-category handover included ROAS and Purchases but omitted CTR, which was measurable yet only partially aligned. A minor redundant heading also remained.

**Lesson learned:** More precise issue grouping and ownership instructions improved usability, but the handover structure needs a separate category for measurable supporting indicators to avoid information loss.

**Planned refinement:** Expand the handover into four categories in v1.3 to preserve all KPI classifications, including measurable supporting and misaligned indicators.

### v1.3 — Final Handover Refinement

**Date:** 24 November 2026

**Reason for revision:** The v1.2 handover omitted CTR because it did not accommodate measurable, partially aligned KPIs.

**Changes from v1.2:** Expanded the handover into four categories covering measurable aligned, partially aligned, misaligned and unmeasurable KPIs, with each KPI listed once.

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

Tone:
Professional, clear and evidence-based.

Campaign Information:
Objectives: [CAMPAIGN_OBJECTIVES]
Proposed KPIs: [PROPOSED_KPIS]
Agency Reference Information:
Approved KPIs: [APPROVED_KPIS]
Available Data Columns: [DATA_COLUMNS]
```

**Test:** GlowCo Skincare — Online Sales Campaign, using the same campaign inputs as previous versions.

**Observed result:** The output correctly classified all three KPIs, identified Objective 1's measurement gap and provided one actionable follow-up. The handover retained ROAS as aligned, CTR as partially aligned and Purchases as unmeasurable. Minor repetition remained, but no material errors were identified.

**Lesson learned:** Explicit handover categories improved information completeness without requiring JSON or additional specialist interpretation.


## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Iterative prompt testing using the same synthetic campaign information and consistent evaluation criteria. Each version was tested separately, with outputs compared against the supplied KPI definitions and data availability.

**Platform:** ChatGPT  
**Scenario:** WF02 — GlowCo Skincare KPI Review  
**Inputs:** [P03 Campaign KPI Test Data](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/test-data/WF02-campaign-planning/kpi-alignment-data.md)

Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Client/objective accuracy | Correctly represents supplied campaign objectives, KPIs and targets |
| Approved KPI checking | Correctly identifies membership in the agency-approved KPI list |
| Measurement readiness | Identifies available and missing data required for each KPI |
| Alignment assessment | Distinguishes direct, indirect and unsuitable KPI relationships |
| Outstanding issue accuracy | Identifies genuine gaps without unsupported assumptions |
| Actionability and usability | Provides practical, concise findings requiring minimal specialist editing |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. For usability, 5 means little or no correction is needed. The overall score is the average of the six criteria.


### 7.2 Test Results & Version Comparison

| Criterion | v1.0 (/5) | v1.1 (/5) | v1.2 (/5) | v1.3 (/5) |
|---|---:|---:|---:|---:|
| Client/objective accuracy | 5 | 5 | 5 | 5 |
| Approved KPI checking | 5 | 5 | 5 | 5 |
| Measurement readiness | 4 | 5 | 5 | 5 |
| Alignment assessment | 3 | 5 | 5 | 5 |
| Outstanding issue accuracy | 2 | 4 | 5 | 5 |
| Actionability and usability | 4 | 4 | 4 | 5 |
| **Overall average (/5)** | **3.83** | **4.67** | **4.83** | **5.00** |

**v1.0 findings:** Identified approved KPIs and missing purchase data, but misclassified CTR, generated unsupported follow-ups and implied approval authority.

**v1.1 findings:** Improved KPI classification and objective-level measurement checking, but repeated related findings and introduced unsupported specialist roles.

**v1.2 findings:** Consolidated measurement issues and improved follow-up accountability, but omitted measurable, partially aligned CTR from the handover.

**v1.3 findings:** Correctly classified all three KPIs, identified Objective 1's measurement gap and preserved all proposed KPIs in the four-category handover. Minor repetition remained.

**Overall finding:** P03 improved from **3.83/5 to 5.00/5** on the GlowCo baseline through clearer classification, grounded issue reporting and complete handover information. The final score reflects this scenario only; off-list, misaligned and incomplete-input cases remain unvalidated.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P03/v1.0-output.md)
- [v1.1 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P03/v1.1-output.md)
- [v1.2 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P03/v1.2-output.md)
- [v1.3 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P03/v1.3-output.md)

## Related Prompts & Navigation
- **Next:** [P04 — Campaign Change & Budget Impact Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/02-campaign-planning/P04-budget-impact-planner.md)
- **Workflow:** [WF02 — Campaign Planning & Changes](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF02-campaign-planning.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
