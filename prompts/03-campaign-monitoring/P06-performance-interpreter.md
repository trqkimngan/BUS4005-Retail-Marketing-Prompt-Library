# P06 — Campaign Performance & Anomaly Interpreter

**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Step:** 2 of 3 | **User:** Marketing Analyst  
**Current version:** v1.0 | **Status:** Initial draft — testing pending  
**Updated:** 25 November 2026

## 1. Prompt Text (Current Version: v1.0)

**Strategy:** RACE (Role–Action–Context–Expected Output), evidence-based performance interpretation, anomaly identification and human review.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with the relevant client information and campaign data.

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
| **v1.0** | Initial RACE prompt for interpreting verified campaign performance, identifying anomalies and preparing investigation actions | Testing pending | To be documented after testing |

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

**Observed result:** Testing pending.

**Lesson learned:** To be documented after reviewing the AI output.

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

| Criterion | v1.0 (/5) |
|---|---:|
| Campaign and objective accuracy | Pending |
| Performance interpretation | Pending |
| Anomaly identification | Pending |
| Evidence grounding | Pending |
| Risk and boundary handling | Pending |
| Actionability and usability | Pending |
| **Overall average (/5)** | **Pending** |

**v1.0 findings:** To be documented after the initial test.

**Overall finding:** Initial evaluation pending. Future versions will be compared using the same baseline data and evaluation criteria.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P06/v1.0-output.md) — pending creation

## Related Prompts & Navigation

- **Previous:** [P05 — Campaign Data Quality & Readiness Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md)
- **Next:** [P07 — Issue & Escalation Planner](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/03-campaign-monitoring/P07-issue-escalation-planner.md)
- **Workflow:** [WF03 — Campaign Monitoring & Issue Response](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF03-campaign-monitoring.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
