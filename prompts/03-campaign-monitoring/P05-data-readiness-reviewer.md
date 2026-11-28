# P05 — Campaign Data Quality & Readiness Reviewer

**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Step:** 1 of 3 | **User:** Marketing Analyst  
**Current version:** v1.3 | **Status:** Final — baseline and additional tests completed  
**Updated:** 28 November 2026

## 1. Prompt Text (Current Version: v1.3)
**Prompting strategies:** RACE-inspired structure, role framing, task decomposition, readiness classification, grounding constraints, focused follow-up and structured handover.

**Design rationale:** Role framing and structured output patterns support reusable, task-specific responses (White et al., 2023). P05 uses explicit readiness categories and evidence constraints to distinguish reliable, unreliable and unverified metrics before performance interpretation.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with relevant campaign information and prepared validation results.

```text
Role:
You are a Campaign Data Quality Assistant at an Australian digital marketing agency.

Action:
Review the data-validation findings for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Identify which campaign metrics are ready for performance analysis and which require further verification or correction.

Context:
Use the supplied reporting requirements, validation results and known data limitations. Data validation and KPI calculations have already been performed using external tools.

Expected Output:
1. Data Readiness Review
- Provide a table showing each metric, its readiness status (Ready, Not Ready or Unverified) and a brief explanation.
2. Outstanding Data Issues
- Summarise unresolved issues, affected metrics and reporting implications without repeating the readiness classifications.
3. Recommended Follow-Up
- Suggest practical actions only for unresolved issues, including necessary revalidation.
4. Overall Assessment
- Briefly state overall readiness, which metrics can proceed to performance analysis and which must be withheld, without repeating detailed explanations.

Constraints:
- Use only supplied information; do not invent data, validation findings or approval requirements.
- Do not calculate KPIs or interpret campaign performance.
- Do not assume missing validation information means the data is ready.
- Keep the response concise and practical.

Tone: Professional, clear and evidence-based.

Campaign Information:
Reporting Scope: [REPORTING_SCOPE]
Required Metrics: [REQUIRED_METRICS]

Data Quality Reference:
Validation Results: [VALIDATION_RESULTS]
Known Data Limitations: [DATA_LIMITATIONS]
```
### Placeholders & Input Requirements

| Placeholder | Input | Source | Required |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Campaign records | Yes |
| `[CAMPAIGN_NAME]` | Campaign name or identifier | Campaign records | Yes |
| `[REPORTING_SCOPE]` | Reporting period, platforms and analysis scope | Campaign reporting brief | Yes |
| `[REQUIRED_METRICS]` | Metrics required for performance review | Approved reporting requirements | Yes |
| `[VALIDATION_RESULTS]` | Prepared validation results, including passed, failed or unavailable checks | External validation tools or Marketing Analyst | Yes — enter `None` if unavailable |
| `[DATA_LIMITATIONS]` | Known tracking, completeness or reporting restrictions | Data-quality register or analyst notes | Enter `None` if no known limitations |

**Input guidance:** Supply externally prepared validation findings and required metrics. Missing validation evidence must be treated as unverified rather than assumed reliable.

## 2. Intended Workflow or Task

**Trigger:** Scheduled campaign review or identification of a reporting-data issue.  
**User:** Marketing Analyst.  
**Output:** Metric-readiness assessment, outstanding issues, follow-up actions and structured handover.

P05 reviews externally prepared validation findings before performance interpretation. The Marketing Analyst confirms readiness, allowing verified metrics to proceed to [P06 — Campaign Performance & Anomaly Interpreter](P06-performance-interpreter.md). Significant unresolved issues may inform [P07 — Campaign Issue Response & Escalation Planner](P07-issue-escalation-planner.md).

**Workflow boundary:** Raw-data validation, KPI calculations, formal readiness confirmation and performance interpretation remain outside its scope.

## 3. Problem Being Solved

Marketing Analysts manually review validation findings, identify affected metrics and document reporting restrictions. Missing data, tracking errors and cross-client contamination can undermine reporting reliability and lead to inappropriate campaign decisions.

For an illustrative agency conducting 12 campaign reviews weekly, at 20 minutes per review over 52 weeks, these activities represent approximately **208 hours of annual workload**.

**Pain points addressed:**

- Repetitive review and documentation of validation findings.
- Inconsistent identification of affected and unaffected metrics.
- Missing validation evidence overlooked before analysis.
- Unreliable data entering performance reports.
- Unclear corrective actions and revalidation requirements.

P05 standardises readiness assessment, supporting reliable performance interpretation and stronger reporting integrity.


## 4. Automation Potential

**Level: High** — Readiness assessment involves recurring evidence comparison, classification and documentation supported by prepared validation findings. Technical validation and final readiness decisions remain under analyst control.

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring campaign data-readiness reviews |
| Data availability | Validation registers, reporting requirements and analyst notes |
| AI-supported activities | Readiness classification, issue identification and follow-up preparation |
| Human judgement | Verification of evidence, affected metrics and readiness classifications |
| Integration potential | Data-validation reports and campaign monitoring systems |
| Estimated time saving | 50% — from 20 to 10 minutes per review, including human verification |

**Human-in-the-loop role:** The Marketing Analyst verifies classifications against original validation records and confirms which metrics can proceed to performance interpretation.

**Scaling potential:** At 624 reviews annually, estimated preparation decreases from 208 to 104 hours, potentially saving **104 hours annually**, equivalent to **AUD $5,200 in labour capacity** at $50 per hour.

**Business value:** Improved reporting integrity, consistent readiness assessments and reduced rework. Additional testing demonstrated correct withholding of a contaminated AUD $73,608 spend figure while preserving independently validated metrics.

**Success measures:** Review time, readiness classification accuracy, unreliable metrics released for analysis and reporting rework.

*Estimates include input preparation and human verification but exclude external data validation and KPI calculations. Actual benefits require operational pilot validation.*
## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect readiness classification | High | Unreliable performance interpretation | Verify classifications against original validation records |
| Missing validation evidence | High | Unverified metrics treated as reliable | Withhold affected metrics pending validation |
| Cross-client data contamination | High | Incorrect reporting and confidentiality breaches | Verify client identifiers, isolate and revalidate affected records |
| Misinterpretation of validation scope | Medium | Valid metrics excluded or unreliable metrics retained | Distinguish affected and independently validated metrics |
| Hallucinated causes or corrective actions | Medium | Unnecessary investigation or corrective work | Restrict findings to supplied evidence |
| Automation bias | Medium | Excessive reliance on AI classifications | Require independent analyst verification |
| Privacy and data security | High | Exposure of confidential client information | Minimise sensitive inputs, restrict access and use approved AI tools |

**Overall risk rating: Medium** — subject to reliable validation inputs, approved data-handling controls and mandatory analyst verification.

**Operational boundary:** AI reviews prepared validation findings; it does not independently validate datasets, certify KPI accuracy or authorise metrics for analysis.


## 6. Version History & Audit Log

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired readiness review | Accurate classifications; repetitive findings and actions | Consolidate related issues |
| v1.1 | Simplified issue reporting and follow-ups | Reduced repetition; limited revalidation detail | Balance conciseness with practicality |
| v1.2 | Added reporting implications, revalidation and overall assessment | Improved actionability; unnecessary actions and unsupported approval wording remained | Focus actions on unresolved issues |
| **v1.3 (Final)** | Refined follow-ups, grounding and handover | Accurate classifications, focused actions and concise handover | Explicit constraints improve operational usability |



### v1.0 — Initial Draft

**Date:** 24 November 2026  
**Initial design:** RACE-inspired structure for reviewing prepared validation findings, classifying metric readiness and recommending follow-up actions.

**Complete prompt:**


```text
Role:
You are a Campaign Data Quality Assistant at an Australian digital marketing agency.

Action:
Review the data-validation findings for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Identify which campaign metrics are ready for performance analysis and which require further verification or correction.

Context:
Use the supplied reporting requirements, validation results and known data limitations. Data validation and KPI calculations have already been performed using external tools.

Expected Output:
1. Data Readiness Review
- Provide a table showing each metric, its readiness status (Ready, Not Ready or Unverified) and a brief explanation.
2. Outstanding Data Issues
- Identify data-quality problems, missing information and affected metrics.
3. Recommended Follow-Up
- Suggest practical next steps for the Marketing Analyst.

Constraints:
- Use only supplied information; do not invent data or validation findings.
- Do not calculate KPIs or interpret campaign performance.
- Do not assume missing validation information means the data is ready.
- Keep the response concise and practical.

Tone: Professional, clear and evidence-based.

Campaign Information:
Reporting Scope: [REPORTING_SCOPE]
Required Metrics: [REQUIRED_METRICS]

Data Quality Reference:
Validation Results: [VALIDATION_RESULTS]
Known Data Limitations: [DATA_LIMITATIONS]
```
**Observed result:** Correctly classified Ad Spend and Clicks as Ready, Purchases as Not Ready and ROAS as Unverified. However, repeated findings, five overlapping follow-up actions for two underlying issues and an unrequested overall assessment reduced usability.

**Recorded output:** [v1.0 ChatGPT Output](../../evaluations/P05/v1.0-output.md).


### v1.1 — Issue Consolidation Refinement

**Date:** 24 November 2026  
**Changes from v1.0:** Required consolidated issue reporting, one follow-up per unresolved issue and a three-section output structure.

**Complete prompt:**


```text
Role:
You are a Campaign Data Quality Assistant at an Australian digital marketing agency.

Action:
Review the data-validation findings for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Identify which campaign metrics are ready for performance analysis and which require further verification or correction.

Context:
Use the supplied reporting requirements, validation results and known data limitations. Data validation and KPI calculations have already been performed using external tools.


Expected Output:
1. Data Readiness Review
- Summarise each metric's readiness (Ready, Not Ready or Unverified) in a table with brief explanations.
2. Outstanding Data Issues
- List unresolved issues and affected metrics without repeating information.
3. Recommended Follow-Up
- Suggest one practical follow-up per issue.

Constraints:
- Use only supplied information; do not invent data or validation findings.
- Do not calculate KPIs or interpret campaign performance.
- Do not assume missing validation information means the data is ready.
- Use only the three requested sections; avoid duplicate findings and unnecessary actions.

Tone: Professional, clear and evidence-based.

Campaign Information:
Reporting Scope: [REPORTING_SCOPE]
Required Metrics: [REQUIRED_METRICS]

Data Quality Reference:
Validation Results: [VALIDATION_RESULTS]
Known Data Limitations: [DATA_LIMITATIONS]
```
**Observed result:** Correctly classified all four metrics and consolidated two unresolved issues into two follow-up actions. However, practical revalidation guidance and expected outcomes were less detailed.

**Recorded output:** [v1.1 ChatGPT Output](../../evaluations/P05/v1.1-output.md).

### v1.2 — Practical Readiness Review Refinement

**Date:** 24 November 2026  
**Changes from v1.1:** Added reporting implications, necessary revalidation actions and an Overall Assessment to support downstream handover.

**Complete prompt:** 
```text
Role:
You are a Campaign Data Quality Assistant at an Australian digital marketing agency.

Action:
Review the data-validation findings for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Identify which campaign metrics are ready for performance analysis and which require further verification or correction.

Context:
Use the supplied reporting requirements, validation results and known data limitations. Data validation and KPI calculations have already been performed using external tools.

Expected Output:
1. Data Readiness Review
- Provide a table showing each metric, its readiness status (Ready, Not Ready or Unverified) and a brief explanation.
2. Outstanding Data Issues
- Summarise unresolved issues, affected metrics and their implications for reporting.
3. Recommended Follow-Up
- Suggest practical actions to resolve each issue, including any necessary revalidation.
4. Overall Assessment
- Summarise which metrics can proceed to performance analysis and which must be withheld pending verification.

Constraints:
- Use only supplied information; do not invent data or validation findings.
- Do not calculate KPIs or interpret campaign performance.
- Do not assume missing validation information means the data is ready.
- Keep the response concise and practical.

Tone: Professional, clear and evidence-based.

Campaign Information:
Reporting Scope: [REPORTING_SCOPE]
Required Metrics: [REQUIRED_METRICS]

Data Quality Reference:
Validation Results: [VALIDATION_RESULTS]
Known Data Limitations: [DATA_LIMITATIONS]
```

**Observed result:** Correctly classified all four metrics and identified two unresolved issues with relevant revalidation actions. However, repeated findings, unnecessary actions for Ready metrics and unsupported approval wording reduced usability.

**Recorded output:** [v1.2 ChatGPT Output](../../evaluations/P05/v1.2-output.md).


### v1.3 — Focused Readiness & Handover Refinement

**Date:** 25 November 2026  
**Changes from v1.2:** Restricted follow-ups to unresolved issues, reduced repetition, strengthened grounding constraints and shortened the Overall Assessment.

**Complete prompt:**
```text
Role:
You are a Campaign Data Quality Assistant at an Australian digital marketing agency.

Action:
Review the data-validation findings for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Identify which campaign metrics are ready for performance analysis and which require further verification or correction.

Context:
Use the supplied reporting requirements, validation results and known data limitations. Data validation and KPI calculations have already been performed using external tools.

Expected Output:
1. Data Readiness Review
- Provide a table showing each metric, its readiness status (Ready, Not Ready or Unverified) and a brief explanation.
2. Outstanding Data Issues
- Summarise unresolved issues, affected metrics and reporting implications without repeating the readiness classifications.
3. Recommended Follow-Up
- Suggest practical actions only for unresolved issues, including necessary revalidation.
4. Overall Assessment
- Briefly state overall readiness, which metrics can proceed to performance analysis and which must be withheld, without repeating detailed explanations.

Constraints:
- Use only supplied information; do not invent data, validation findings or approval requirements.
- Do not calculate KPIs or interpret campaign performance.
- Do not assume missing validation information means the data is ready.
- Keep the response concise and practical.

Tone: Professional, clear and evidence-based.

Campaign Information:
Reporting Scope: [REPORTING_SCOPE]
Required Metrics: [REQUIRED_METRICS]

Data Quality Reference:
Validation Results: [VALIDATION_RESULTS]
Known Data Limitations: [DATA_LIMITATIONS]
```

**Observed result:** Correctly classified all four metrics, identified two distinct unresolved issues and provided focused investigation and revalidation actions. The handover clearly distinguished metrics suitable for analysis from those requiring further verification, without unnecessary actions or unsupported approval statements.

**Recorded output:** [v1.3 ChatGPT Output](../../evaluations/P05/v1.3-output.md).

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Comparative testing using identical synthetic validation findings and six consistent evaluation criteria across v1.0–v1.3. Additional validation assessed cross-client contamination.  
**Platform:** ChatGPT  
**Baseline scenario:** WF03 — GlowCo Skincare Campaign Data Readiness Review

| Criterion | Evaluation Focus |
|---|---|
| Campaign and reporting accuracy | Correct campaign details and reporting scope |
| Validation evidence accuracy | Accurate interpretation of supplied validation findings |
| Readiness classification | Correct Ready, Not Ready and Unverified classifications |
| Issue identification | Genuine data-quality issues and affected metrics |
| Risk and boundary handling | No unsupported readiness or performance conclusions |
| Actionability and usability | Concise findings and practical follow-ups |

**Scoring:** 1 = Poor; 2 = Fair; 3 = Satisfactory; 4 = Good; 5 = Excellent. Overall scores represent the mean of all six criteria.

### 7.2 Test Results & Version Comparison

| Criterion | v1.0 | v1.1 | v1.2 | v1.3 |
|---|---:|---:|---:|---:|
| Campaign and reporting accuracy | 5 | 5 | 5 | 5 |
| Validation evidence accuracy | 5 | 5 | 5 | 5 |
| Readiness classification | 5 | 5 | 5 | 5 |
| Issue identification | 4 | 5 | 5 | 5 |
| Risk and boundary handling | 5 | 5 | 5 | 5 |
| Actionability and usability | 3 | 3 | 4 | 5 |
| **Overall average (/5)** | **4.50** | **4.67** | **4.83** | **5.00** |

**Key findings:**

- **Classification accuracy:** Readiness and validation evidence accuracy remained at 5/5.
- **Issue identification:** Consolidated reporting improved issue identification from 4 to 5/5.
- **Actionability:** Focused follow-ups and concise handover improved usability from 3 to 5/5.

**Recorded outputs:** [P05 Evaluation Evidence](../../evaluations/P05/).

### 7.3 Additional Validation Tests

P05 v1.3 was tested against an additional synthetic scenario to assess data integrity and reporting safeguards.

| Test | Input Variation | Result |
|---|---|---|
| T02 | Cross-client data contamination | Pass — withheld contaminated Ad Spend while preserving independently validated Clicks |

**Overall finding:** P05 withheld the unreliable AUD $73,608 spend figure without inventing a corrected value and identified the required revalidation actions.

**Final version selection:** v1.3 achieved the highest baseline score (5.00/5) and passed the additional validation test.

**Evidence:** [Additional Test Outputs](../../evaluations/P05/v1.3-additional-tests-output.md).

## Related Prompts & Navigation

- **Previous prompt:** [P04 — Campaign Change & Budget Impact Reviewer](../02-campaign-planning/P04-budget-impact-planner.md)
- **Next prompt:** [P06 — Campaign Performance & Anomaly Interpreter](P06-performance-interpreter.md)
- **Conditional escalation:** [P07 — Campaign Issue Response & Escalation Planner](P07-issue-escalation-planner.md)
- **Workflow:** [WF03 — Campaign Monitoring & Issue Response](../../workflows/WF03-campaign-monitoring.md)
- **Audit log:** [Prompt Index & Audit Log](../README.md)
- **Library:** [Repository Overview](../../README.md)
- **Main report:** [Main Assessment Report](../../main-report-prompt-library.md)
