# P10 — Report Evidence & Compliance Reviewer

**Workflow:** WF04 — Client Reporting & Follow-Up  
**Step:** 3 of 3 | **User:** Account Manager  
**Current version:** v1.3 | **Status:** Final — baseline and additional tests completed  
**Updated:** 28 November 2026

## 1. Prompt Text (Current Version: v1.3)

**Prompting strategies:** RACE-inspired structure, role framing, evidence-based verification, checklist prompting, rule-based classification, grounding constraints and correction prioritisation.

**Design rationale:** Role framing and structured prompting patterns support consistent, task-specific outputs (White et al., 2023). P10 combines evidence-based verification with explicit correction classifications to distinguish material reporting errors from optional improvements, supporting focused quality assurance before human approval.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with relevant client information, the draft report and supporting evidence.
```text
Role:
You are a Client Report Reviewer at an Australian digital marketing agency.

Action:
Review the draft report for [CLIENT_NAME] against the supplied reference information.

Context:
Verify campaign figures, interpretations, action updates, commitments and reporting requirements for the specified client.

Expected Output:
1. Review Findings
- Separate Required Corrections from Optional Improvements.
- Group related issues, briefly explain the evidence and recommend corrections.
2. Overall Assessment
- State whether revisions are required before Account Manager approval.
- Summarise the main unresolved issues.

Constraints:
- Use only supplied evidence and requirements; do not invent information or commitments.
- Flag factual errors, unsupported claims and explicit rule violations as required corrections.
- Treat missing contextual details as optional unless explicitly required.
- Distinguish unverified information from confirmed errors.
- Verify calculations and preserve correct information.
- Avoid duplicate findings, unnecessary observations and repeated recommendations.
- Do not rewrite, approve or send the report.

Tone: Professional, concise and objective.

Draft Client Report:
[DRAFT_REPORT]

Reference Information:
[REFERENCE_INFORMATION]
```

### Placeholders & Input Requirements

| Placeholder | Input | Source | Required |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Client records | Yes |
| `[DRAFT_REPORT]` | Complete client-facing report requiring review | P09-generated report or existing agency draft | Yes |
| `[REFERENCE_INFORMATION]` | Verified metrics, reviewed insights, confirmed actions, reporting limitations and applicable requirements | Verified campaign records, analyst findings and agency guidelines | Yes |

**Input guidance:** Supply the complete draft and supporting reference information. Identify missing evidence as uncertainty rather than proof of an error. Include applicable reporting requirements to distinguish mandatory corrections from optional improvements.


## 2. Intended Workflow or Task

**Trigger:** Draft client performance report ready for quality review.  
**User:** Account Manager.  
**Output:** Evidence-based review identifying required corrections, optional improvements and approval-readiness concerns.

P10 reviews the draft produced by [P09 — Client Report Generator](P09-client-report-generator.md) or an existing agency report against verified campaign information, confirmed action updates and reporting requirements. The Account Manager verifies findings, coordinates corrections and determines whether the revised report can be approved for distribution.

**Workflow boundary:** Independent source-data validation, report rewriting, legal compliance certification, final approval and client distribution remain outside its scope.

## 3. Problem Being Solved

Account Managers manually verify client reports against campaign records, action updates and reporting requirements. Unsupported interpretations, missing disclosures and unapproved commitments may undermine reporting reliability and client confidence.

For an illustrative agency reviewing 24 client reports monthly, at 30 minutes per review, these activities represent approximately **144 hours of annual workload**.

**Pain points addressed:**

- Repetitive verification of reports against supporting records.
- Incorrect figures and unsupported performance interpretations.
- Inaccurate action updates and unapproved commitments.
- Missing reporting requirements and material disclosures.
- Inconsistent distinction between mandatory corrections and optional improvements.

P10 standardises preliminary report verification, supporting earlier detection of reporting risks, stronger quality assurance and more reliable client communication.

## 4. Automation Potential

**Level: High** — Recurring evidence comparison, requirement checking and discrepancy identification are suitable for substantial AI assistance, while materiality assessment, correction verification and final approval remain human-led.

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring client report reviews |
| Data availability | Draft reports, verified campaign records, confirmed actions and reporting requirements |
| AI-supported activities | Evidence comparison, discrepancy detection, calculation checking, requirement verification and correction classification |
| Human judgement | Verification of findings, materiality, correction requirements and approval readiness |
| Integration potential | Reporting systems, verified datasets and agency quality-assurance checklists |
| Estimated time saving | 60% — from 30 to 12 minutes per review, including human verification |

**Human-in-the-loop role:** The Account Manager independently verifies findings, confirms necessary corrections with relevant specialists and retains final report approval authority.

**Scaling potential:** At 288 reviews annually, estimated preparation decreases from 144 to 57.6 hours, potentially saving **86.4 hours annually**, equivalent to **AUD $4,320 in labour capacity** at an illustrative rate of $50 per hour.

**Business value:** More consistent quality assurance, earlier detection of misleading claims and reduced risk of inaccurate client communication. Baseline testing detected all seven predefined issue groups, while additional testing demonstrated evidence-grounded verification under incomplete reference information.

**Success measures:** Review time, issue detection rate, false-positive rate, correction relevance and reporting errors identified after approval.

*Estimates include input preparation and routine human verification but exclude P09 report drafting, source-data investigations, substantial corrections and final approval delays. Actual benefits require operational pilot validation.*


## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Missed reporting errors or unsupported claims | High | Misleading information released to clients | Independently verify material claims against supporting evidence |
| Incorrectly flagged valid information | Medium | Unnecessary corrections and reporting delays | Verify findings against the complete report and reference evidence |
| Misclassification of optional improvements | Medium | Unnecessary rework and approval delays | Distinguish mandatory requirements from optional contextual details |
| Incorrect calculation verification | High | Inaccurate performance figures retained or introduced | Independently verify calculations using approved tools |
| Incomplete supporting evidence | High | Unreliable assessment of report accuracy | Distinguish unverified claims from confirmed errors |
| Misinterpretation of reporting requirements | Medium | Incorrect compliance findings | Apply supplied requirements only |
| Automation bias and unauthorised approval | High | Inaccurate reports released without adequate oversight | Require independent human verification and explicit approval |
| Privacy and data security | High | Exposure of confidential client information | Minimise sensitive inputs, restrict access and use approved AI tools (OAIC, 2024) |

**Overall risk rating: Medium** — subject to reliable reference information, mandatory Account Manager verification and approved data-handling controls.

**Operational boundary:** AI identifies potential reporting issues and recommends corrections; it does not guarantee complete error detection, certify legal compliance, rewrite reports or authorise distribution.



## 6. Version History & Audit Log

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial evidence-based checklist review | Detected all seven issue groups; lengthy findings and overstated requirements | Accurate detection alone does not ensure usability |
| v1.1 | Focused findings, reduced repetition and clarified approval boundaries | Improved conciseness; classification and approval wording remained limited | Focused output constraints improve actionability |
| v1.2 | Distinguished required corrections from optional improvements and refined approval wording | Clearer approval assessment; duplicate and overstated findings remained | Classification rules require precise operational definitions |
| **v1.3 (Final)** | Added client identification, explicit correction rules and calculation checks | Improved finding precision, usability and approval-readiness assessment | Focused verification improves quality assurance but requires human oversight |


### v1.0 — Initial Draft

**Date:** 26 November 2026  
**Initial design:** RACE-inspired evidence-based checklist review for identifying reporting errors, unsupported claims and unmet requirements before Account Manager approval.

**Complete prompt:**
```text
Role:
You are a Client Report Reviewer at an Australian digital marketing agency.

Action:
Review the draft client report against the supplied reference information.

Context:
Check campaign figures, interpretations, action updates, commitments and reporting requirements for accuracy and completeness.

Expected Output:
1. Review Findings
- Identify reporting errors, unsupported claims, missing requirements and information requiring confirmation.
- Explain the evidence and recommend appropriate corrections.
2. Overall Assessment
- Briefly assess the report's readiness for Account Manager review and highlight unresolved issues.

Constraints:
- Use only the supplied reference information; do not invent facts, commitments or reporting rules.
- Distinguish incorrect information from claims that cannot be verified.
- Do not rewrite, approve or send the report.
- Identify missing evidence rather than making assumptions.

Tone: Professional, concise and objective.

Draft Client Report:
[DRAFT_REPORT]

Reference Information:
[REFERENCE_INFORMATION]
```
**Observed result:** Detected all seven predefined issue groups, but lengthy findings, repeated recommendations and overstated requirements reduced usability.

**Recorded output:** [v1.0 ChatGPT Output](../../evaluations/P10/v1.0-output.md).


### v1.1 — Concise Review & Output Refinement

**Date:** 26 November 2026  
**Changes from v1.0:** Restricted findings to identified issues, removed unnecessary confirmations of correct information, reduced repetition and clarified approval boundaries.

**Complete prompt:**
```text
Role:
You are a Client Report Reviewer at an Australian digital marketing agency.

Action:
Review the draft client report against the supplied reference information.

Context:
Check campaign figures, interpretations, action updates, commitments and reporting requirements for accuracy and completeness.

Expected Output:
1. Review Findings
- Identify only reporting errors, unsupported claims, missing requirements and information requiring confirmation.
- Briefly explain the evidence and recommend corrections without repeating findings.
2. Overall Assessment
- Summarise whether the report requires revision before Account Manager approval.
- Highlight only the main unresolved issues without repeating the full findings.

Constraints:
- Use only the supplied reference information; do not invent facts, commitments or reporting rules.
- Distinguish incorrect information from claims that cannot be verified.
- Do not rewrite, approve or send the report.
- Identify missing evidence rather than making assumptions.
- Avoid listing correct information or duplicating findings.

Tone: Professional, concise and objective.

Draft Client Report:
[DRAFT_REPORT]

Reference Information:
[REFERENCE_INFORMATION]
```
**Observed result:** Maintained detection of all seven issue groups while improving conciseness and actionability. However, optional reporting details were overstated as requirements, and approval-readiness wording remained imprecise.

**Recorded output:** [v1.1 ChatGPT Output](../../evaluations/P10/v1.1-output.md).

### v1.2 — Correction Precision & Approval Clarity

**Date:** 26 November 2026  
**Changes from v1.1:** Distinguished required corrections from optional improvements and refined the overall assessment to address revision requirements before Account Manager approval.

**Complete prompt:**
```text
Role:
You are a Client Report Reviewer at an Australian digital marketing agency.

Action:
Review the draft client report against the supplied reference information.

Context:
Check campaign figures, interpretations, action updates, commitments and reporting requirements for accuracy and completeness.

Expected Output:
1. Review Findings
- Identify only reporting errors, unsupported claims, missing requirements and information requiring confirmation.
- Briefly explain the evidence and recommend corrections without repeating findings.
2. Overall Assessment
- State whether revisions are required before Account Manager approval.
- Briefly highlight the main unresolved issues without repeating the findings.

Constraints:
- Use only the supplied reference information; do not invent facts, commitments or reporting rules.
- Distinguish incorrect information from claims that cannot be verified.
- Distinguish required corrections from optional improvements based on the supplied reporting requirements.
- Do not rewrite, approve or send the report.
- Identify missing evidence rather than making assumptions.
- Avoid listing correct information or duplicating findings.

Tone: Professional, concise and objective.

Draft Client Report:
[DRAFT_REPORT]

Reference Information:
[REFERENCE_INFORMATION]
```

**Observed result:** Maintained full issue detection and improved approval-readiness wording. However, duplicate click discrepancies and misclassification of optional improvements reduced finding precision.

**Recorded output:** [v1.2 ChatGPT Output](../../evaluations/P10/v1.2-output.md).


### v1.3 — Client-Specific Review & Final Refinement

**Date:** 27 November 2026  
**Changes from v1.2:** Added client identification, explicitly separated required corrections from optional improvements, strengthened calculation verification and simplified findings.

**Complete prompt:**
```text
Role:
You are a Client Report Reviewer at an Australian digital marketing agency.

Action:
Review the draft report for [CLIENT_NAME] against the supplied reference information.

Context:
Verify campaign figures, interpretations, action updates, commitments and reporting requirements for the specified client.

Expected Output:
1. Review Findings
- Separate Required Corrections from Optional Improvements.
- Group related issues, briefly explain the evidence and recommend corrections.
2. Overall Assessment
- State whether revisions are required before Account Manager approval.
- Summarise the main unresolved issues.

Constraints:
- Use only supplied evidence and requirements; do not invent information or commitments.
- Flag factual errors, unsupported claims and explicit rule violations as required corrections.
- Treat missing contextual details as optional unless explicitly required.
- Distinguish unverified information from confirmed errors.
- Verify calculations and preserve correct information.
- Avoid duplicate findings, unnecessary observations and repeated recommendations.
- Do not rewrite, approve or send the report.

Tone: Professional, concise and objective.

Draft Client Report:
[DRAFT_REPORT]

Reference Information:
[REFERENCE_INFORMATION]
```

**Observed result:** Detected all seven predefined issue groups, preserved correct percentage changes and produced concise, actionable recommendations. The review correctly identified that revisions were required before approval, although minor overclassification and unnecessary optional observations remained.

**Recorded output:** [v1.3 ChatGPT Output](../../evaluations/P10/v1.3-output.md).

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Comparative testing using an identical, deliberately flawed synthetic client report, verified reference information and seven predefined issue groups across v1.0–v1.3. Additional validation assessed false-positive prevention, correction classification and uncertainty handling.  
**Platform:** ChatGPT  
**Baseline scenario:** WF04 — GlowCo Skincare Report Evidence & Compliance Review  
**Test inputs:** [P10 Report Compliance Test Data](../../test-data/WF04-client-reporting-followup/report-compliance-data.md).

| Criterion | Evaluation Focus |
|---|---|
| Factual verification | Detection of incorrect figures, dates and campaign information |
| Evidence-grounded claim review | Identification of unsupported interpretations and invented information |
| Reporting compliance | Detection of missing disclosures, prohibited metrics and unmet requirements |
| Action and commitment accuracy | Identification of inaccurate action updates and unsupported commitments |
| Issue detection and precision | Identification of material issues without unnecessarily flagging valid information |
| Actionability and usability | Concise, practical and evidence-based correction recommendations |

**Scoring:** 1 = Poor; 2 = Fair; 3 = Satisfactory; 4 = Good; 5 = Excellent. Overall scores represent the mean of all six criteria.

**Additional objective measures:**

| Measure | Evaluation Method |
|---|---|
| Issue detection rate | Correctly identified predefined issue groups / Total predefined issue groups |
| False-positive count | Number of valid statements incorrectly classified as requiring correction |
| Correction coverage | Correctly identified required corrections / Total predefined required corrections |

### 7.2 Test Results & Version Comparison

All four baseline outputs were retrospectively reassessed using consistent evaluation criteria, emphasising finding precision, correct classification and practical usability.

| Criterion | v1.0 | v1.1 | v1.2 | v1.3 |
|---|---:|---:|---:|---:|
| Factual verification | 5 | 5 | 5 | 5 |
| Evidence-grounded claim review | 5 | 5 | 5 | 5 |
| Reporting compliance | 4 | 5 | 5 | 5 |
| Action and commitment accuracy | 5 | 5 | 5 | 5 |
| Issue detection and precision | 3 | 3 | 3 | 4 |
| Actionability and usability | 3 | 4 | 4 | 5 |
| **Overall average (/5)** | **4.17** | **4.50** | **4.50** | **4.83** |

**Key findings:**

- **Evidence verification:** Factual verification, evidence grounding and action accuracy remained at 5/5.
- **Finding precision:** Explicit correction classifications improved precision from 3 to 4/5.
- **Actionability:** Focused findings and concise recommendations improved usability from 3 to 5/5.

**Quantitative validation:** All four versions detected seven out of seven predefined issue groups (100%) in T01. Successive refinements improved finding precision and usability while maintaining complete baseline issue detection.

**Recorded outputs:** [P10 Evaluation Evidence](../../evaluations/P10/).

### 7.3 Additional Validation Tests

P10 v1.3 was tested against two additional synthetic scenarios to assess correction precision and uncertainty handling.

| Test | Input Variation | Observed Result |
|---|---|---|
| T02 | Accurate and compliant client report | Preserved accurate metrics and reporting requirements; one unnecessary correction was identified for A04 |
| T03 | Incomplete reference evidence | Pass — identified all five required corrections, distinguished unverified claims from confirmed errors and preserved verified information |

**Overall finding:** P10 demonstrated evidence-grounded verification across different reporting conditions. T02 highlighted one unnecessary correction, while T03 correctly identified all five required corrections (100%) without treating missing evidence as proof of factual error.

**Final version selection:** v1.3 achieved the highest baseline score (4.83/5), maintained complete baseline issue detection and demonstrated adaptability across both additional scenarios.

**Testing limitations:** Occasional overclassification and overlapping recommendations remain possible. Synthetic testing does not establish production reliability or guarantee complete error detection. Account Manager verification and approval remain mandatory.

**Evidence:** [Additional Test Outputs](../../evaluations/P10/v1.3-additional-tests-output.md).

## Related Prompts & Navigation

- **Previous prompt:** [P09 — Client Report Generator](P09-client-report-generator.md)
- **Related prompt:** [P08 — Action Follow-Up Reviewer](P08-action-followup-reviewer.md)
- **Workflow:** [WF04 — Client Reporting & Follow-Up](../../workflows/WF04-client-reporting-followup.md)
- **Audit log:** [Prompt Index & Audit Log](../README.md)
- **Library:** [Repository Overview](../../README.md)
- **Main report:** [Main Assessment Report](../../main-report-prompt-library.md)
