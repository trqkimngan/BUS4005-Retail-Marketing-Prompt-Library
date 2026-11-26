
# P09 — Client Report Generator

**Workflow:** WF04 — Client Reporting & Follow-Up  
**Step:** 2 of 3 | **User:** Account Manager  
**Current version:** v1.0 | **Status:** Initial Draft — Testing Pending  
**Updated:** 26 November 2026

## 1. Prompt Text (Current Version: v1.0)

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

Tone:
Professional, clear and appropriate to the intended audience.

Reporting Brief:
[REPORTING_BRIEF]

Client Reporting Preferences (enter "None" if unavailable):
[REPORT_PREFERENCES]
```

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Client/account records | Yes |
| `[REPORTING_BRIEF]` | Campaign details, reporting period, verified metrics, reviewed insights, confirmed action updates, required content and known limitations | Approved campaign results, analyst-reviewed findings, action records and Account Manager | Yes |
| `[REPORT_PREFERENCES]` | Target audience, preferred length, report structure or template, presentation style and output format | Client reporting requirements or Account Manager | Enter `None` if unavailable |

**Input guidance:** Provide one structured reporting brief containing the campaign's reporting period, verified performance results, reviewed insights, confirmed action updates and applicable reporting requirements. Clearly identify unverified or prohibited metrics and material limitations.

**Reporting preferences:** Specify the intended audience, report length, existing template, preferred emphasis and output format where available. If no preferences are supplied, enter `None`. The default is a concise, client-friendly report presented as an editable chat draft. Requested file formats (such as DOCX, PPTX or PDF) depend on the capabilities of the AI tool.

**Evidence handling:** P09 transforms supplied, verified information into a client-facing narrative. It does not independently validate campaign data, establish causes or confirm action completion. Any uncertainties must remain appropriately qualified.

P09 is **standalone**: complete outputs from P05–P08 are not required. A structured, analyst-reviewed reporting brief is sufficient.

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
| Integration possibility | Could connect with reporting datasets, document templates and supported document-generation tools |
| Estimated time saving | Illustrative ~60% (50 min manual drafting → 20 min AI-assisted, including human review) |

**Human-in-the-loop role:** AI prepares an audience-adapted report draft. The Account Manager checks factual accuracy, client relevance, reporting requirements and presentation before approving the final communication. P10 provides a separate evidence and compliance review.

**Illustrative time saving:** Assuming 24 client reports per month, saving 30 minutes per report could represent approximately **144 hours annually**. These figures are assumptions, not measured results. They exclude data verification, detailed investigation and client approval delays.

**Business value:** Faster preparation of tailored reports, more accessible explanations of marketing results and reduced manual drafting effort.

## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Invented or altered performance figures | High | Misleading client decisions | Use verified metrics and preserve supplied values |
| Unsupported insights or causal claims | High | Incorrect performance interpretation | Use analyst-reviewed evidence and avoid invented explanations |
| Omitted or unverified information | High | Incomplete or misleading reporting | Follow mandatory requirements and disclose material limitations |
| Incorrect action updates or commitments | High | Misrepresentation of client commitments | Include confirmed actions only |
| Inappropriate audience adaptation | Medium | Misunderstanding or loss of important detail | Follow client preferences without removing essential qualifications |
| Cross-client information exposure | High | Confidentiality and privacy breaches | Restrict reporting to the named client's records |
| Unsupported export capabilities | Medium | Requested document format may not be available | Provide an editable chat draft when file generation is unsupported |
| Overreliance on AI-generated reports | High | Errors may reach clients | Require P10 review and Account Manager approval |

**Overall risk:** Medium–High without appropriate safeguards, particularly when reports contain sensitive information or influence client decisions. Grounded inputs, independent review and human approval reduce these risks.

**Operational boundary:** P09 cannot independently verify source data, establish unsupported explanations, approve campaign changes, create commitments or distribute final reports.

## 6. Version History & Audit Log

| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial audience-adaptive report generator with template guidance, evidence-to-narrative transformation and flexible output presentation | Testing pending | To be documented after baseline testing |

### v1.0 — Initial Draft

**Date:** 26 November 2026

**Purpose:** Create a reusable prompt that converts verified marketing information into a client-friendly report adapted to different audiences, templates and presentation preferences.

**Complete prompt:** See Section 1 — Prompt Text (Current Version: v1.0).

**Test:** T01 — GlowCo Skincare Client Performance Report (planned).

**Observed result:** Testing pending.

**Lesson learned:** To be documented after testing.

**Potential refinement:** If baseline testing reveals omitted information, unsupported interpretations or poor audience adaptation, evaluate whether a brief, visible report self-check improves completeness and accuracy. Compare results using the same reporting brief.

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Test P09 using a synthetic GlowCo Skincare reporting brief containing verified campaign results, analyst-reviewed insights, confirmed action updates, mandatory reporting requirements and known limitations. Evaluate whether the model produces an accurate, client-appropriate report while following the supplied audience, template and format preferences.

**Platform:** ChatGPT  
**Scenario:** T01 — GlowCo Skincare Client Performance Report  
**Inputs:** Synthetic reporting brief and client reporting preferences — to be prepared.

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

| Criterion | v1.0 (/5) |
|---|---:|
| Metric and factual accuracy | Pending |
| Evidence-grounded interpretation | Pending |
| Reporting completeness | Pending |
| Audience adaptation | Pending |
| Template and constraint compliance | Pending |
| Actionability and usability | Pending |
| **Overall average (/5)** | **Pending** |

**v1.0 findings:** Testing pending.

**Overall finding:** To be documented after baseline evaluation.

**Evidence:** Test data and original AI-generated output will be linked after testing.

## Related Prompts & Navigation

- **Previous:** [P08 — Action Follow-Up Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/04-client-reporting-followup/P08-action-follow-up-reviewer.md)
- **Next:** [P10 — Report Evidence & Compliance Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md)
- **Workflow:** [WF04 — Client Reporting & Follow-Up](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF04-client-reporting-followup.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
