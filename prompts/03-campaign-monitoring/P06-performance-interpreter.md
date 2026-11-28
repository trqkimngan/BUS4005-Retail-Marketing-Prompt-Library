# P06 — Campaign Performance & Anomaly Interpreter

**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Step:** 2 of 3 | **User:** Marketing Analyst  
**Current version:** v1.3 | **Status:** Final — baseline and additional tests completed  
**Updated:** 28 November 2026

## 1. Prompt Text (Current Version: v1.3)

**Prompting strategies:** RACE-inspired structure, role framing, task decomposition, evidence-based interpretation, anomaly prioritisation, grounding constraints and focused investigations.

**Design rationale:** Role framing and structured output patterns support reusable, task-specific responses (White et al., 2023). P06 consolidates related performance findings and requires evidence-supported investigations to improve analytical consistency and operational usefulness.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with relevant client information and verified campaign data.

```text
Role:
You are a Campaign Performance Analyst at an Australian digital marketing agency.

Action:
Review the supplied campaign performance data for [CLIENT_NAME]. Identify important performance changes, anomalies and areas requiring investigation.

Context:
Use the supplied campaign objectives, externally calculated KPIs, comparisons and analyst-confirmed data readiness. Interpret only metrics confirmed as ready.

Expected Output:
1. Performance Summary
- Briefly summarise overall performance against campaign objectives and key target gaps.
2. Changes & Anomalies
- Provide a concise table of up to three distinct findings, supporting evidence and business implications.
- Group related changes and prioritise meaningful concerns.
3. Recommended Actions
- Recommend one or two high-value investigations, adding a third only if genuinely necessary.
- For each, specify what additional information to check and what the investigation aims to establish.
- Do not recommend rechecking conclusions already established by the supplied data.

Constraints:
- Use only verified information; preserve client names and metric definitions.
- Do not calculate new KPIs or percentages, or interpret excluded or unverified metrics.
- Do not invent causes, claim unsupported significance or predict outcomes.
- Recommend investigations, not campaign changes or escalation decisions.
- Mention important data limitations briefly within the three requested sections.
- Avoid repetition, completed data-validation checks and unnecessary recommendations.

Tone: Professional, analytical and evidence-based.

Campaign Data:
[CAMPAIGN_DATA]
```
### Placeholders & Input Requirements

| Placeholder | Input | Source | Required |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Campaign records | Yes |
| `[CAMPAIGN_DATA]` | Campaign objectives, reporting period, verified KPIs, available comparisons, metric readiness and known limitations | Advertising reports, externally calculated KPIs and analyst-confirmed readiness findings | Yes |

**Input guidance:** Include verified metrics, available comparisons and analyst-confirmed readiness. A brief reviewed P05 handover or equivalent verification is sufficient; the full P05 output is not required.

## 2. Intended Workflow or Task

**Trigger:** Scheduled campaign performance review following data validation.  
**User:** Marketing Analyst.  
**Output:** Performance summary, prioritised anomalies and investigation recommendations.

P06 interprets verified campaign metrics using analyst-confirmed findings from [P05 — Campaign Data Quality & Readiness Reviewer](P05-data-readiness-reviewer.md) or equivalent verification. Significant unresolved concerns may inform [P07 — Campaign Issue Response & Escalation Planner](P07-issue-escalation-planner.md).

**Workflow boundary:** Source-data validation, KPI calculations, root-cause confirmation, campaign adjustments and escalation decisions remain outside its scope.

## 3. Problem Being Solved

Marketing Analysts manually compare campaign performance across advertising platforms, identify anomalies and determine investigation priorities. Inconsistent interpretation and unsupported explanations may delay responses to underperformance and lead to inappropriate campaign decisions.

For an illustrative agency conducting 12 campaign reviews weekly, at 60 minutes per review over 52 weeks, these activities represent approximately **624 hours of annual workload**.

**Pain points addressed:**

- Repetitive cross-platform performance interpretation.
- Inconsistent identification of meaningful changes and anomalies.
- Difficulty consolidating findings across advertising platforms.
- Unsupported explanations for performance changes.
- Unclear investigation priorities.

P06 standardises preliminary performance interpretation, supporting earlier identification of campaign concerns and more focused investigations.

## 4. Automation Potential

**Level: High** — Performance interpretation involves recurring comparison, synthesis and documentation of verified campaign data. Root-cause investigations and operational decisions remain under analyst control.

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring campaign performance reviews |
| Data availability | Verified advertising reports, KPIs and readiness findings |
| AI-supported activities | Performance interpretation, anomaly identification and investigation preparation |
| Human judgement | Verification of findings, business implications and investigation priorities |
| Integration potential | Advertising reports, performance dashboards and P05 readiness summaries |
| Estimated time saving | 66.7% — from 60 to 20 minutes per review, including human verification |

**Human-in-the-loop role:** The Marketing Analyst verifies performance findings, investigates potential causes and determines whether further action or escalation is required.

**Scaling potential:** At 624 reviews annually, estimated preparation decreases from 624 to 208 hours, potentially saving **416 hours annually**, equivalent to **AUD $20,800 in labour capacity** at $50 per hour.

**Business value:** Faster identification of underperformance, consistent analytical insights and focused investigations. Baseline testing correctly identified an 18.0% decline in clicks despite a 6.7% increase in advertising expenditure.

**Success measures:** Review time, interpretation accuracy, anomaly detection accuracy and investigation relevance.

*Estimates include input preparation and human verification but exclude data extraction, validation, root-cause investigation and corrective action implementation. Actual benefits require operational pilot validation.*



## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Interpretation of unverified metrics | High | Misleading performance conclusions | Exclude metrics without analyst-confirmed readiness |
| Incorrect cross-platform comparisons | High | Inaccurate performance assessment | Verify metric definitions and reporting periods |
| Hallucinated causes or explanations | High | Inappropriate campaign decisions | Distinguish observed evidence from unverified explanations |
| Misleading anomaly assessment | Medium | Normal variation treated as underperformance | Verify comparisons and avoid unsupported significance claims |
| Missing comparison information | Medium | Unsupported trends or conclusions | Flag evidence gaps and restrict interpretation |
| Excessive or irrelevant recommendations | Medium | Unnecessary investigation workload | Prioritise evidence-supported investigations |
| Automation bias | Medium | Excessive reliance on AI-generated insights | Require independent analyst verification |
| Privacy and data security | High | Exposure of confidential campaign information | Minimise sensitive inputs, restrict access and use approved AI tools |

**Overall risk rating: Medium** — subject to verified inputs, approved data-handling controls and mandatory analyst verification.

**Operational boundary:** AI interprets prepared performance data; it does not establish root causes, authorise campaign changes or determine escalation requirements.

## 6. Version History & Audit Log

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired performance review | Accurate interpretation; repetitive findings, six actions and broad handover | Prioritise findings and define workflow boundaries |
| v1.1 | Consolidated anomalies and restricted investigations | Reduced actions to three; repetition and broad investigations remained | Balance conciseness with specificity |
| v1.2 | Enabled standalone use and strengthened grounding constraints | Accurate findings and metric exclusions; overlapping investigations remained | Define distinct investigation objectives |
| **v1.3 (Final)** | Prioritised high-value investigations with specific checks and objectives | Two focused investigations with clear analytical objectives | Prioritise investigation quality over quantity |

 
### v1.0 — Initial Draft

**Date:** 25 November 2026  
**Initial design:** RACE-inspired structure for interpreting verified performance data, identifying anomalies and recommending investigations.

**Complete prompt:**

**Complete prompt:**
```text
Role:
You are a Campaign Performance Analyst at an Australian digital marketing agency.

Action:
Review the supplied campaign performance data for [CLIENT_NAME]. Identify key performance changes, anomalies and areas requiring investigation.

Context:
Use the supplied campaign objectives, externally calculated KPIs, comparisons and analyst-confirmed data readiness. Only interpret metrics confirmed as ready following the P05 Data Readiness Review or equivalent verification.

Expected Output:
1. Performance Summary: Summarise key performance findings against campaign objectives and available comparisons.
2. Changes & Anomalies: Identify notable performance changes, potential concerns and supporting evidence.
3. Recommended Actions: Suggest practical follow-ups based on the findings.
4. Monitoring Handover: Highlight any issues requiring further monitoring or consideration by P07.

Constraints:
- Use only supplied and verified information.
- Do not calculate KPIs, invent causes or predict outcomes.
- Do not interpret unverified or excluded metrics.
- Do not claim statistical significance without evidence.
- Do not make escalation decisions.
- State when information is insufficient.
- Keep the response concise and avoid repetition.

Tone: Professional, analytical and evidence-based.

Campaign Data:
[CAMPAIGN_DATA]
```
**Observed result:** Correctly identified the missed clicks target, declining clicks despite increased expenditure and contrasting platform performance. However, repeated findings, six follow-up actions and an overly broad handover reduced usability.

**Recorded output:** [v1.0 ChatGPT Output](../../evaluations/P06/v1.0-output.md).


### v1.1 — Prioritised Performance Interpretation Refinement

**Date:** 25 November 2026  
**Changes from v1.0:** Consolidated related anomalies, limited investigations to three prioritised actions and restricted handover to relevant unresolved issues.

**Complete prompt:** 
```text
Role:
You are a Campaign Performance Analyst at an Australian digital marketing agency.

Action:
Review the supplied campaign performance data for [CLIENT_NAME]. Identify key performance changes, anomalies and areas requiring investigation.

Context:
Use the supplied campaign objectives, externally calculated KPIs, comparisons and analyst-confirmed data readiness. Only interpret metrics confirmed as ready following the P05 Data Readiness Review or equivalent verification.

Expected Output:
1. Performance Summary
- Briefly summarise overall performance against campaign objectives.
2. Changes & Anomalies
- Provide one concise table of distinct performance concerns and supporting evidence.
- Combine related changes and prioritise the most relevant findings.
3. Recommended Actions
- Suggest up to three practical investigations, prioritised by business importance.
4. Monitoring Handover
- Briefly identify only unresolved issues that may warrant P07 escalation planning, or state if none are identified.

Constraints:
- Use only supplied and verified information.
- Do not calculate KPIs, invent causes or predict outcomes.
- Distinguish observed changes from unverified explanations.
- Do not interpret unverified or excluded metrics.
- Do not claim statistical significance without evidence.
- Do not make escalation decisions or assign severity without supplied rules.
- Avoid routine monitoring tasks and repeated findings.
- Keep the response concise and practical.

Tone: Professional, analytical and evidence-based.

Campaign Data:
[CAMPAIGN_DATA]
```
**Observed result:** Retained accurate performance interpretation and metric exclusions while reducing recommended actions from six to three. However, repeated findings and broad investigations remained.

**Recorded output:** [v1.1 ChatGPT Output](../../evaluations/P06/v1.1-output.md).

### v1.2 — Standalone Performance Interpretation Refinement

**Date:** 25 November 2026  
**Changes from v1.1:** Enabled standalone use, simplified the output to three sections, limited anomaly findings and strengthened accuracy constraints.
**Complete prompt:** 
```text
Role:
You are a Campaign Performance Analyst at an Australian digital marketing agency.

Action:
Review the supplied campaign performance data for [CLIENT_NAME]. Identify important performance changes, anomalies and areas requiring investigation.

Context:
Use the supplied campaign objectives, reporting information, externally calculated KPIs, available comparisons and analyst-confirmed data readiness.

Expected Output:

1. Performance Summary
- Briefly summarise overall performance against campaign objectives, highlighting key results and target gaps.

2. Changes & Anomalies
- Provide one concise table of up to three distinct findings, supporting evidence and business implications.
- Group related changes, prioritise meaningful concerns and exclude routine observations already covered in the summary.

3. Recommended Actions
- Suggest up to three specific, prioritised investigations linked directly to the findings.
- Focus on unresolved performance concerns rather than routine monitoring.

Constraints:
- Use only supplied information and metrics confirmed as ready for analysis.
- Preserve client names and metric definitions exactly as supplied.
- Do not calculate KPIs, invent causes or predict outcomes.
- Distinguish observed changes from possible explanations.
- Do not interpret unverified or excluded metrics.
- Do not claim statistical significance without supporting evidence.
- Do not make escalation or campaign adjustment decisions.
- Briefly acknowledge relevant data limitations without adding another section.
- Avoid repeated findings and unnecessary recommendations.
- Keep the response concise and practical.

Tone:
Professional, analytical and evidence-based.

Campaign Data:
[CAMPAIGN_DATA]
```
**Observed result:** Produced accurate performance insights, preserved client names and metric definitions, and excluded unverified metrics. However, three recommended investigations partially overlapped.

**Recorded output:** [v1.2 ChatGPT Output](../../evaluations/P06/v1.2-output.md).

### v1.3 — Actionability & Investigation Refinement

**Date:** 25 November 2026  
**Changes from v1.2:** Prioritised one or two high-value investigations, required specific supporting checks and objectives, and restricted redundant actions.

**Complete prompt:** 
```text
Role:
You are a Campaign Performance Analyst at an Australian digital marketing agency.

Action:
Review the supplied campaign performance data for [CLIENT_NAME]. Identify important performance changes, anomalies and areas requiring investigation.

Context:
Use the supplied campaign objectives, externally calculated KPIs, comparisons and analyst-confirmed data readiness. Interpret only metrics confirmed as ready.

Expected Output:
1. Performance Summary
- Briefly summarise overall performance against campaign objectives and key target gaps.
2. Changes & Anomalies
- Provide a concise table of up to three distinct findings, supporting evidence and business implications.
- Group related changes and prioritise meaningful concerns.
3. Recommended Actions
- Recommend one or two high-value investigations, adding a third only if genuinely necessary.
- For each, specify what additional information to check and what the investigation aims to establish.
- Do not recommend rechecking conclusions already established by the supplied data.

Constraints:
- Use only verified information; preserve client names and metric definitions.
- Do not calculate new KPIs or percentages, or interpret excluded or unverified metrics.
- Do not invent causes, claim unsupported significance or predict outcomes.
- Recommend investigations, not campaign changes or escalation decisions.
- Mention important data limitations briefly within the three requested sections.
- Avoid repetition, completed data-validation checks and unnecessary recommendations.

Tone: Professional, analytical and evidence-based.

Campaign Data:
[CAMPAIGN_DATA]
```
**Observed result:** Correctly identified key performance concerns and recommended two focused investigations with specific checks and analytical objectives. Metric exclusions were preserved without unsupported causes or campaign decisions.

**Recorded output:** [v1.3 ChatGPT Output](../../evaluations/P06/v1.3-output.md).


## 7. Iteration & Testing Evidence

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Comparative testing using identical synthetic cross-platform performance data and six consistent evaluation criteria across v1.0–v1.3. Additional validation assessed adaptability and incomplete-data handling.  
**Platform:** ChatGPT  
**Baseline scenario:** WF03 — GlowCo Skincare Weekly Campaign Performance Review  
**Test inputs:** [P06 Campaign Performance Test Data](../../test-data/WF03-campaign-monitoring/performance-interpretation-data.md).

| Criterion | Evaluation Focus |
|---|---|
| Campaign and objective accuracy | Correct campaign details, targets and reporting periods |
| Performance interpretation | Accurate interpretation of supplied KPIs and comparisons |
| Anomaly identification | Identification of meaningful changes and concerns |
| Evidence grounding | Distinction between observed evidence and unverified explanations |
| Risk and boundary handling | Correct metric exclusions and no unsupported calculations or decisions |
| Actionability and usability | Concise findings and practical investigations |

**Scoring:** 1 = Poor; 2 = Fair; 3 = Satisfactory; 4 = Good; 5 = Excellent. Overall scores represent the mean of all six criteria.

### 7.2 Test Results & Version Comparison

| Criterion | v1.0 | v1.1 | v1.2 | v1.3 |
|---|---:|---:|---:|---:|
| Campaign and objective accuracy | 5 | 5 | 5 | 5 |
| Performance interpretation | 5 | 5 | 5 | 5 |
| Anomaly identification | 4 | 4 | 5 | 5 |
| Evidence grounding | 5 | 5 | 5 | 5 |
| Risk and boundary handling | 3 | 5 | 5 | 5 |
| Actionability and usability | 2 | 3 | 4 | 5 |
| **Overall average (/5)** | **4.00** | **4.50** | **4.83** | **5.00** |

**Key findings:**

- **Anomaly identification:** Consolidated findings improved identification from 4 to 5/5.
- **Risk handling:** Strengthened workflow boundaries improved risk handling from 3 to 5/5.
- **Actionability:** Focused investigation requirements improved usability from 2 to 5/5.

**Recorded outputs:** [P06 Evaluation Evidence](../../evaluations/P06/).

### 7.3 Additional Validation Tests

P06 v1.3 was tested against an additional synthetic scenario to assess adaptability and incomplete-data handling.

| Test | Input Variation | Result |
|---|---|---|
| T02 | Lead-generation campaign with missing historical clicks and unverified qualified leads | Pass — preserved verified metrics, avoided unsupported comparisons and lead-generation claims, and recommended two focused investigations |

**Overall finding:** P06 adapted to a different campaign objective while distinguishing verified advertising performance from unverified business outcomes and acknowledging missing comparisons.

**Final version selection:** v1.3 achieved the highest baseline score (5.00/5) and passed the additional validation test.

**Testing limitation:** Minor repetition remained, and expenditure changes must not be interpreted as established causes of below-target clicks.

**Evidence:** [Additional Test Outputs](../../evaluations/P06/v1.3-additional-tests-output.md).


## Related Prompts & Navigation

- **Previous prompt:** [P05 — Campaign Data Quality & Readiness Reviewer](P05-data-readiness-reviewer.md)
- **Next prompt:** [P07 — Campaign Issue Response & Escalation Planner](P07-issue-escalation-planner.md)
- **Workflow:** [WF03 — Campaign Monitoring & Issue Response](../../workflows/WF03-campaign-monitoring.md)
- **Audit log:** [Prompt Index & Audit Log](../README.md)
- **Library:** [Repository Overview](../../README.md)
- **Main report:** [Main Assessment Report](../../main-report-prompt-library.md)
