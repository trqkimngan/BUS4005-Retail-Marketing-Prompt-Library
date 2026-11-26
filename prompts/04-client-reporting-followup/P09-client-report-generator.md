
# P09 — Client Report Generator

**Workflow:** WF04 — Client Reporting & Follow-Up  
**Step:** 2 of 3 | **User:** Account Manager  
**Current version:** v1.1 | **Status:** Refinement — Testing Pending  
**Updated:** 26 November 2026

## 1. Prompt Text (Current Version: v1.1)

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
| **v1.0** | Initial audience-adaptive report generator with agency-template guidance, evidence grounding and flexible output presentation | Produced an accurate, well-formatted report, but exceeded the preferred length and repeated information (4.50/5) | Accurate and professional formatting alone do not guarantee a concise client-ready report |
| **v1.1** | Strengthened conciseness and output boundaries; introduced explicit `[OUTPUT_FORMAT]` control | Testing pending | Evaluate whether clearer format instructions improve deliverable usability while preserving factual accuracy |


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


**Test:** T01 — GlowCo Skincare Client Performance Report, using the same dataset and reporting preferences as v1.0.

**Observed result:** Testing pending.

**Lesson learned:** To be documented after testing.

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

| Criterion | v1.0 (/5) | v1.1 (/5) |
|---|---:|---:|
| Metric and factual accuracy | 5 | Pending |
| Evidence-grounded interpretation | 5 | Pending |
| Reporting completeness | 5 | Pending |
| Audience adaptation | 4 | Pending |
| Template and constraint compliance | 4 | Pending |
| Actionability and usability | 4 | Pending |
| **Overall average (/5)** | **4.50** | **Pending** |

**v1.0 findings:** The prompt accurately transformed verified GlowCo Skincare campaign data into a professional client report. It preserved all verified figures, interpreted channel performance without unsupported claims, included all five action updates and disclosed unverified sales metrics. The output followed the agency's four-section template and displayed a professional, readable layout. However, the report exceeded the preferred length, repeated findings and limitations, and included an unnecessary internal quality-check section.

**v1.1 findings:** Testing pending.

**Overall finding:** The v1.0 baseline achieved 4.50/5, demonstrating strong factual accuracy, evidence grounding and agency-template compliance. Improvements are needed in conciseness, information prioritisation and client-facing output control.

**Lesson learned:** Accurate reporting and professional formatting do not automatically produce a concise client-ready deliverable. Clear length and output-boundary instructions are needed to improve usability without sacrificing accuracy.

**Evidence:**
- [P09 Client Report Test Data](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/test-data/WF04-client-reporting-followup/client-report-data.md)
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P09/v1.0-output.md)


## Related Prompts & Navigation

- **Previous:** [P08 — Action Follow-Up Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/04-client-reporting-followup/P08-action-follow-up-reviewer.md)
- **Next:** [P10 — Report Evidence & Compliance Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md)
- **Workflow:** [WF04 — Client Reporting & Follow-Up](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF04-client-reporting-followup.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
