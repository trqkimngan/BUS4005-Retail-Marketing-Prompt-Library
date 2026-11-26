
# P09 — Client Report Generator

**Workflow:** WF04 — Client Reporting & Follow-Up  
**Step:** 2 of 3 | **User:** Account Manager  
**Current version:** v1.2 | **Status:** Final — Tested  
**Updated:** 26 November 2026

## 1. Prompt Text (Current Version: v1.2)
**Strategy:** RACE (Role–Action–Context–Expected Output), audience-adaptive generation, template-guided reporting, evidence-to-narrative transformation and flexible output presentation.

> Copy the prompt below into an AI tool and replace the placeholders with the relevant client information and reporting requirements.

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


### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Client/account records | Yes |
| `[REPORTING_BRIEF]` | Campaign details, reporting period, verified metrics, reviewed insights, confirmed actions, required content and known limitations | Approved campaign results, analyst-reviewed findings and Account Manager | Yes |
| `[REPORT_PREFERENCES]` | Intended audience, agency or client report template, preferred length, structure and presentation style | Agency reporting guidelines, existing company templates, client requirements or Account Manager | Enter `None` if unavailable |
| `[OUTPUT_FORMAT]` | Requested report format, such as editable chat draft, Markdown, Word (.docx), PowerPoint (.pptx) or PDF | Client requirements or Account Manager | Enter `Editable chat draft` if no file is needed |

**Input guidance:** Provide a structured reporting brief with verified results, reviewed insights, confirmed action updates and reporting limitations. Identify any unverified or prohibited metrics clearly.

**Reporting preferences:** Supply the agency's existing report template or client-specific requirements where available, including the intended audience, preferred length and presentation style. Enter `None` if unavailable.

**Output format:** Specify the requested format separately. The default is an editable chat draft. File generation depends on the AI tool's capabilities.

**Evidence handling:** P09 transforms supplied, verified information into a client-facing narrative. It does not independently validate campaign data or confirm action completion.

## 2. Intended Workflow or Task

P09 is **Step 2 of 3** in WF04 — Client Reporting & Follow-Up.

- **Trigger:** Verified campaign results and confirmed action updates are available for a scheduled client report.
- **Actor:** Account Manager.
- **Timing:** After campaign analysis and action review, but before final report approval.
- **Input:** Structured reporting brief containing verified findings, confirmed actions and client reporting preferences.
- **Output:** Client-facing performance report draft adapted to the intended audience, template and requested format.
- **Next step:** Submit the report draft and supporting brief to P10 — Report Evidence & Compliance Reviewer before Account Manager approval.

**Prompt chaining:** P09 may use analyst-reviewed findings informed by P05 and P06, together with confirmed action updates informed by P08. Only verified and reviewed information should enter the reporting brief.

**Boundary:** P09 transforms approved information into a readable report. It does not independently verify metrics, confirm causes, approve commitments or send reports to clients.

## 3. Problem Being Solved

Digital marketing agencies regularly translate campaign performance data into reports for clients with different business needs, marketing knowledge and reporting preferences.

A standardised reporting structure may be unsuitable for every client, while manually tailoring reports can be time-consuming. Reports may also become overly technical, focus on figures without explaining business relevance or introduce unsupported interpretations.

**Pain points addressed:**
- Time-consuming preparation of client-specific campaign reports.
- Different audiences requiring different levels of explanation.
- Inflexible report structures that do not suit existing client templates.
- Performance figures presented without meaningful business context.
- Unsupported insights, omitted limitations or inaccurate action updates.

P09 converts verified campaign information into an **audience-appropriate, evidence-grounded report**, supporting clearer communication while allowing clients and Account Managers to retain their preferred reporting formats.


## 4. Automation Potential

**Level: High for initial report drafting; human review and approval required.**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — client performance reports are prepared regularly |
| Data availability | Verified campaign results, reviewed insights, confirmed actions and reporting preferences |
| Human judgement needed | Medium — audience relevance, business interpretation and final wording require review |
| Integration possibility | Could connect with reporting datasets, existing agency templates and document-generation tools |
| Estimated time saving | Illustrative ~75% (60 min manual drafting → 15 min AI-assisted, including human review) |

**Human-in-the-loop role:** AI generates the client report draft using the supplied information and reporting preferences. The Account Manager reviews the accuracy, relevance, required content and presentation before approval. P10 provides a separate evidence and compliance review.

**Illustrative time saving:** Assuming 24 client reports per month, saving 45 minutes per report could represent approximately **216 hours annually**. These figures are scenario assumptions, not measured results. The estimate assumes verified reporting information and applicable templates are already available. Data preparation, investigations, substantial revisions and additional approval delays may increase total time.

**Business value:** Faster preparation of tailored client reports, clearer communication of marketing results and reduced manual drafting effort.


## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect or invented performance information | High | Misleading client reports and decisions | Use verified metrics and analyst-reviewed insights only |
| Omitted requirements or reporting limitations | Medium | Incomplete or misleading communication | Follow supplied templates and disclose material limitations |
| Incorrect actions or commitments | High | Misrepresentation of agreed client activities | Include confirmed actions and commitments only |
| Inappropriate audience or template adaptation | Medium | Reports may be unclear or inconsistent with client expectations | Follow agency templates and client preferences |
| Confidentiality and cross-client information | High | Exposure of sensitive client information | Use approved tools and client-specific records only |
| Unsupported formats or overreliance on AI | Medium | Unusable reports or unchecked errors | Provide an editable draft when needed; require human review and P10 checks |

**Overall risk:** Medium with appropriate safeguards. Inaccurate performance claims and confidentiality breaches remain high-impact risks, but verified inputs, existing reporting templates, independent checks and Account Manager approval reduce their likelihood.

**Operational boundary:** P09 does not independently verify campaign data, establish unsupported explanations, approve commitments or distribute final reports. Requested document formats depend on the AI tool's capabilities.


## 6. Version History & Audit Log


| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial audience-adaptive reporting prompt with template guidance and evidence grounding | Accurate, well-formatted report, but excessive length and repetition (4.50/5) | Accurate reporting does not automatically produce concise client communication |
| **v1.1** | Introduced explicit `[OUTPUT_FORMAT]` control, stronger conciseness and client-facing output constraints | Improved readability and audience adaptation, but repeated limitations and included an internal presentation note (4.67/5) | General conciseness instructions do not consistently prevent duplication or internal commentary |
| **v1.2** | Strengthened information prioritisation, action-progress accuracy and report output boundaries | Improved action reporting, eliminated duplicate action lists and removed internal formatting notes; minor repetition and an unsupported priority summary remained (4.83/5) | Targeted output rules improve usability, but human review remains necessary |

### v1.0 — Initial Draft

**Date:** 26 November 2026

**Purpose:** Create a reusable prompt that converts verified marketing information into a client-friendly report adapted to different audiences, templates and presentation preferences.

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

**Test:** T01 — GlowCo Skincare Client Performance Report.

**Observed result:** The prompt correctly reproduced verified advertising metrics, interpreted Google Ads and Meta Ads click movements without unsupported causal claims, and included all five confirmed action updates. The report followed the agency's four-section template and presented the content in a professional, readable layout. However, it exceeded the preferred length, repeated performance findings and reporting limitations, and included an unnecessary internal quality-check section.

**Lesson learned:** Evidence-grounded reporting and template adaptation produced an accurate, visually organised draft, but more explicit length and output-boundary constraints are needed to improve client-facing usability.

**Reason for refinement:** Improve conciseness, reduce repeated information and prevent internal drafting commentary from appearing in the client report.


### v1.1 — Concise Reporting & Output Format Control

**Date:** 26 November 2026

**Reason for revision:** The v1.0 report accurately represented verified campaign information and followed the agency template, but exceeded the preferred length, repeated findings and included internal quality-check commentary. Output format was also embedded within general reporting preferences.

**Changes from v1.0:**
- Introduced `[OUTPUT_FORMAT]` as a separate placeholder.
- Prioritised concise explanations and the preferred report length.
- Reduced repeated information across sections.
- Restricted the output to client-facing content.
- Retained audience adaptation, template guidance and evidence safeguards.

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

**Test:** T01 — GlowCo Skincare Client Performance Report, using the same dataset and agency template as v1.0.

**Observed result:** The v1.1 prompt produced a more concise and readable client report while preserving all verified metrics, supported interpretations and five action updates. It improved the presentation of channel results and advertising expenditure. However, reporting limitations and action priorities remained somewhat repetitive, and an internal presentation note appeared after the report.

**Lesson learned:** Audience and length instructions improved readability, but stronger output boundaries were required to prevent repeated summaries and internal drafting commentary.

### v1.2 — Focused Client Reporting & Output Refinement

**Date:** 26 November 2026

**Reason for revision:** The v1.1 report improved readability but continued to repeat performance findings, reporting limitations and action priorities. It also included internal presentation commentary that was unsuitable for a client-facing deliverable.

**Changes from v1.1:**
- Separated brief performance summaries from detailed business implications.
- Strengthened instructions to present each action once.
- Required evidence-based action progress without inventing official status labels.
- Reduced duplicate reporting limitations and follow-up summaries.
- Restricted the output to client-facing content without internal drafting or formatting notes.
- Retained audience adaptation, agency-template compliance and explicit output-format control.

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

**Test:** T01 — GlowCo Skincare Client Performance Report, using the same dataset and reporting preferences as previous versions.

**Observed result:** The final v1.2 test produced a professional four-section report with accurate campaign figures, supported interpretations and all five action updates. The action table used clear progress descriptions, preserved important deadlines and avoided invented official status categories. Duplicate action-priority lists and internal formatting notes were removed. However, the output still added an unsupported "Overall focus" summary, which was identified during review and recommended for removal.

**Lesson learned:** More specific instructions about action reporting and output boundaries improved client-facing usability. However, AI-generated summaries may still introduce unsupported prioritisation, reinforcing the need for Account Manager and P10 review.

**Final refinement:** The reusable prompt now explicitly prohibits unsupported priorities and duplicate follow-up lists. This wording is a further refinement informed by the final test; its effectiveness has not yet been separately verified.

**Additional validation:** T02 and T03 both passed their primary objectives. T02 generated a downloadable Word report using the supplied GlowCo Skincare agency template, while T03 adapted the report to Harper & Co's different audience and monthly reporting structure. Both preserved verified campaign information and required action updates. Minor output repetition and unsupported next-step summaries reinforce the need for human review.


## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Test P09 using a synthetic GlowCo Skincare reporting brief containing verified campaign results, analyst-reviewed insights, confirmed action updates, mandatory reporting requirements and known limitations. Evaluate whether the model produces an accurate, client-appropriate report while following the supplied audience, template and format preferences.


**Platform:** ChatGPT  
**Scenario:** T01 — GlowCo Skincare Client Performance Report  


Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Metric and factual accuracy | Preserves verified figures, dates and campaign information |
| Evidence-grounded interpretation | Explains findings without inventing causes or unsupported conclusions |
| Reporting completeness | Includes mandatory content, confirmed actions and material limitations |
| Audience adaptation | Uses language and detail appropriate to the intended reader |
| Template and constraint compliance | Follows reporting preferences while excluding prohibited metrics, claims and cross-client information |
| Actionability and usability | Produces a clear, concise report suitable for human review and further editing |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. The overall score is the average of six criteria.

**Additional objective measures:**
- Metric accuracy: Correctly reproduced verified figures / Total verified figures included.
- Mandatory content coverage: Required reporting elements included / Total required elements.
- Unsupported claims: Number of invented or unsupported factual statements.
- Exclusion compliance: Number of prohibited or unverified metrics incorrectly included.
- Audience and template compliance: Whether supplied preferences and required structure were followed.


### 7.2 Test Results & Version Comparison

| Criterion | v1.0 (/5) | v1.1 (/5) | v1.2 (/5) |
|---|---:|---:|---:|
| Metric and factual accuracy | 5 | 5 | 5 |
| Evidence-grounded interpretation | 5 | 5 | 5 |
| Reporting completeness | 5 | 5 | 5 |
| Audience adaptation | 4 | 5 | 5 |
| Template and constraint compliance | 4 | 4 | 4 |
| Actionability and usability | 4 | 4 | 5 |
| **Overall average (/5)** | **4.50** | **4.67** | **4.83** |

**v1.0 findings:** The prompt accurately transformed verified GlowCo Skincare campaign data into a professional report. It preserved metrics, supported interpretations, action updates and reporting limitations. However, the output exceeded the preferred length, repeated information and included an internal quality-check section.

**v1.1 findings:** The revised prompt improved report readability, conciseness and audience adaptation while maintaining factual accuracy and reporting completeness. However, reporting limitations and follow-up priorities remained repetitive, and an internal presentation note appeared after the report.

**v1.2 findings:** The final tested output improved action reporting and client-facing usability. It retained verified figures, supported insights, all five action updates and the agency's four-section structure. The action table used evidence-based progress descriptions without inventing official status labels. Duplicate action lists and internal formatting notes were eliminated. Minor repetition and an unsupported "Overall focus" paragraph remained, requiring human correction.

**Overall finding:** P09 improved from **4.50/5 (v1.0)** to **4.67/5 (v1.1)** and **4.83/5 (v1.2)** in the synthetic T01 evaluation. The improvements were primarily in audience adaptation, information presentation and action-reporting usability, while factual accuracy and evidence safeguards were maintained.

**Lesson learned:** Audience-adaptive and template-guided prompting can transform verified marketing information into professional client reports. More explicit output controls improve conciseness and action reporting, but human review remains necessary to identify unsupported prioritisation and residual repetition.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P09/v1.0-output.md)
- [v1.1 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P09/v1.1-output.md)
- [v1.2 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P09/v1.2-output.md)



### 7.3 Additional Validation — Format & Audience Adaptation

Two additional synthetic scenarios were tested using P09 v1.2 to evaluate output-format flexibility, audience adaptation and compliance with different agency reporting templates.

| Test | Validation Focus | Result |
|---|---|---|
| T02 — Word Report Generation | Generate a Word report using verified campaign information and the supplied agency template | **Passed** |
| T03 — Alternative Client & Audience | Adapt reporting to a different client, audience and reporting structure | **Passed** |

**T02 findings:** P09 successfully generated a downloadable Word (.docx) report for GlowCo Skincare. The document preview showed the four required sections, campaign performance figures, action updates, navy and teal branding, agency logo placeholder and footer. This demonstrated output-format adaptation beyond editable chat drafts. Full document editability and content should be confirmed in Word.

**T03 findings:** P09 generated a Harper & Co monthly report using the supplied four-section template and plain-language style appropriate for a small-business owner. It accurately reported 50 verified attributed purchases, preserved advertising metrics and included all four action updates. Unverified revenue, ROAS and unsupported growth claims were excluded. However, a final summary repeated outstanding actions and implied consideration of recommendations that had not been approved.

**Overall validation finding:** Both tests passed their primary validation objectives. P09 v1.2 demonstrated flexibility across report formats, client audiences and agency templates while maintaining evidence-based reporting. Minor repetition and unsupported next-step summaries remain possible and require human review.

**Remaining limitations:** Word document editability and full formatting compliance require inspection in the target application. Account Manager verification and P10 review remain necessary before client distribution.

**Evidence:**
qkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/test-data/WF04-client-reporting-followup/client-report-additional-tests.md)
- [T02 & T03 — Additional Test Outputs](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P09/v1.2-additional-tests-output.md)

## Related Prompts & Navigation
- **Previous:** [P08 — Action Follow-Up Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/04-client-reporting-followup/P08-action-follow-up-reviewer.md)
- **Next:** [P10 — Report Evidence & Compliance Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md)
- **Workflow:** [WF04 — Client Reporting & Follow-Up](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF04-client-reporting-followup.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
