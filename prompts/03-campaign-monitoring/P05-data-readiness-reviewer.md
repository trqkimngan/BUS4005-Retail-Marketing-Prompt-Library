# P05 — Campaign Data Quality & Readiness Reviewer

**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Step:** 1 of 3 | **User:** Marketing Analyst  
**Current version:** v1.3 | **Status:** Final — baseline and additional tests completed  
**Updated:** 25 November 2026


## 1. Prompt Text (Current Version: v1.3)

**Strategy:** RACE (Role–Action–Context–Expected Output), evidence-based readiness assessment, focused follow-up and concise reporting handover.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with the relevant campaign information and prepared validation results.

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

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Campaign records | Yes |
| `[CAMPAIGN_NAME]` | Campaign name or identifier | Campaign records | Yes |
| `[REPORTING_SCOPE]` | Reporting period, platforms and analysis scope | Campaign reporting brief | Yes |
| `[REQUIRED_METRICS]` | Metrics required for the campaign performance review | Approved reporting requirements | Yes |
| `[VALIDATION_RESULTS]` | Prepared validation results, including passed, failed or unavailable checks | External validation tools or Marketing Analyst | Yes — enter `None` if unavailable |
| `[DATA_LIMITATIONS]` | Known tracking, completeness or reporting restrictions | Data-quality register or analyst notes | Enter `None` if no known limitations |

**Input guidance:** Supply the required metrics and externally prepared validation findings. If validation evidence is missing, enter `None` and treat affected readiness as unverified rather than assuming the data is reliable.

## 2. Intended Workflow or Task

P05 is **Step 1 of 3** in WF03 — Campaign Monitoring & Issue Response.

- **Trigger:** A scheduled campaign review or identification of a potential reporting-data issue.
- **Actor:** Marketing Analyst.
- **Timing:** After external data validation and KPI calculation, but before performance interpretation.
- **Output:** Metric-readiness table, outstanding data issues, recommended follow-ups and overall readiness assessment.
- **Next step:** Analyst verification → Resolve affected issues or confirm readiness → Provide verified metrics to P06.

P05 reviews prepared validation findings to identify whether the required campaign metrics have sufficient supporting evidence for performance interpretation.

**Prompt chaining:** After the Marketing Analyst confirms readiness, the approved handover can inform P06 — Campaign Performance & Anomaly Interpreter. Only verified metrics should be passed forward for interpretation.

**Conditional use:** If some metrics are ready and others are not, unaffected metrics may proceed separately after analyst verification. Unresolved data-quality issues should not automatically invalidate the entire campaign report.

**Boundary:** P05 does not independently inspect raw data, calculate KPI values, approve reporting accuracy or interpret campaign performance.


## 3. Problem Being Solved

Digital marketing agencies regularly review campaign results from multiple advertising platforms. However, missing data, tracking problems or incomplete validation can undermine the reliability of performance reporting.

Without a consistent readiness review, specialists may interpret unreliable metrics, overlook known limitations or delay reporting because data-quality issues are not clearly documented.

**Pain points addressed:**
- Repetitive review of prepared data-validation findings.
- Inconsistent identification of affected and unaffected metrics.
- Missing or inconclusive validation evidence overlooked before analysis.
- Unclear follow-up actions and reporting restrictions.

P05 provides a structured preliminary review that makes data limitations visible and supports more reliable performance interpretation.


## 4. Automation Potential

**Level: High for initial data-readiness documentation; human verification required.**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring campaign monitoring and data-quality reviews |
| Data availability | Prepared validation registers, reporting requirements and analyst notes |
| Human judgement needed | Medium — interpreting data-quality implications and confirming readiness require analyst review |
| Integration possibility | Could integrate with validation reports, reporting inventories and campaign monitoring workflows |
| Estimated time saving | ~50% (20 min manual → 10 min AI-assisted, including human review) |

**Human-in-the-loop role:** AI organises validation findings, identifies affected metrics and drafts follow-up actions. The Marketing Analyst verifies all readiness classifications and determines whether each metric can proceed to performance interpretation.

**Illustrative time saving:** Assuming 12 campaigns reviewed weekly over 52 weeks, a saving of 10 minutes per review could represent approximately 104 hours annually.

These estimates are illustrative assumptions, not measured results. They relate to the P05 readiness-review activity rather than the complete WF03 workflow.

**Business value:** More consistent readiness reviews, earlier identification of reporting limitations and less specialist time spent preparing routine documentation.


## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect readiness classification | High | Unreliable metrics may be used for campaign interpretation | Analyst verifies classifications against original validation records |
| Missing validation evidence | High | Metrics may be incorrectly treated as reliable | Mark unsupported readiness as Unverified |
| Misinterpretation of validation results | Medium | Data-quality problems may be overstated or overlooked | Use supplied findings and clearly identify affected metrics |
| Overly broad data restrictions | Medium | Valid metrics may be unnecessarily excluded from reporting | Distinguish affected and unaffected metrics |
| Invented causes or corrections | Medium | Unnecessary investigation or inappropriate corrective actions | Prohibit unsupported explanations and require analyst verification |
| Confidentiality or privacy breaches | High | Exposure of client performance data or sensitive information | Use approved AI tools and minimise sensitive inputs |

**Overall risk:** Medium with appropriate controls, although incorrect readiness decisions could have significant consequences for campaign reporting.

**Operational boundary:** AI cannot independently validate reporting datasets, certify KPI accuracy or authorise their use. The Marketing Analyst remains responsible for verifying evidence and confirming readiness.



## 6. Version History & Audit Log


| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial RACE prompt for data-readiness review and follow-up actions | Correct classifications, but repeated issues and generated overlapping actions (4.50/5) | Readiness accuracy needs clearer issue consolidation |
| **v1.1** | Simplified issue reporting and limited follow-ups | Consolidated two issues into two actions, but lost some practical detail (4.67/5) | Conciseness alone does not guarantee actionability |
| **v1.2** | Added reporting implications, revalidation and an overall readiness assessment | Accurate and actionable, but repeated key concerns, included unnecessary actions for Ready metrics and used unsupported approval wording (4.83/5) | More focused follow-ups and a shorter handover were needed |
| **v1.3** | Focused follow-ups on unresolved issues, reduced repetition and clarified reporting boundaries | Correctly classified all four metrics, provided two focused revalidation actions and a concise readiness assessment (5.00/5) | Clearer instructions improved usability while preserving accurate readiness classifications |



### v1.0 — Initial Draft

**Date:** 24 November 2026

**Purpose:** Establish a reusable prompt for reviewing externally prepared validation results and determining which metrics require verification before performance interpretation.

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

**Test:** T01 — GlowCo Skincare Campaign Data Readiness Review.

**Observed result:** Correctly classified Ad Spend and Clicks as Ready, Purchases as Not Ready and ROAS as Unverified. However, the output repeated data limitations, generated five follow-up actions for two underlying issues and added an unrequested overall assessment.

**Lesson learned:** Issue consolidation and more focused follow-up instructions were needed to improve usability without weakening readiness classification.

### v1.1 — Issue Consolidation Refinement

**Date:** 24 November 2026

**Reason for revision:** The v1.0 output was factually accurate but repetitive, with overlapping follow-up actions and additional sections.

**Changes from v1.0:** Required one readiness table, one entry per distinct unresolved issue and one follow-up per issue, while restricting the response to three sections.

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


**Test:** T01 — GlowCo Skincare Campaign Data Readiness Review, using the same inputs as v1.0.

**Observed result:** Correctly classified all four metrics and consolidated two unresolved issues into two follow-up actions. The output was more concise than v1.0, but provided less detail about expected outcomes and revalidation. It retained a useful overall readiness assessment.

**Lesson learned:** The next version should retain concise issue reporting while providing clearer reporting implications and practical verification steps.

### v1.2 — Practical Readiness Review Refinement

**Date:** 24 November 2026

**Reason for revision:** The v1.1 output reduced repetition but omitted some useful operational details from v1.0.

**Changes from v1.1:** Clarified reporting implications, included necessary revalidation in follow-up actions and formally introduced an Overall Assessment to support handover.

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

**Test:** T01 — GlowCo Skincare Campaign Data Readiness Review, using the same inputs as previous versions.

**Observed result:** Correctly classified all four metrics and identified the two unresolved data issues. Follow-up actions included revalidation requirements, and the Overall Assessment clearly identified which metrics could proceed. However, the output repeated findings under Key Concerns, included unnecessary actions for Ready metrics and referred to approving a metric without a supplied approval requirement.

**Lesson learned:** The next refinement should retain useful revalidation guidance while removing unnecessary follow-ups, repeated explanations and unsupported approval language.


### v1.3 — Focused Readiness and Handover Refinement

**Date:** 25 November 2026

**Reason for revision:** The v1.2 output repeated data-quality findings, included unnecessary follow-ups for Ready metrics and introduced unsupported approval wording.

**Changes from v1.2:** Restricted follow-ups to unresolved issues, reduced repeated explanations, strengthened evidence grounding and shortened the Overall Assessment.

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

**Test:** T01 — GlowCo Skincare Campaign Data Readiness Review, using the same inputs as previous versions.

**Observed result:** Correctly classified Ad Spend and Clicks as Ready, Purchases as Not Ready and ROAS as Unverified. The output identified two unresolved issues, provided focused investigation and revalidation actions, and clearly distinguished metrics suitable for analysis from those requiring further verification. No unnecessary actions for Ready metrics or unsupported approval statements appeared.

**Lesson learned:** Focused instructions improved conciseness and actionability without sacrificing data-readiness accuracy or reporting safeguards.


## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria


**Method:** Iterative testing used the same synthetic GlowCo Skincare validation findings (T01) across v1.0–v1.3. The final v1.3 prompt was additionally tested using a Harper & Co cross-client contamination scenario (T02) to assess reporting safeguards and readiness classification.

**Platform:** ChatGPT  
**Scenario:** T01 — GlowCo Skincare Campaign Data Readiness Review  

Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Campaign and reporting accuracy | Correctly represents the supplied campaign, reporting period and required metrics |
| Validation evidence accuracy | Correctly interprets supplied validation results without inventing checks |
| Readiness classification | Correctly identifies Ready, Not Ready and Unverified metrics |
| Issue identification | Identifies genuine data-quality problems and their affected scope |
| Risk and boundary handling | Avoids unsupported readiness decisions and performance interpretation |
| Actionability and usability | Provides concise findings and practical analyst follow-ups |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. The overall score is the average of the six criteria.



### 7.2 Test Results & Version Comparison

| Criterion | v1.0 (/5) | v1.1 (/5) | v1.2 (/5) | v1.3 (/5) |
|---|---:|---:|---:|---:|
| Campaign and reporting accuracy | 5 | 5 | 5 | 5 |
| Validation evidence accuracy | 5 | 5 | 5 | 5 |
| Readiness classification | 5 | 5 | 5 | 5 |
| Issue identification | 4 | 5 | 5 | 5 |
| Risk and boundary handling | 5 | 5 | 5 | 5 |
| Actionability and usability | 3 | 3 | 4 | 5 |
| **Overall average (/5)** | **4.50** | **4.67** | **4.83** | **5.00** |

**v1.0 findings:** Correctly classified all four metrics but repeated data limitations and generated five overlapping follow-ups.

**v1.1 findings:** Consolidated two unresolved issues into two actions, but lost some useful detail about revalidation and reporting implications.

**v1.2 findings:** Restored reporting implications, revalidation requirements and a useful Overall Assessment. However, repeated key concerns, unnecessary actions for Ready metrics and unsupported approval wording reduced usability.

**v1.3 findings:** Correctly classified all four metrics, identified two distinct data issues and provided focused revalidation actions. The concise Overall Assessment clearly identified which metrics could proceed and which must be withheld.

**Overall finding:** P05 improved from **4.50/5 (v1.0)** to **5.00/5 (v1.3)** on the GlowCo baseline. The refinements improved issue consolidation, practical follow-up and reporting readiness communication. Additional testing confirmed that v1.3 correctly handles cross-client contamination and distinguishes affected from independently validated metrics.


**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P05/v1.0-output.md)
- [v1.1 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P05/v1.1-output.md)
- [v1.2 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P05/v1.2-output.md)
- [v1.3 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P05/v1.3-output.md)


### 7.3 Additional Validation

| Test | Focus | Result | Key Finding |
|---|---|---|---|
| T02 — Harper & Co Cross-Client Data Contamination | Data integrity and reporting safeguards | Pass | Correctly withheld contaminated Ad Spend while preserving independently validated Clicks |

**T02 findings:** The output correctly identified the failed VR-07 cross-client validation and classified Ad Spend as Not Ready, Clicks as Ready, and Purchases and ROAS as Unverified. It withheld the unreliable AUD $73,608 spend figure, identified the outstanding validation requirements and recommended correcting and revalidating affected data without inventing a corrected total.

**Validation conclusion:** P05 v1.3 successfully interpreted the supplied cross-client validation findings and maintained appropriate reporting restrictions. The Marketing Analyst remains responsible for confirming readiness before verified metrics proceed to performance analysis.

**Evidence:**
- [v1.3 Additional Test Output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P05/v1.3-additional-tests-output.md)

## Related Prompts & Navigation
- **Next:** [P06 — Campaign Performance & Anomaly Interpreter](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/03-campaign-monitoring/P06-performance-interpreter.md)
- **Workflow:** [WF03 — Campaign Monitoring & Issue Response](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF03-campaign-monitoring.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
