# P01 — Client Onboarding & Clarification Email Drafter

**Workflow:** WF01 — Client Onboarding  
**Step:** 1 of 2 | **User:** Account Manager  
**Current version:** v1.3 | **Status:** Final — baseline and additional tests completed  
**Updated:** 28 November 2026

## 1. Prompt Text (Current Version: v1.3)
**Prompting strategies:** RACE-inspired structure, role framing, personalisation, grounding constraints, conditional instructions and structured outputs.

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

### Placeholders & Input Requirements

| Placeholder | Input | Source | Required |
|---|---|---|---|
| `[NEW_CLIENT_INTAKE_FORM]` | Client intake form or unstructured enquiry | Intake form or client correspondence | Yes |
| `[CLIENT_UPDATES]` | Additional or corrected client information | Emails, messages or meeting notes | No — enter `None` if unavailable |

**Input guidance:** Use the standard eight-field intake form where available, including business identity, contact details, requested services, objectives, target market, budget, commencement timing and existing advertising arrangements. Include dates for subsequent updates.

## 2. Intended Workflow or Task

**Trigger:** New-client enquiry, intake submission or subsequent client update.  
**User:** Account Manager.  
**Output:** Personalised email draft and internal note.

P01 reconciles client information, drafts appropriate responses and identifies outstanding matters. The Account Manager verifies and approves communication before sending, with reviewed information supporting [P02 — Client Kick-Off & Meeting Planner](P02-kickoff-planner.md).

**Workflow boundary:** Campaign planning, advertising account status, platform access and technical setup are deferred to kick-off or subsequent planning.

## 3. Problem Being Solved

Account Managers manually review client intake forms and correspondence, reconcile updated requirements, draft personalised emails and maintain internal notes.

For an illustrative agency handling six prospective clients monthly, with an average of four substantive communications per prospect and 25 minutes of preparation per communication, these activities represent approximately **120 hours of annual administrative workload**.

**Pain points addressed:**

- Repetitive information review and email preparation.
- Overlooked client updates, missing details and conflicting requirements.
- Inconsistent client communication and internal documentation.
- Delayed responses and unnecessary clarification exchanges.

P01 standardises these activities while retaining client-specific personalisation.
## 4. Automation Potential

**Level: High** — Information reconciliation, email drafting and internal-note preparation are repetitive, language-based tasks supported by reusable inputs and structured outputs. Generative AI can improve efficiency and quality in professional writing tasks (Puran Parsani, 2024).

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring client enquiries and follow-up communications |
| Data availability | Client intake forms, correspondence and subsequent updates |
| AI-supported activities | Information reconciliation, gap identification, email drafting and internal-note preparation |
| Human judgement | Verification of client details, tone, clarification questions and commitments |
| Integration potential | CRM-based enquiry processing and email preparation |
| Estimated time saving | 60% — from 25 to 10 minutes per communication, including human review |

**Human-in-the-loop role:** The Account Manager verifies client information, reviews the generated email and internal note, and approves communication before sending.

**Scaling potential:** At 24 communications monthly (288 annually), estimated preparation decreases from 120 to 48 hours, potentially saving **72 hours annually**.

**Business value:** Reduced administrative workload, faster responses, consistent communication and increased capacity for client relationship management.
*Workload and time-saving figures are illustrative estimates, including input preparation and human review. Actual savings require operational pilot validation.*
## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect or outdated information | Medium | Miscommunication and reduced client trust | Verify details against the latest correspondence |
| Missing or conflicting information | Medium | Incorrect assumptions and onboarding delays | Flag unresolved details for human clarification |
| Unnecessary clarification questions | Low | Additional communication and client frustration | Restrict questions to initial communication; defer technical matters to P02 |
| Premature welcome or unsupported commitments | Medium | Misleading client expectations | Confirm relationship status and remove unapproved commitments |
| Generic or unsuitable tone | Low | Weaker client engagement | Apply personalisation and review tone before sending |
| Privacy and confidentiality | Medium | Unauthorised exposure of client information | Minimise sensitive inputs, restrict access and use approved AI tools |

**Overall risk rating: Medium** — suitable for substantial AI assistance, subject to approved data-handling controls, factual verification and mandatory Account Manager approval.

**Operational boundary:** AI prepares drafts and identifies outstanding matters; it does not independently verify client claims, send emails or authorise commitments.

## 6. Version History & Audit Log

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired structure for client communication | Accurate information handling; premature questions and lengthy notes | Define clarification and output boundaries |
| v1.1 | Refined subject, questions and note requirements | Improved relevance and conciseness; technical questions remained | General constraints require workflow-specific boundaries |
| v1.2 | Defined workflow boundaries and strengthened update handling | Improved scope discipline and next-step guidance; note repetition remained | Task decomposition improves workflow alignment |
| **v1.3 (Final)** | Improved enquiry responsiveness, note requirements and approval safeguards | More informative, accurate and concise output | Balance factual constraints, usability and human oversight |

### v1.0 — Initial Draft

**Date:** 21 November 2026  
**Initial design:** RACE-inspired structure with client inputs, clarification instructions and defined outputs.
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
**Observed result:** Correctly applied the revised AUD $5,000 budget and captured client objectives. However, premature clarification questions, an unsuitable subject line and repetitive internal notes reduced usability.

### v1.1 — Refined Constraints

**Date:** 22 November 2026  
**Changes from v1.0:** Added relationship-stage subject guidance, restricted clarification questions and refined internal-note requirements.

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
**Observed result:** Improved subject relevance and note conciseness while retaining accurate client information. Unnecessary questions about advertising account status and campaign sequencing remained.

### v1.2 — Workflow Boundary Refinement

**Date:** 22 November 2026  
**Changes from v1.1:** Defined P01/P02 boundaries, strengthened dated-update handling and introduced a clear next-step requirement.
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

**Observed result:** Correctly applied client updates, deferred technical matters and proposed an introductory discussion. Internal-note repetition remained.

### v1.3 — Final Refinement

**Date:** 23 November 2026
**Changes from v1.2:** Permitted general service explanations, improved enquiry responsiveness, refined internal-note requirements and added an explicit approval reminder.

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
**Observed result:** Correctly applied the revised AUD $5,000 budget, explained the relevance of Google Ads and Meta Ads, proposed a clear next step and produced a more concise internal note with an approval reminder.

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Iterative comparative testing using identical synthetic client inputs and six consistent evaluation criteria to identify weaknesses and assess improvements across versions v1.0–v1.3.  
**Platform:** ChatGPT  
**Baseline scenario:** WF01-T01 — GlowCo Skincare  
**Test inputs:** [Client Intake Form](../../test-data/WF01-client-onboarding/new-client-intake-sample.md) and [Client Updates](../../test-data/WF01-client-onboarding/client-updates.md).

| Criterion | Evaluation Focus |
|---|---|
| Client information accuracy | Correct business details, objectives and services |
| Updated information handling | Correct application of client corrections |
| Scope discipline | Necessary clarification questions and appropriate workflow boundaries |
| Factual grounding | No invented facts or commitments |
| Email quality | Appropriate subject, tone, relevance, next step and 200-word limit |
| Human editing required | Extent of factual and wording corrections |

**Scoring:** 1 = Poor; 2 = Fair; 3 = Satisfactory; 4 = Good; 5 = Excellent. Higher editing scores indicate fewer required corrections. Overall scores represent the mean of all six criteria.

### 7.2 Test Results & Version Comparison

| Criterion | v1.0 | v1.1 | v1.2 | v1.3 |
|---|---:|---:|---:|---:|
| Client information accuracy | 5 | 5 | 5 | 5 |
| Updated information handling | 5 | 5 | 5 | 5 |
| Scope discipline | 2 | 3 | 5 | 5 |
| Factual grounding | 5 | 5 | 5 | 5 |
| Email quality | 3 | 4 | 4 | 5 |
| Human editing required | 2 | 3 | 3 | 4 |
| **Overall average (/5)** | **3.67** | **4.17** | **4.50** | **4.83** |

**Key findings:**

- **Workflow alignment:** Explicit workflow boundaries improved scope discipline from 2 to 5/5.
- **Output quality:** Email quality improved from 3 to 5/5, with fewer required corrections.
- **Factual consistency:** Information accuracy, update handling and factual grounding remained at 5/5 across tested versions.

**Recorded outputs:** [P01 Evaluation Evidence](../../evaluations/P01/).

### 7.3 Additional Validation Tests

P01 v1.3 was tested against three additional synthetic scenarios to assess adaptability beyond the baseline case.

| Test | Input Variation | Result |
|---|---|---|
| T02 | Incomplete client information | Pass — handled missing details without unsupported assumptions |
| T03 | Unstructured client enquiry | Pass — interpreted free-text inputs and proposed an appropriate next step |
| T04 | Multiple dated updates | Pass — applied the latest AUD $4,500 proposed budget while preserving unchanged details |

**Overall finding:** All three tests passed, demonstrating adaptability across input formats and update conditions. Minor internal-note repetition remained.

**Final version selection:** v1.3 achieved the highest baseline score (4.83/5) and passed all three additional validation tests.

**Testing limitation:** Synthetic scenario results do not establish production reliability or measured operational savings.

**Evidence:** [Additional Test Outputs](../../evaluations/P01/v1.3-additional-tests-output.md).

## Related Prompts & Navigation
- **Next prompt:** [P02 — Client Kick-Off & Meeting Planner](P02-kickoff-planner.md)
- **Workflow:** [WF01 — Client Onboarding](../../workflows/WF01-client-onboarding.md)
- **Audit log:** [Prompt Index & Audit Log](../README.md)
- **Library:** [Repository Overview](../../README.md)
- **Main report:** [Main Assessment Report](../../main-report-prompt-library.md)
