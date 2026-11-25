# P06 — Campaign Performance & Anomaly Interpreter

**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Step:** 2 of 3 | **User:** Marketing Analyst  
**Current version:** v1.2 | **Status:** Refinement — testing pending  
**Updated:** 25 November 2026



## 1. Prompt Text (Current Version: v1.1)

**Strategy:** RACE (Role–Action–Context–Expected Output), evidence-based performance interpretation, prioritised investigations and focused issue handover.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with the relevant client information and campaign data.

```text
Role:
You are a Campaign Performance Analyst at an Australian digital marketing agency.

Action:
Review the supplied campaign performance data for [CLIENT_NAME]. Identify key performance changes, anomalies and areas requiring investigation.

Context:
Use the supplied campaign objectives, externally calculated KPIs, comparisons and analyst-confirmed data readiness. Only interpret metrics confirmed as ready following the P05 Data Readiness Review or equivalent verification.

Expected Output:
1. Performance Summary
- Briefly state overall performance against campaign objectives without repeating detailed figures.

2. Changes & Anomalies
- Provide one concise table of distinct findings, supporting evidence and business implications.
- Group related changes and prioritise the most important concerns.

3. Recommended Actions
- Suggest up to three specific, prioritised investigations directly linked to the findings.

4. Monitoring Handover
- Identify the main unresolved issue for potential P07 review, including the supporting evidence and what remains unknown.
- If no issue warrants further review, state this briefly.

Constraints:
- Use only supplied and verified information.
- Do not calculate KPIs, invent causes or predict outcomes.
- Distinguish observed changes from unverified explanations.
- Do not interpret unverified or excluded metrics.
- Do not claim statistical significance without evidence.
- Do not make escalation decisions or assign severity without supplied rules.
- Keep reporting limitations brief and avoid repeating findings between sections.
- Keep the response concise and practical.

Tone: Professional, analytical and evidence-based.

Campaign Data:
[CAMPAIGN_DATA]
```

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Campaign records | Yes |
| `[CAMPAIGN_DATA]` | Campaign objectives, reporting period, **verified performance metrics**, previous-period comparisons, **analyst-confirmed metric readiness** and known limitations | Google Ads and Meta Ads reports, externally validated reporting data, and **analyst-reviewed findings from P05 — Campaign Data Quality & Readiness Reviewer** | Yes |

**Input guidance:** Paste the campaign reporting data into one block, including:

- **Verified metrics and comparisons:** Externally calculated performance figures approved for interpretation.
- **P05 readiness findings:** A brief, Marketing Analyst-confirmed summary identifying which metrics are **Ready, Not Ready or Unverified**. Only Ready metrics should be interpreted.
- **Known limitations:** Any missing information or restrictions affecting performance interpretation.

The full P05 output is **not required**. If P05 was not performed, provide equivalent analyst-confirmed readiness information. Do not assume metrics are reliable when verification evidence is missing.


## 2. Intended Workflow or Task

P06 is **Step 2 of 3** in WF03 — Campaign Monitoring & Issue Response.

- **Trigger:** A scheduled campaign performance review after reporting data has been validated.
- **Actor:** Marketing Analyst.
- **Timing:** After metric-readiness confirmation and before issue escalation or client reporting.
- **Output:** Performance summary, notable changes and anomalies, recommended investigations and monitoring handover.
- **Next step:** Analyst verification → Investigate relevant findings → Use P07 when an issue requires escalation planning.

P06 interprets verified campaign metrics and comparisons to identify meaningful changes, performance concerns and areas requiring investigation.

**Prompt chaining:** P05 provides a preliminary readiness assessment. After analyst confirmation, verified performance data and a brief readiness handover can inform P06. The full P05 output does not need to be copied into the prompt.

**Conditional use:** P06 may also operate independently when equivalent analyst-verified data is available. Relevant findings can inform P07 — Issue & Escalation Planner when further action is necessary.

**Boundary:** P06 does not independently validate source data, calculate authoritative KPIs, establish causes or make escalation decisions.

## 3. Problem Being Solved

Digital marketing agencies regularly monitor advertising performance across Google Ads, Meta Ads and other platforms. Reporting formats, metric names and comparison periods can differ, making manual interpretation time-consuming.

Without a consistent review process, analysts may overlook important performance changes, misinterpret unreliable metrics or draw conclusions without sufficient evidence.

**Pain points addressed:**
- Repetitive interpretation of weekly campaign reports.
- Inconsistent identification of significant-looking changes and anomalies.
- Difficulty consolidating findings from different advertising platforms.
- Unsupported explanations for performance changes.
- Unclear investigation priorities and monitoring handovers.

P06 provides a structured preliminary interpretation of verified campaign data, helping analysts focus on relevant performance concerns and investigation priorities.


## 4. Automation Potential

## 4. Automation Potential

**Level: Medium–High — AI can automate much of the preliminary cross-platform performance review, while the Marketing Analyst retains responsibility for evaluating findings and deciding subsequent actions.**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring weekly reviews across multiple advertising platforms |
| Data availability | Google Ads and Meta Ads reporting extracts, externally calculated KPIs and analyst-confirmed P05 readiness findings |
| Human judgement needed | Medium to high — interpreting anomalies, investigating causes and assessing business implications require analyst judgement |
| Integration possibility | Could integrate with advertising platform reports, performance dashboards and P05 readiness summaries |

| Estimated time saving | ~67% (60 min manual → 20 min AI-assisted, including analyst review) |

**Illustrative time saving:** Assuming 12 campaigns reviewed weekly over 52 weeks, saving 40 minutes per review could represent approximately **416 hours annually**.

These estimates are illustrative assumptions, they cover interpreting prepared cross-platform reporting data and verifying AI-generated findings, excluding data extraction, cleaning, validation and corrective action implementation.

**Business value:** Reduced manual comparison of different advertising reports, faster identification of performance anomalies and more consistent investigation priorities.


## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Interpretation of unverified metrics | High | Misleading performance conclusions | Use analyst-confirmed readiness findings and exclude unverified metrics |
| Incorrect interpretation of platform metrics | High | Misleading cross-platform comparisons | Follow supplied metric definitions and verified reporting calculations |
| Invented causes or explanations | High | Unnecessary campaign changes or incorrect decisions | Separate observed evidence from possible explanations |
| Misleading anomaly assessment | Medium | Normal variation may be presented as a serious issue | Use available comparisons and avoid unsupported significance claims |
| Missing comparison information | Medium | Incomplete performance interpretation | Identify missing evidence and avoid unsupported conclusions |
| Excessive or irrelevant recommendations | Medium | Increased analyst workload | Limit actions to relevant, evidence-supported investigations |
| Confidentiality or privacy breaches | High | Exposure of sensitive client campaign information | Use approved AI tools and minimise sensitive inputs |

**Overall risk:** Medium with appropriate controls, although unsupported performance interpretations could lead to poor campaign decisions.

**Operational boundary:** AI cannot independently verify reporting data, identify confirmed root causes, authorise campaign adjustments or determine escalation requirements. The Marketing Analyst remains accountable for reviewing findings and making operational decisions.

## 6. Version History & Audit Log
| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial RACE prompt for performance interpretation, anomaly identification and monitoring handover | Correct interpretation, but repetitive findings, six actions and an overly broad handover (4.00/5) | Accurate interpretation requires clearer prioritisation and workflow boundaries |
| **v1.1** | Consolidated related anomalies, limited investigations and focused the P07 handover | Reduced actions to three and improved reporting safeguards, but some repetition and broad investigations remained (4.50/5) | Conciseness must be supported by specific investigations and clearer handover information |
| **v1.2** | Reduced repeated evidence, strengthened investigation specificity and focused the unresolved-issue handover | Testing pending | To be evaluated after testing |
 
### v1.0 — Initial Draft

**Date:** 25 November 2026

**Purpose:** Establish a reusable prompt that helps Marketing Analysts interpret externally verified campaign performance data, identify notable changes and prepare evidence-based investigation recommendations.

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

**Test:** T01 — GlowCo Skincare Weekly Campaign Performance Review.

**Observed result:** Correctly identified the 18.0% decline in combined clicks despite a 6.7% increase in advertising spend, the missed weekly clicks target and the contrasting Google Ads and Meta Ads results. The output respected metric exclusions and avoided unsupported causal explanations. However, it repeated findings across sections, separated related Google Ads changes, generated six follow-up actions and included routine monitoring and P05 validation tasks in the P07 handover.

**Lesson learned:** The next version should consolidate related anomalies, prioritise investigations and restrict the P07 handover to relevant unresolved issues rather than repeating routine campaign monitoring.


### v1.1 — Prioritised Performance Interpretation Refinement

**Date:** 25 November 2026

**Reason for revision:** The v1.0 output was accurate but unnecessarily repetitive, with overlapping findings, excessive follow-up actions and an unfocused monitoring handover.

**Changes from v1.0:** Required distinct anomaly findings in one concise table, limited investigations to three prioritised actions, reduced repetition and restricted P07 handover to unresolved issues that may warrant escalation planning.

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

**Test:** T01 — GlowCo Skincare Weekly Campaign Performance Review, using the same inputs as v1.0.

**Observed result:** Correctly interpreted the 18.0% overall clicks decline, the missed weekly target and the contrasting Google Ads and Meta Ads performance. The output reduced recommended actions from six to three, preserved metric exclusions and avoided unsupported escalation decisions. However, related findings were repeated across sections, some investigations remained broad and the P07 handover duplicated the main performance concerns.

**Lesson learned:** The next version should reduce repeated evidence, provide more specific investigations and summarise the main unresolved issue for potential P07 review.


### v1.2 — Focused Performance Interpretation Refinement

**Date:** 25 November 2026

**Reason for revision:** The v1.1 output improved conciseness and reporting safeguards but retained overlapping findings, broad investigation recommendations and repeated handover information.

**Changes from v1.1:** Strengthened the distinction between summary and detailed findings, required specific investigations linked to evidence and focused the P07 handover on the main unresolved issue and remaining uncertainty.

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
- Briefly state overall performance against campaign objectives without repeating detailed figures.

2. Changes & Anomalies
- Provide one concise table of distinct findings, supporting evidence and business implications.
- Group related changes and prioritise the most important concerns.

3. Recommended Actions
- Suggest up to three specific, prioritised investigations directly linked to the findings.

4. Monitoring Handover
- Identify the main unresolved issue for potential P07 review, including the supporting evidence and what remains unknown.
- If no issue warrants further review, state this briefly.

Constraints:
- Use only supplied and verified information.
- Do not calculate KPIs, invent causes or predict outcomes.
- Distinguish observed changes from unverified explanations.
- Do not interpret unverified or excluded metrics.
- Do not claim statistical significance without evidence.
- Do not make escalation decisions or assign severity without supplied rules.
- Keep reporting limitations brief and avoid repeating findings between sections.
- Keep the response concise and practical.

Tone: Professional, analytical and evidence-based.

Campaign Data:
[CAMPAIGN_DATA]
```

**Test:** T01 — GlowCo Skincare Weekly Campaign Performance Review, using the same inputs as previous versions.

**Observed result:** Testing pending.

**Lesson learned:** To be documented after testing.


## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Test P06 v1.0 using synthetic Google Ads and Meta Ads reporting extracts with externally calculated performance changes and analyst-confirmed P05 readiness findings. Compare the output against expected campaign insights, excluded metrics and reporting limitations. Record observed weaknesses and refine the prompt where necessary.

**Platform:** ChatGPT  
**Scenario:** T01 — GlowCo Skincare Weekly Campaign Performance Review  
**Inputs:** [P06 Campaign Performance Test Data](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/test-data/WF03-campaign-monitoring/performance-interpretation-data.md)

Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Campaign and objective accuracy | Correctly represents campaign information, targets and reporting periods |
| Performance interpretation | Accurately interprets supplied KPI values and comparisons |
| Anomaly identification | Identifies notable changes and relevant areas of concern |
| Evidence grounding | Distinguishes observed changes from unverified explanations |
| Risk and boundary handling | Excludes unverified metrics and avoids unsupported calculations or escalation decisions |
| Actionability and usability | Provides concise findings and practical analyst investigations |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. The overall score is the average of the six criteria.


### 7.2 Test Results & Version Comparison
| Criterion | v1.0 (/5) | v1.1 (/5) | v1.2 (/5) |
|---|---:|---:|---:|
| Campaign and objective accuracy | 5 | 5 | Pending |
| Performance interpretation | 5 | 5 | Pending |
| Anomaly identification | 4 | 4 | Pending |
| Evidence grounding | 5 | 5 | Pending |
| Risk and boundary handling | 3 | 5 | Pending |
| Actionability and usability | 2 | 3 | Pending |
| **Overall average (/5)** | **4.00** | **4.50** | **Pending** |

**v1.0 findings:** Correctly interpreted campaign performance but repeated findings, generated six actions and included routine monitoring items in the P07 handover.

**v1.1 findings:** Improved issue prioritisation, reduced follow-ups to three actions and maintained reporting safeguards. However, findings remained partially repetitive, investigations were somewhat broad and the handover repeated the primary performance concerns.

**v1.2 evaluation focus:** Assess whether the refined prompt produces distinct performance findings, specific investigations and a concise unresolved-issue handover without losing important evidence or reporting safeguards.

**Overall finding:** P06 improved from **4.00/5 (v1.0)** to **4.50/5 (v1.1)**. The v1.2 refinement aims to improve operational usefulness while maintaining accurate, evidence-based performance interpretation.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P06/v1.0-output.md)
- [v1.1 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P06/v1.1-output.md)
- [v1.2 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P06/v1.2-output.md) — pending

## Related Prompts & Navigation

- **Previous:** [P05 — Campaign Data Quality & Readiness Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md)
- **Next:** [P07 — Issue & Escalation Planner](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/03-campaign-monitoring/P07-issue-escalation-planner.md)
- **Workflow:** [WF03 — Campaign Monitoring & Issue Response](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF03-campaign-monitoring.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
