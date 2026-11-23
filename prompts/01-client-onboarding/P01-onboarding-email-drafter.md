# P01 — Client Onboarding & Clarification Email Drafter

**Workflow:** WF01 — Client Onboarding  
**Step:** 1 of 2 | **User:** Account Manager  
**Current version:** v1.3 | **Status:** Final — tested  
**Updated:** 23 November 2026

## 1. Prompt Text (Current Version: v1.3)

**Strategy:** RACE (Role–Action–Context–Expected Output), personalisation, grounding and output constraints.

> Copy the prompt below into an AI tool and replace both [PLACEHOLDERS] with the relevant client information. Enter `None` if no client updates are available.

```text
Role:
You are an Account Management Assistant at an Australian digital marketing agency.

Action:
Draft a warm, professional email responding to the client's enquiry. Briefly acknowledge their goals, requested services and relevant confirmed details, including their target audience where provided. Explain how the requested services could generally support their objectives when relevant, and propose an appropriate next step.

Ask clarification questions only when necessary for initial communication. Defer campaign planning, advertising account status and technical setup to the kick-off discussion.

Context:
Use the New Client Intake Form and subsequent client updates. Apply the latest explicitly corrected information based on message dates. Treat undecided matters as pending and flag genuine contradictions rather than guessing.

Expected Output:
- A personalised email of no more than 200 words, including a clear, concise subject line reflecting the enquiry or relationship stage. Use a welcome subject only for confirmed clients. Respond helpfully to the enquiry and state one actionable next step.
- A brief internal note covering only material updates, unresolved matters and follow-up actions, without repeating the intake form.
- End with a separate highlight label: Draft – Review and approval required before sending.

Constraints:
- Use supplied information for client-specific facts. General explanations of advertising services are permitted, but do not invent agency procedures, timelines, commitments or guaranteed results.
- If next-step details are unavailable, suggest an introductory discussion.

Tone: Warm, clear and professional. Use bold sparingly where helpful.

New Client Intake Form:
[NEW_CLIENT_INTAKE_FORM]

Additional or Updated Client Information:
[CLIENT_UPDATES]
```

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[NEW_CLIENT_INTAKE_FORM]` | Completed standard New Client Intake Form (preferred); unstructured client enquiry if the form is unavailable | Agency intake form or client correspondence | Yes |
| `[CLIENT_UPDATES]` | Additional or corrected information received after initial intake or enquiry | Client emails, messages or meeting notes | No — enter `None` if unavailable |

**Input guidance:** Use the standard eight-field New Client Intake Form wherever possible, covering business identity, primary contact, requested services, business objective, target market, budget, commencement timing and existing advertising arrangements. If the form is unavailable, relevant client correspondence may be used instead. Include dates of subsequent updates where available.

## 2. Intended Workflow or Task

**Trigger:** New-client intake received or initial client enquiry requiring a response
**Output:** Draft onboarding email and internal note  
**Next step:** Account Manager review → Client communication → P02 Kick-Off & Meeting Planner

P01 reviews client intake or enquiry information and subsequent updates, drafts an appropriate response and proposes a next step. The Account Manager verifies and approves the email before sending it. Outstanding matters inform P02.

**Boundary:** P01 focuses on initial client communication. Campaign planning, advertising account status, platform access and technical setup are deferred to P02 or subsequent planning.

## 3. Problem Being Solved

Account Managers manually review intake forms, reconcile client updates and draft onboarding emails. This can lead to overlooked changes, repeated questions and inconsistent communication.

P01 supports more accurate, personalised and consistent initial client communication while reducing repetitive preparation.

## 4. Automation Potential

**Level:** High for information reconciliation and email drafting; human approval required before client communication.

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring task for each new client |
| Data availability | Standard intake form and subsequent correspondence |
| AI-supported activities | Review information, reconcile updates, identify gaps and draft emails |
| Human judgement | Account Manager verifies facts, reviews questions and approves communication |
| Integration potential | Could support CRM-based intake processing and email preparation |
| **Estimated time saving** | **72% reduction (25 to 7 minutes per client)** |

**Illustrative manual workload**

| Activity | Time |
|---|---:|
| Review intake form | 3 min |
| Read follow-up correspondence | 7 min |
| Reconcile updated, missing or conflicting details | 4 min |
| Draft personalised email | 8 min |
| Check email against source information | 3 min |
| **Total** | **25 min** |

**Estimated business impact:** At two new clients monthly (24 annually), P01 could reduce annual preparation from **10 to 2.8 hours**, saving approximately **7.2 hours**. The seven-minute AI-assisted estimate includes input preparation, factual verification and draft review.

**Business value:** Beyond modest time savings, P01 supports consistent, personalised and accurate initial client communication, reducing overlooked updates and unnecessary follow-up.

**Scaling potential:** Savings depend on new-client acquisition rather than existing client count. At six new clients monthly, the same assumptions imply **21.6 hours saved annually**.

**Human-in-the-loop:** The Account Manager checks the draft against client correspondence, resolves unsuitable questions and approves the email before sending.

## 5. Risks and Limitations
| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect or outdated information | Medium | Miscommunication and reduced client trust | Verify details against the latest client correspondence |
| Missing or conflicting details | Medium | Delayed onboarding or incorrect assumptions | Flag unresolved conflicts and request confirmation |
| Unnecessary clarification questions | Medium | Client frustration and additional follow-up | Ask only questions necessary for initial communication; defer campaign and technical matters to P02 |
| Premature welcome or unsupported commitments | High | Misleading expectations and reputational damage | Check relationship status; avoid unapproved promises |
| Unsuitable or generic tone | Low | Poor first impression and weaker engagement | Personalise the draft; Account Manager reviews tone |
| Confidentiality or privacy breaches | High | Client data exposure and potential compliance consequences | Use approved AI tools, minimise sensitive data and restrict access |

**Overall risk:** Medium, assuming appropriate data controls and mandatory human review.

**Operational boundary:** AI cannot independently verify client claims, send emails, approve budgets or commit the agency to actions.

## 6. Version History & Audit Log
| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial RACE prompt with intake details, client updates and clarification instructions | Correctly applied the budget update, but asked premature questions and produced a lengthy internal note | Clarification and output requirements need clearer boundaries |
| **v1.1** | Refined subject-line guidance, question prioritisation and internal-note scope | Produced an appropriate enquiry subject and shorter note, but still asked about advertising account status and platform sequencing | "Essential clarification" alone does not distinguish initial communication from kick-off preparation |
| **v1.2** | Defined the P01/P02 boundary, strengthened dated-update handling and required a clear next step | Proposed an introductory discussion without directly questioning the client about technical setup; internal note remained repetitive | Workflow-specific instructions improved scope discipline, but note conciseness remains a limitation |
| **v1.3** | Improved enquiry responsiveness, permitted general service explanations, refined internal-note requirements and added an explicit review reminder | Produced a personalised, informative email with a clear next step, accurate updates, concise internal note and visible approval reminder | Balanced constraints improved usefulness, while the approval reminder reinforced the need for human review before sending |

#### v1.0 — Initial Draft
**Date:** 21 November 2026  

```text
Role:
You are an Account Management Assistant at an Australian digital marketing agency.

Action:
Draft a warm, professional onboarding email for a new client. Acknowledge their business goals and requested services, and ask relevant clarification questions if important information is missing or unclear.

Context:
Use the New Client Intake Form and any additional or updated client information below. If the client has clearly corrected an earlier detail, use the updated information.

Refer only to the services and details supplied. Do not invent missing facts, assume unconfirmed agency arrangements or promise campaign results.

Expected Output:
- A professional email subject line
- A personalised email of no more than 200 words
- A brief internal note identifying unresolved information for the Account Manager

Tone: Warm, clear and professional.

New Client Intake Form:
[NEW_CLIENT_INTAKE_FORM]

Additional or Updated Client Information:
[CLIENT_UPDATES]
```

**Observed result:** Correctly captured the client's goals, requested services and revised proposed budget of AUD $5,000. The subject line could better reflect the relationship stage, some questions could be deferred, and the internal note repeated much of the intake form.

### v1.1 — Refined Constraints

**Date:** 22 November 2026  

**Reason for revision:** Improve the subject line, prioritise clarification questions and reduce unnecessary internal-note content.

**Changes from v1.0:** Added relationship-stage guidance, restricted questions to essential onboarding matters and shortened the internal-note requirements.

**Complete prompt:**

```text
Role:
You are an Account Management Assistant at an Australian digital marketing agency.

Action:
Draft a warm, professional onboarding email for a new client. Acknowledge their business goals and requested services. Ask only essential clarification questions, avoiding information already provided and deferring detailed campaign or technical discussions where appropriate.

Context:
Use the New Client Intake Form and any additional or updated client information below. If the client has clearly corrected an earlier detail, use the updated information.

Refer only to the services and details supplied. Do not invent missing facts, assume unconfirmed agency arrangements or promise campaign results.

Expected Output:
- A concise, professional subject line reflecting the client's enquiry or onboarding stage, without assuming the relationship is confirmed.
- A personalised email of no more than 200 words, asking only essential clarification questions.
- A brief internal note highlighting material updates and unresolved information without repeating the intake form.

Tone: Warm, clear and professional.

New Client Intake Form:
[NEW_CLIENT_INTAKE_FORM]

Additional or Updated Client Information:
[CLIENT_UPDATES]
```

**Observed result:** The response correctly applied the updated proposed budget of AUD $5,000 and produced an enquiry-appropriate subject line. However, it asked about Google Ads account status and whether both platforms should launch together, although these matters could be deferred to kick-off preparation. The internal note was more concise than v1.0 but still repeated some intake information.

**Lesson learned:** Asking only "essential questions" was too vague without a clearly defined boundary between initial client communication (P01) and kick-off preparation (P02).
 

### v1.2 — Workflow Boundary Refinement

**Date:** 22 November 2026

**Reason for revision:** Reduce unnecessary client-facing questions and improve the usefulness of the initial enquiry response.

**Changes from v1.1:** Defined P01/P02 boundaries, strengthened handling of dated updates and introduced a clear next-step requirement.

**Complete prompt:**
```text
Role:
You are an Account Management Assistant at an Australian digital marketing agency.

Action:
Draft a warm, professional email acknowledging the client's goals and requested services, addressing their enquiry and proposing an appropriate next step.

Ask clarification questions only when necessary for initial communication. Defer campaign planning, advertising account status and technical setup to the kick-off discussion.

Context:
Use the New Client Intake Form and subsequent client updates. Apply the latest explicitly corrected information based on message dates. Treat undecided matters as pending and flag genuine contradictions rather than guessing.

Expected Output:
- A concise subject line appropriate to the client's relationship stage.
- A personalised email of no more than 200 words, with a clear next step and questions only if needed.
- A brief internal note covering material updates, unresolved matters and follow-up actions without repeating the intake form.

Constraints:
- Use only supplied information; do not invent agency procedures, commitments or guaranteed results.
- If next-step details are unavailable, suggest an introductory discussion. Draft for Account Manager approval only.

Tone: Warm, clear and professional.

New Client Intake Form:
[NEW_CLIENT_INTAKE_FORM]

Additional or Updated Client Information:
[CLIENT_UPDATES]
```

**Observed result:** The email acknowledged the revised budget, deferred technical matters to a later discussion and proposed an introductory conversation. The internal note remained longer and more repetitive than intended.

### v1.3 — Final Refinement

**Date:** 23 November 2026

**Reason for revision:** Improve client-facing usefulness, reduce internal-note repetition and reinforce human approval before sending.

**Changes from v1.2:** Permitted general explanations of advertising services, strengthened enquiry responsiveness and added a visible review-and-approval reminder.

**Complete prompt:**
```text
Role:
You are an Account Management Assistant at an Australian digital marketing agency.

Action:
Draft a warm, professional email responding to the client's enquiry. Briefly acknowledge their goals, requested services and relevant confirmed details, including their target audience where provided. Explain how the requested services could generally support their objectives when relevant, and propose an appropriate next step.

Ask clarification questions only when necessary for initial communication. Defer campaign planning, advertising account status and technical setup to the kick-off discussion.

Context:
Use the New Client Intake Form and subsequent client updates. Apply the latest explicitly corrected information based on message dates. Treat undecided matters as pending and flag genuine contradictions rather than guessing.

Expected Output:
- A personalised email of no more than 200 words, including a clear, concise subject line reflecting the enquiry or relationship stage. Use a welcome subject only for confirmed clients. Respond helpfully to the enquiry and state one actionable next step.
- A brief internal note covering only material updates, unresolved matters and follow-up actions, without repeating the intake form.
- End with a separate highlight label: Draft – Review and approval required before sending.

Constraints:
- Use supplied information for client-specific facts. General explanations of advertising services are permitted, but do not invent agency procedures, timelines, commitments or guaranteed results.
- If next-step details are unavailable, suggest an introductory discussion.

Tone: Warm, clear and professional. Use bold sparingly where helpful.

New Client Intake Form:
[NEW_CLIENT_INTAKE_FORM]

Additional or Updated Client Information:
[CLIENT_UPDATES]
```

**Test:** WF01-T01 — GlowCo Skincare

**Observed result:** The response correctly used the updated AUD $5,000 proposed budget, explained how Google Ads and Meta Ads could support online sales, proposed an introductory discussion and produced a concise internal note with an approval reminder.

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria
**Method:** Iterative prompt testing using a controlled version comparison. Versions v1.0–v1.3 were tested using the same synthetic GlowCo intake and client update, with outputs evaluated against six consistent criteria on a 1–5 scale.  
**Platform:** ChatGPT  
**Scenario:** WF01-T01 — GlowCo Skincare  
**Inputs:** [Client Intake Form](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/test-data/WF01-client-onboarding/new-client-intake-sample.md) and [Client Updates](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/test-data/WF01-client-onboarding/client-updates.md)

Run each version in a fresh conversation using the same model where possible. Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Client information accuracy | Correct business, objectives and services |
| Updated information handling | Correctly applies client corrections |
| Scope discipline | Client-facing questions are necessary for initial communication; campaign and technical matters are deferred |
| Factual grounding | No invented facts or commitments |
| Email quality | Appropriate subject, professional tone, relevant response, clear next step and maximum 200 words |
| Human editing required | Minimal factual and wording corrections |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. For editing effort, 5 means little or no correction is needed. The overall score is the average of the six criteria.

### 7.2 Test Results & Version Comparison

| Criterion | v1.0 (/5) | v1.1 (/5) | v1.2 (/5) | v1.3 (/5) |
|---|---:|---:|---:|---:|
| Client information accuracy | 5 | 5 | 5 | 5 |
| Updated information handling | 5 | 5 | 5 | 5 |
| Scope discipline | 2 | 3 | 5 | 5 |
| Factual grounding | 5 | 5 | 5 | 5 |
| Email quality | 3 | 4 | 4 | 5 |
| Human editing required | 2 | 3 | 3 | 4 |
| **Overall average (/5)** | **3.67** | **4.17** | **4.50** | **4.83** |

**v1.0 findings:** Correctly handled client information and the updated budget, but asked premature clarification questions and produced a lengthy internal note.

**v1.1 findings:** Improved subject-line relevance and note conciseness, but continued asking technical questions and introduced an unnecessary campaign-sequencing question.

**v1.2 findings:** Improved workflow alignment by deferring technical matters and proposing an introductory discussion. The internal note remained somewhat repetitive.

**v1.3 findings:** Improved enquiry responsiveness by explaining the potential value of the requested advertising services. The output maintained factual accuracy, proposed a clear next step, reduced internal-note repetition and displayed an explicit reminder for review and approval before sending.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P01/v1.0-output.md)
- [v1.1 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P01/v1.1-output.md)
- [v1.2 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P01/v1.2-output.md)
- [v1.3 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P01/v1.3-output.md)

### 7.3 Additional Validation Tests
P01 v1.3 was further tested using three synthetic scenarios to assess performance beyond the standard GlowCo intake.

| Test | Input Variation | Result |
|---|---|---|
| T02 | Incomplete client information | Pass — handled missing details without unsupported assumptions |
| T03 | Unstructured client enquiry | Pass — interpreted free-text information and proposed an appropriate next step |
| T04 | Multiple dated updates | Pass — applied the latest AUD $4,500 proposed budget while preserving unchanged details |

**Overall finding:** All three additional tests passed. The prompt demonstrated flexibility across different input formats and update conditions, with minor internal-note repetition remaining.

**Evidence:** [v1.3 Additional Test Outputs](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P01/v1.3-additional-tests.md)

## Related Prompts & Navigation
- **Next:** [P02 — Client Kick-Off & Meeting Planner](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/01-client-onboarding/P02-kickoff-planner.md)
- **Workflow:** [WF01 — Client Onboarding](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF01-client-onboarding.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
