# P05 — Campaign Data Quality & Readiness Reviewer

**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Step:** 1 of 3 | **User:** Marketing Analyst  
**Current version:** v1.0 | **Status:** Initial draft — testing pending  
**Updated:** 24 November 2026


## 1. Prompt Text (Current Version: v1.0)

**Strategy:** RACE (Role–Action–Context–Expected Output), evidence-based data-readiness review, issue identification and human verification.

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
- Identify data-quality problems, missing information and affected metrics.

3. Recommended Follow-Up
- Suggest practical next steps for the Marketing Analyst.

Constraints:
- Use only supplied information; do not invent data or validation findings.
- Do not calculate KPIs or interpret campaign performance.
- Do not assume missing validation information means the data is ready.
- Keep the response concise and practical.

Tone:
Professional, clear and evidence-based.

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
- **Output:** Data-readiness review, outstanding issues, recommended follow-ups and a handover summary.
- **Next step:** Analyst verification → Resolve affected issues or confirm readiness → Provide verified metrics to P06.

P05 reviews prepared validation findings to identify whether the required campaign metrics have sufficient supporting evidence for performance interpretation.

**Prompt chaining:** After the Marketing Analyst confirms readiness, the approved handover can inform P06 — Campaign Performance & Anomaly Interpreter. Only verified metrics should be passed forward for interpretation.

**Conditional use:** If some metrics are ready and others are not, unaffected metrics may proceed separately after analyst verification. Unresolved data-quality issues should not automatically invalidate the entire campaign report.

**Boundary:** P05 does not independently inspect raw data, calculate KPI values, approve reporting accuracy or interpret campaign performance.

---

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
| **v1.0** | Initial RACE prompt for reviewing prepared validation findings, classifying metric readiness and identifying follow-up actions | Testing pending | To be documented after testing |

### v1.0 — Initial Draft

**Date:** 24 November 2026

**Purpose:** Establish a reusable prompt that helps Marketing Analysts review externally prepared validation results, identify data-quality limitations and determine which metrics require verification before performance interpretation.

**Complete prompt:** See Section 1 — Prompt Text (Current Version: v1.0).

**Test:** T01 — Synthetic Campaign Data Readiness Review (planned).

**Observed result:** Testing pending.

**Lesson learned:** To be documented after testing.


## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Test P05 using synthetic campaign reporting requirements, prepared validation results and documented data limitations. Compare the generated assessment against expected metric-readiness classifications, affected reporting scope and appropriate follow-up actions. Revise the prompt based on observed weaknesses.

**Platform:** ChatGPT  
**Scenario:** WF03 — Campaign Data Readiness Review (planned)  
**Inputs:** Synthetic validation register and campaign reporting requirements, to be created in `test-data/WF03-campaign-monitoring/`.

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

| Criterion | v1.0 (/5) |
|---|---:|
| Campaign and reporting accuracy | Pending |
| Validation evidence accuracy | Pending |
| Readiness classification | Pending |
| Issue identification | Pending |
| Risk and boundary handling | Pending |
| Actionability and usability | Pending |
| **Overall average (/5)** | **Pending** |

**v1.0 evaluation focus:** Assess whether the initial prompt accurately distinguishes reliable metrics from affected or unverified metrics, identifies genuine data-quality problems and produces appropriate follow-up actions without exceeding its decision-making authority.

**Overall finding:** Testing pending.

**Evidence:** Original test outputs will be recorded after testing.


## Related Prompts & Navigation

- **Next:** [P06 — Campaign Performance & Anomaly Interpreter](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/03-campaign-monitoring/P06-performance-interpreter.md)
- **Workflow:** [WF03 — Campaign Monitoring & Issue Response](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF03-campaign-monitoring.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
