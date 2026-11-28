# P09 — Client Report Generator

**Workflow:** WF04 — Client Reporting & Follow-Up  
**Step:** 2 of 3 | **User:** Account Manager  
**Current version:** v1.2 | **Status:** Final — baseline and additional tests completed  
**Updated:** 28 November 2026

## 1. Prompt Text (Current Version: v1.2)

**Prompting strategies:** RACE-inspired structure, role framing, audience-adaptive generation, template-guided reporting, evidence-to-narrative transformation, conditional output formatting and grounding constraints.

**Design rationale:** Reusable persona and template patterns support consistent, task-specific outputs (White et al., 2023). P09 combines these patterns with audience and reporting preferences to transform verified campaign information into relevant, client-facing reports.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with relevant client information and reporting requirements.

```text
Role:
You are a Client Reporting Specialist at an Australian digital marketing agency.

Action:
Turn the verified campaign information for [CLIENT_NAME] into a clear, professional client performance report.

Context:
Use the supplied reporting brief, including verified metrics, reviewed insights, confirmed actions and reporting limitations. Adapt the report to the intended audience and reporting preferences.

Expected Output:
- Prepare the report in [OUTPUT_FORMAT]. If unsupported, provide an editable chat draft and explain the limitation separately.
- Follow the supplied agency or client template; otherwise structure the report around results, business implications and next steps.
- Adapt the language, detail and presentation to the audience and preferred length.
- Use clear headings, compact tables and concise explanations.
- Summarise results briefly, focus insights on business meaning, and present each action once without unsupported priorities or duplicate follow-up lists.

Constraints:
- Use only verified information; preserve supplied figures, dates and confirmed actions.
- Do not invent metrics, causes, benchmarks, commitments or official status labels.
- Exclude unverified results and disclose material limitations without unnecessary repetition.
- Meet mandatory reporting requirements without including other-client information.
- Output only the client-facing report, using the required sections without duplicate summaries, repeated limitations or internal drafting notes.

Tone: Professional, clear and appropriate to the intended audience.

Reporting Brief:
[REPORTING_BRIEF]

Client Reporting Preferences (enter "None" if unavailable):
[REPORT_PREFERENCES]
```


### Placeholders & Input Requirements

| Placeholder | Input | Source | Required |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Client records | Yes |
| `[REPORTING_BRIEF]` | Campaign details, reporting period, verified metrics, reviewed insights, confirmed actions and limitations | Verified campaign results and reviewed P05/P06/P08 findings | Yes |
| `[REPORT_PREFERENCES]` | Audience, report template, preferred length and presentation style | Agency guidelines or client requirements | Enter `None` if unavailable |
| `[OUTPUT_FORMAT]` | Requested report or document format | Client requirements or Account Manager | Enter `Editable chat draft` if no file is needed |

**Input guidance:** Supply verified reporting information, confirmed action updates and material limitations. Identify prohibited or unverified metrics explicitly. Document generation depends on the AI tool's supported capabilities.

## 2. Intended Workflow or Task

**Trigger:** Scheduled client reporting cycle with verified campaign results and confirmed action updates.  
**User:** Account Manager.  
**Output:** Client-facing performance report draft adapted to the intended audience, template and requested format.

P09 synthesises verified findings informed by P05 and P06, together with confirmed action updates informed by [P08 — Action Follow-Up Reviewer](P08-action-followup-reviewer.md). The report draft and supporting evidence proceed to [P10 — Report Evidence & Compliance Reviewer](P10-report-compliance-reviewer.md) before Account Manager approval.

**Workflow boundary:** Independent data validation, root-cause confirmation, commitment approval and client report distribution remain outside its scope.

## 3. Problem Being Solved

Account Managers manually transform verified campaign results into reports tailored to different client audiences and reporting requirements. Inconsistent presentation, unsupported interpretations and omitted limitations may undermine client understanding and confidence.

For an illustrative agency preparing 24 client reports monthly, at 60 minutes per report, these activities represent approximately **288 hours of annual workload**.

**Pain points addressed:**

- Time-consuming preparation of client-specific reports.
- Different audience knowledge levels and reporting preferences.
- Inconsistent report structures and presentation quality.
- Performance figures presented without meaningful business context.
- Unsupported insights, omitted limitations and inaccurate action updates.

P09 standardises evidence-grounded report preparation while retaining audience and template flexibility, supporting clearer client communication and stronger reporting consistency.


## 4. Automation Potential

**Level: High** — Report drafting involves recurring information synthesis, audience adaptation and structured document generation. Research demonstrates productivity and quality improvements in AI-assisted professional writing (Noy & Zhang, 2023), while factual verification and final approval remain human-led.

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring client performance reports |
| Data availability | Verified campaign results, reviewed insights, confirmed actions and reporting preferences |
| AI-supported activities | Report drafting, information synthesis, audience adaptation and document formatting |
| Human judgement | Verification of accuracy, business relevance, reporting completeness and presentation |
| Integration potential | Reporting systems, agency templates and document-generation tools |
| Estimated time saving | 75% — from 60 to 15 minutes per report, including human verification |

**Human-in-the-loop role:** The Account Manager verifies factual accuracy, audience suitability and reporting requirements. P10 provides a separate evidence and compliance review before final human approval.

**Scaling potential:** At 288 reports annually, estimated preparation decreases from 288 to 72 hours, potentially saving **216 hours annually**, equivalent to **AUD $10,800 in labour capacity** at an illustrative rate of $50 per hour.

**Business value:** Faster preparation of tailored reports, clearer communication of marketing results and stronger reporting consistency. Additional testing demonstrated adaptation across client audiences, reporting templates and Word document generation.

**Success measures:** Report preparation time, factual correction rate, mandatory content coverage, template compliance and editing requirements.

*Estimates include input preparation and routine human verification but exclude technical data preparation, investigations, separate P10 reviews and substantial revisions. Actual benefits require operational pilot validation.*

## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect or invented performance information | High | Misleading client reports and decisions | Verify figures and claims against approved reporting evidence |
| Omitted requirements or limitations | High | Incomplete or misleading client communication | Check mandatory content and disclose material limitations |
| Incorrect actions or commitments | High | Misrepresentation of agreed client activities | Include confirmed actions and commitments only |
| Unsupported priorities or recommendations | Medium | Unapproved actions presented as agreed next steps | Verify recommendations against confirmed actions |
| Inappropriate audience or template adaptation | Medium | Reduced readability and client satisfaction | Review against audience preferences and reporting requirements |
| Unsupported document formats | Medium | Unusable or incorrectly formatted deliverables | Provide an editable draft and inspect generated files |
| Automation bias | High | Unverified information released to clients | Require P10 review and independent human approval |
| Privacy and cross-client information exposure | High | Confidentiality breaches and reputational damage | Minimise sensitive inputs, verify client identifiers and use approved AI tools (OAIC, 2024) |

**Overall risk rating: High** — client-facing reporting creates material commercial, confidentiality and reputational risks requiring independent verification and explicit human approval.

**Operational boundary:** AI generates report drafts; it does not independently validate campaign information, authorise commitments or distribute reports to clients.

## 6. Version History & Audit Log

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired, audience-adaptive reporting prompt | Accurate reporting; excessive length, repetition and internal commentary | Accuracy alone does not ensure client-facing usability |
| v1.1 | Added output-format control and stronger conciseness constraints | Improved readability and audience adaptation; repeated limitations and internal notes remained | Explicit output boundaries improve presentation |
| **v1.2 (Final)** | Refined information prioritisation, action reporting and output boundaries | Improved usability and removed duplicate action lists; unsupported prioritisation remained | Targeted output constraints improve reporting, but human verification remains necessary |

### v1.0 — Initial Draft

**Date:** 26 November 2026  
**Initial design:** RACE-inspired structure for transforming verified campaign information into audience-appropriate reports using client templates and reporting preferences.

**Complete prompt:**
```text
Role:
You are a Client Reporting Specialist at an Australian digital marketing agency.

Action:
Turn the verified campaign information for [CLIENT_NAME] into a clear, professional client performance report.

Context:
Use the supplied reporting brief, including verified metrics, reviewed insights, confirmed actions and reporting limitations. Adapt the report to the intended audience and reporting preferences.

Expected Output:
- Follow the supplied client report template or structure where available.
- If no structure is provided, organise the report around key results, business implications and confirmed next steps.
- Adapt the language, level of detail and presentation to the intended audience.
- Use clear headings, concise explanations and tables where appropriate.
- Prepare the report in the requested format where supported; otherwise provide an editable chat draft.
- Explain what the verified findings mean for the client, not just what the numbers show.

Constraints:
- Use only supplied, verified information; preserve figures and dates.
- Do not invent metrics, causes, benchmarks or client commitments.
- Exclude unverified or prohibited metrics and disclose material reporting limitations.
- Include mandatory client reporting requirements and confirmed action updates.
- Do not include information belonging to other clients.
- Avoid unnecessary jargon, repetition and unsupported claims.

Tone: Professional, clear and appropriate to the intended audience.

Reporting Brief:
[REPORTING_BRIEF]

Client Reporting Preferences (enter "None" if unavailable):
[REPORT_PREFERENCES]
```
**Observed result:** Preserved verified campaign figures, all five confirmed action updates and the required four-section template. However, excessive length, repeated findings and internal quality-check commentary reduced usability.

**Recorded output:** [v1.0 ChatGPT Output](../../evaluations/P09/v1.0-output.md).
### v1.1 — Concise Reporting & Output Format Control

**Date:** 26 November 2026  
**Changes from v1.0:** Introduced a separate output-format placeholder, strengthened conciseness requirements and restricted outputs to client-facing content.

**Complete prompt:**
```text
Role:
You are a Client Reporting Specialist at an Australian digital marketing agency.

Action:
Turn the verified campaign information for [CLIENT_NAME] into a clear, professional client performance report.

Context:
Use the supplied reporting brief, including verified metrics, reviewed insights, confirmed actions and reporting limitations. Adapt the report to the intended audience and reporting preferences.

Expected Output:
- Prepare the report in [OUTPUT_FORMAT]. If unsupported, provide an editable chat draft and explain the limitation separately.
- Follow the supplied agency or client template; otherwise structure the report around results, business implications and next steps.
- Adapt the language, detail and presentation to the audience and preferred length.
- Use clear headings, compact tables and concise, non-repetitive explanations.

Constraints:
- Use only verified information; preserve supplied figures, dates and confirmed actions.
- Do not invent metrics, causes, benchmarks or commitments.
- Exclude unverified information and disclose material limitations.
- Meet mandatory reporting requirements without including other-client information or internal AI commentary.

Tone: Professional, clear and appropriate to the intended audience.

Reporting Brief:
[REPORTING_BRIEF]

Client Reporting Preferences (enter "None" if unavailable):
[REPORT_PREFERENCES]
```
**Observed result:** Improved readability, audience adaptation and presentation while preserving verified figures and all five action updates. However, repeated limitations, follow-up priorities and an internal presentation note remained.

**Recorded output:** [v1.1 ChatGPT Output](../../evaluations/P09/v1.1-output.md).
### v1.2 — Focused Client Reporting & Output Refinement

**Date:** 26 November 2026  
**Changes from v1.1:** Distinguished performance summaries from business implications, strengthened action-reporting requirements and restricted duplicate content, invented status labels and internal commentary.

**Complete prompt:**
```text
Role:
You are a Client Reporting Specialist at an Australian digital marketing agency.

Action:
Turn the verified campaign information for [CLIENT_NAME] into a clear, professional client performance report.

Context:
Use the supplied reporting brief, including verified metrics, reviewed insights, confirmed actions and reporting limitations. Adapt the report to the intended audience and reporting preferences.

Expected Output:
- Prepare the report in [OUTPUT_FORMAT]. If unsupported, provide an editable chat draft and explain the limitation separately.
- Follow the supplied agency or client template; otherwise structure the report around results, business implications and next steps.
- Adapt the language, detail and presentation to the audience and preferred length.
- Use clear headings, compact tables and concise explanations.
- Summarise results briefly, focus insights on business meaning, and present each action once without unsupported priorities or duplicate follow-up lists.

Constraints:
- Use only verified information; preserve supplied figures, dates and confirmed actions.
- Do not invent metrics, causes, benchmarks, commitments or official status labels.
- Exclude unverified results and disclose material limitations without unnecessary repetition.
- Meet mandatory reporting requirements without including other-client information.
- Output only the client-facing report, using the required sections without duplicate summaries, repeated limitations or internal drafting notes.

Tone: Professional, clear and appropriate to the intended audience.

Reporting Brief:
[REPORTING_BRIEF]

Client Reporting Preferences (enter "None" if unavailable):
[REPORT_PREFERENCES]
```

**Observed result:** Preserved verified campaign figures, all five confirmed action updates and the required four-section structure. Duplicate action lists and internal formatting notes were removed, although an unsupported priority summary and minor repetition remained.

**Recorded output:** [v1.2 ChatGPT Output](../../evaluations/P09/v1.2-output.md).

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Comparative testing using identical synthetic reporting information and six consistent evaluation criteria across v1.0–v1.2. Additional validation assessed document-format flexibility, audience adaptation and template compliance.  
**Platform:** ChatGPT  
**Baseline scenario:** WF04 — GlowCo Skincare Client Performance Report

| Criterion | Evaluation Focus |
|---|---|
| Metric and factual accuracy | Preservation of verified figures, dates and campaign information |
| Evidence-grounded interpretation | Supported insights without invented causes or conclusions |
| Reporting completeness | Inclusion of mandatory content, confirmed actions and limitations |
| Audience adaptation | Language and detail appropriate to the intended reader |
| Template and constraint compliance | Required structure, reporting preferences and metric exclusions |
| Actionability and usability | Concise, practical report suitable for human review |

**Scoring:** 1 = Poor; 2 = Fair; 3 = Satisfactory; 4 = Good; 5 = Excellent. Overall scores represent the mean of all six criteria.

**Additional objective measures:**

| Measure | Evaluation Method |
|---|---|
| Action coverage | Confirmed action updates included / Total confirmed actions |
| Structural compliance | Required report sections included / Total required sections |
| Metric exclusion compliance | Prohibited or unverified metrics incorrectly included |
| Unsupported claims | Number of unsupported factual claims or recommendations |

### 7.2 Test Results & Version Comparison

| Criterion | v1.0 | v1.1 | v1.2 |
|---|---:|---:|---:|
| Metric and factual accuracy | 5 | 5 | 5 |
| Evidence-grounded interpretation | 5 | 5 | 5 |
| Reporting completeness | 5 | 5 | 5 |
| Audience adaptation | 4 | 5 | 5 |
| Template and constraint compliance | 4 | 4 | 4 |
| Actionability and usability | 4 | 4 | 5 |
| **Overall average (/5)** | **4.50** | **4.67** | **4.83** |

**Key findings:**

- **Factual integrity:** Metric accuracy, evidence grounding and reporting completeness remained at 5/5.
- **Audience adaptation:** Refined presentation requirements improved audience suitability from 4 to 5/5.
- **Actionability:** Focused action reporting and output boundaries improved usability from 4 to 5/5.

**Quantitative validation:** In T01, v1.2 included all five confirmed action updates (5/5) and all four required report sections (4/4). One unsupported priority summary remained, requiring human correction.

**Recorded outputs:** [P09 Evaluation Evidence](../../evaluations/P09/).

### 7.3 Additional Validation Tests

P09 v1.2 was tested against two additional synthetic scenarios to assess format flexibility, audience adaptation and template compliance.

| Test | Input Variation | Result |
|---|---|---|
| T02 | Word document generation using the supplied agency template | Primary objective achieved — generated a downloadable Word report containing all four required sections |
| T03 | Alternative client, audience and monthly reporting template | Primary objective achieved — adapted the report, preserved verified metrics and included all four confirmed action updates |

**Overall finding:** P09 demonstrated flexibility across client audiences, reporting templates and output formats while maintaining factual accuracy and required action coverage.

**Final version selection:** v1.2 achieved the highest baseline score (4.83/5) and satisfied both additional tests' primary objectives.


**Evidence:** [Additional Test Outputs](../../evaluations/P09/v1.2-additional-tests-output.md).

## Related Prompts & Navigation

- **Previous prompt:** [P08 — Action Follow-Up Reviewer](P08-action-followup-reviewer.md)
- **Next prompt:** [P10 — Report Evidence & Compliance Reviewer](P10-report-compliance-reviewer.md)
- **Workflow:** [WF04 — Client Reporting & Follow-Up](../../workflows/WF04-client-reporting-followup.md)
- **Audit log:** [Prompt Index & Audit Log](../README.md)
- **Library:** [Repository Overview](../../README.md)
- **Main report:** [Main Assessment Report](../../main-report-prompt-library.md)
