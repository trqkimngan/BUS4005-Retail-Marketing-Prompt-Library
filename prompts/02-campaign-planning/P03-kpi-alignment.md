# P03 — Campaign KPI & Measurement Readiness Checker

**Workflow:** WF02 — Campaign Planning & Changes  
**Step:** 1 of 2 | **User:** Digital Marketing Specialist  
**Current version:** v1.0 | **Status:** Tested — refinement pending  
**Updated:** 24 November 2026

## 1. Prompt Text (Current Version: v1.0)

**Strategy:** RACE (Role–Action–Context–Expected Output), contextual grounding, reference-list checking and output constraints.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with the relevant campaign information and agency reference data.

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

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CAMPAIGN_OBJECTIVES]` | Client campaign objectives | Campaign brief or planning records | Yes |
| `[PROPOSED_KPIS]` | Proposed KPIs and available targets | Draft campaign measurement plan | Yes |
| `[APPROVED_KPIS]` | Agency-approved KPI definitions and required data fields | Agency KPI reference list | Yes |
| `[DATA_COLUMNS]` | Available reporting columns and known limitations | Reporting system or data inventory | Yes |

**Input guidance:** The agency-approved KPI list can be reused across campaigns. Campaign objectives, proposed KPIs and available reporting columns should be updated for each review. If any required information is unavailable, it should be identified for specialist clarification rather than assumed.

## 2. Intended Workflow or Task

P03 is **Step 1 of 2** in WF02 — Campaign Planning & Changes.

- **Trigger:** New campaign proposal or proposed changes to campaign objectives, KPIs or measurement arrangements.
- **Actor:** Digital Marketing Specialist (reviews and verifies the assessment).
- **Timing:** Before confirming campaign measurement requirements or implementing relevant changes.
- **Output:** KPI review, outstanding measurement issues and proposed specialist follow-up actions.
- **Next step:** Specialist review → Resolve or clarify measurement gaps → Confirm KPI readiness or consider required changes.

P03 checks whether the proposed KPIs support client objectives, appear on the agency-approved list and can be measured from available reporting data.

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

P03 addresses these challenges by producing a consistent initial KPI review, subject to Digital Marketing Specialist verification.

## 4. Automation Potential

**Level: High for initial KPI checking; human review required.**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — applicable to new campaigns and changes to existing measurement plans |
| Data availability | Campaign briefs, approved KPI definitions and reporting-data inventories |
| Human judgement needed | Medium — KPI alignment and tracking feasibility require specialist validation |
| Integration possibility | Could integrate with campaign briefs, KPI reference lists and reporting metadata |
| Estimated time saving | Potential 50% reduction (20 min manual → 5 min AI-assisted drafting + 5 min human verification) |

**Human-in-the-loop role:** The Digital Marketing Specialist checks KPI alignment, verifies data availability, confirms measurement requirements and determines which issues require follow-up.

**Scaling note:** For an illustrative agency completing **24 KPI reviews annually**, manual preparation at 20 minutes per review would require approximately **8 hours per year**. Based on an assumed reduction to 10 minutes per review, AI-assisted checking could reduce this to **4 hours**, potentially saving **4 hours annually**.

These estimates are scenario assumptions, not measured operational results. Actual savings depend on review frequency, input quality and campaign complexity.

**Business value:** Faster initial KPI checking, more consistent measurement assessments and earlier detection of reporting limitations.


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
| **v1.0** | Initial RACE-based KPI review using objectives, approved KPI definitions and available data columns | Identified missing purchase data and approved KPIs, but classified CTR as fully aligned, introduced unnecessary clarification tasks and implied conditional approval | Stronger alignment definitions, grounding and approval safeguards are needed |

### v1.0 — Initial Draft

**Date:** 24 November 2026

**Purpose:** Establish a reusable prompt for checking whether proposed campaign KPIs align with client objectives and can be supported by available reporting data.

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

**Observed result:** The prompt correctly identified all three approved KPIs and flagged missing `purchase_count` data. However, it classified CTR as fully aligned despite measuring engagement rather than purchases, introduced unsupported clarification tasks and repeated findings. The phrase **"Conditionally approved for measurement"** also implied authority beyond its scope.

**Lesson learned:** Clearer alignment classifications, evidence-based findings and approval boundaries are needed.

**Planned refinement:** Add explicit alignment categories, a standard missing-data status, stronger grounding rules and approval safeguards in v1.1.

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Iterative prompt testing using the same synthetic campaign information and consistent evaluation criteria. Each revised prompt will be tested in a fresh conversation where possible, with outputs compared against the initial v1.0 result.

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

| Criterion | v1.0 (/5) |
|---|---:|
| Client/objective accuracy | 5 |
| Approved KPI checking | 5 |
| Measurement readiness | 4 |
| Alignment assessment | 3 |
| Outstanding issue accuracy | 2 |
| Actionability and usability | 4 |
| **Overall average (/5)** | **3.83** |

**v1.0 findings:** The initial prompt identified the approved KPIs and missing purchase-tracking information. However, CTR was labelled fully aligned despite being an indirect indicator of purchases. The output also generated unnecessary confirmation tasks, repeated information and implied conditional approval without decision-making authority.

**Overall finding:** P03 v1.0 provides a useful baseline for KPI and measurement-readiness checking, but requires refinement to improve alignment accuracy, issue grounding, approval safeguards and concision.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P03/v1.0-output.md)

## Related Prompts & Navigation

- **Next:** [P04 — Campaign Change & Budget Impact Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/02-campaign-planning/P04-budget-impact-planner.md)
- **Workflow:** [WF02 — Campaign Planning & Changes](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF02-campaign-planning.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
