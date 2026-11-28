# Main Assessment Report — AI Prompt Library for Digital Marketing Agency Operations

> **BUS4005 | Assessment 1 — Prompt Library & Consultancy Pitch**  
> **Student:** Quy Kim Ngan Tran  
> **Business field:** Digital Marketing Agency Operations  
> **Organisation type:** Small-to-medium Australian digital marketing agency  
> **Model tested on:** OpenAI GPT-5.6 Luna
> **Last updated:** 28 November 2026  
> **Supporting portfolio:** [GitHub Repository](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library)


## Table of Contents

1. [Business Context & Purpose](#1-business-context--purpose)
2. [Proposed AI Solution & Prompt Library Design](#2-proposed-ai-solution--prompt-library-design)
3. [Structured Ten-Prompt Library](#3-structured-ten-prompt-library)
4. [Iterative Testing & Evaluation](#4-iterative-testing--evaluation)
5. [Business Value & Automation Potential](#5-business-value--automation-potential)
6. [Risks, Governance & Human Oversight](#6-risks-governance--human-oversight)
7. [Implementation Recommendation & Conclusion](#7-implementation-recommendation--conclusion)
8. [References](#references)


## 1. Introduction

Delivering effective digital marketing requires more than campaign strategy and creative execution. Behind every client engagement are recurring tasks involving information clarification, campaign assessment, performance interpretation and reporting (Wildali, 2025). Although essential to service delivery, these activities consume staff time that could otherwise be directed towards strategic and client-focused work. Generative AI offers opportunities to streamline such activities and improve marketing productivity (Harkness et al., 2023).

Against this backdrop, this report proposes a library of **10 reusable, tested and iteratively refined AI prompts across four business workflows**, designed for a small-to-medium Australian digital marketing agency managing multiple retainer clients.

Rather than replacing professional judgement, the proposed solution integrates AI-assisted drafting, analysis and verification into existing business processes to improve operational efficiency, consistency and evidence-based decision-making while retaining human oversight and accountability.


### 2.1 Solution Overview

The proposed library supports three complementary capabilities across the digital marketing client-service lifecycle: **generation, analysis and verification**. Its ten prompts can operate independently or through structured prompt chaining, enabling reviewed outputs to inform subsequent tasks.

Reusable input placeholders, business-specific constraints and structured output requirements support consistency and adaptability across clients. The solution focuses on AI-assisted workflow automation rather than autonomous execution, retaining human verification, professional judgement and operational approval.

### 2.2 Library Summary

**Table 1. Prompt Library Summary**

| ID | Prompt | Workflow | Automation Potential | Risk Level | Status |
|---|---|---|---|---|---|
| P01 | Client Onboarding & Clarification Email Drafter | WF01 — Client Onboarding | High — information reconciliation and drafting | Medium | v1.3 — Baseline and additional tests completed |
| P02 | Client Kick-Off & Meeting Planner | WF01 — Client Onboarding | High — meeting preparation | Medium | v1.2 — Baseline and additional tests completed |
| P03 | Campaign KPI & Measurement Readiness Checker | WF02 — Campaign Planning & Changes | High — preliminary alignment and readiness checks | Medium | v1.3 — Baseline and additional tests completed |
| P04 | Campaign Change & Budget Impact Reviewer | WF02 — Campaign Planning & Changes | Medium — impact assessment and planning | High | v1.2 — Baseline and additional tests completed |
| P05 | Campaign Data Quality & Readiness Reviewer | WF03 — Campaign Monitoring & Issue Response | Medium — data-readiness assessment | Medium | v1.3 — Tested |
| P06 | Campaign Performance & Anomaly Interpreter | WF03 — Campaign Monitoring & Issue Response | High — interpretation and insight drafting | Medium | v1.3 — Tested |
| P07 | Campaign Issue Response & Escalation Planner | WF03 — Campaign Monitoring & Issue Response | Medium — issue triage and response planning | High | v1.2 — Tested |
| P08 | Action Follow-Up Reviewer | WF04 — Client Reporting & Follow-Up | Medium — action-status reconciliation | Medium | v1.2 — Tested |
| P09 | Client Report Generator | WF04 — Client Reporting & Follow-Up | High — report drafting and synthesis | High | v1.2 — Tested |
| P10 | Report Evidence & Compliance Reviewer | WF04 — Client Reporting & Follow-Up | High — evidence and requirement checking | Medium | v1.3 — Tested |

**Automation potential** reflects the extent of AI assistance and human intervention required:

- **High:** AI performs most of the intended task, subject to human verification.
- **Medium:** AI supports substantial components but requires significant human judgement or validation.
- **Low:** AI provides limited assistance, with execution remaining predominantly human-led.

**Risk level** reflects the likelihood and potential consequences of AI errors under the proposed controls:

- **High:** Significant financial, regulatory, operational or reputational consequences requiring independent verification and explicit authorisation.
- **Medium:** Potential rework, miscommunication or operational disruption requiring targeted verification and approval.
- **Low:** Minor, readily reversible consequences manageable through routine quality review.

These are qualitative, task-specific assessments rather than measured automation or risk rates. High automation potential does not imply autonomous execution.

**Supporting documentation:** [Prompts Folder](prompts).

### 2.3 Workflow Architecture & Prompt Chaining

The four workflows are organised around the digital marketing agency client-service lifecycle, connecting client requirements, campaign planning, performance monitoring and reporting. Prompt chaining enables reviewed outputs to inform subsequent tasks, supporting consistency and reducing repetitive information handling.

**Figure 1. Prompt Chaining Architecture**

```text
WF01 — CLIENT ONBOARDING
P01 (Onboarding Email) → P02 (Kick-Off Planning)

WF02 — CAMPAIGN PLANNING & CHANGES
P03 (KPI Readiness) → P04 (Change & Budget Impact)

WF03 — CAMPAIGN MONITORING & ISSUE RESPONSE
P05 (Data Readiness) → P06 (Performance Interpretation) → P07 (Issue Response)

WF04 — CLIENT REPORTING & FOLLOW-UP
P08 (Action Review) → P09 (Report Generation) → P10 (Compliance Review)
```

**Workflow relationships:** The workflows represent a connected client-service lifecycle, where confirmed client requirements inform campaign planning, verified performance findings support reporting, and reporting outcomes inform future campaign decisions.

**Operational boundaries:** Prompts can operate independently or sequentially, depending on business needs and input availability. Information transfers are subject to human verification, while data validation, authoritative calculations, operational decisions and approvals remain outside autonomous AI execution.

**Supporting documentation:** [Workflow Folder](workflows) — detailed process maps, triggers, conditional logic, responsibilities and human approval checkpoints.
### 2.4 Prompting Strategies & Design Rationale

The library adopts a structured zero-shot approach within a RACE-inspired framework (Role, Action, Context and Expected Output), combining business-specific instructions, reusable inputs and explicit constraints. Reusable persona and template patterns support consistent, task-specific responses (White et al., 2023).

| Prompting Strategy | Applicable Prompts | Application & Design Rationale |
|---|---|---|
| Role framing and contextual prompting | P01–P04 | Establishes agency-specific responsibilities and business context to produce relevant, professionally appropriate responses. |
| Reusable variables and information extraction | P01–P04 | Supports adaptation across clients and campaigns while reducing repetitive information handling. |
| Task decomposition | P01–P04 | Separates complex tasks into distinct components, improving output completeness, consistency and reviewability. |
| Structured outputs and format constraints | P01–P04 | Standardises emails, agendas, assessment tables and follow-up actions while limiting unnecessary content and editing. |
| Conditional instructions | P01–P04 | Accommodates missing information, pending decisions and alternative workflow conditions without unsupported assumptions. |
| Grounding and scope constraints | P01–P04 | Reduces hallucination, unsupported forecasts and unauthorised commitments by defining evidence and decision boundaries. |
| Fixed taxonomies and evidence-status labels | P03, P04 | Standardises KPI classifications and distinguishes confirmed, potential and unconfirmed impacts to support consistent assessment. |
| Human-reviewed prompt chaining | P01 → P02; P03 → P04 (conditional) | Reuses verified information across complementary tasks while limiting the propagation of AI-generated errors. |
| Prioritisation and action constraints | P02, P04 | Prioritises decision dependencies and critical follow-ups while defining action ownership or limiting recommendations to improve operational usefulness. |


## 3. Structured Ten-Prompt Library

This section presents the ten final tested prompts, organised by business workflow. Each entry documents the prompt text, intended task, operational problem, automation potential and associated risks. Detailed version histories, testing evidence and supporting analysis are provided in the individual prompt documentation.

### WF01 — Client Onboarding

**Workflow documentation:** [WF01 — Client Onboarding](workflows/WF01-client-onboarding.md)

### 3.1. P01 — Client Onboarding & Clarification Email Drafter
**Final version:** v1.3  
**Workflow:** WF01 — Client Onboarding  
**Prompt documentation:** [P01 — Full Documentation & Evaluation](prompts/01-client-onboarding/P01-onboarding-email-drafter.md)

#### 01. Prompt Text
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
**Placeholders & Input Requirements**

| Placeholder | Source | Required |
|---|---|---|
| `[NEW_CLIENT_INTAKE_FORM]` | Client intake form or unstructured enquiry | Yes |
| `[CLIENT_UPDATES]` | Subsequent emails, messages or meeting notes | Optional — enter `None` if unavailable |

Include dates for subsequent client updates to support accurate information reconciliation.

#### 02. Intended Workflow or Task

P01 is **Step 1 of 2** in WF01 — Client Onboarding.

- **Trigger:** New-client enquiry, intake submission or subsequent client update.
- **Actor:** Account Manager — verifies, approves and sends the communication.
- **Timing:** During initial client communication and subsequent pre-kick-off exchanges.
- **Output:** Personalised email draft and concise internal note.
- **Next step:** Reviewed and updated client information informs [P02 — Client Kick-Off & Meeting Planner](prompts/01-client-onboarding/P02-kickoff-planner.md) following engagement confirmation.

**Workflow sequence:**

```text
Client enquiry / intake / updates → [P01 runs] → Account Manager review
                                               ├─ Approved email sent
                                               └─ Reviewed internal note → [P02, upon engagement confirmation]
```

P01 reconciles client information, responds to enquiries and identifies outstanding matters, supporting consistent and personalised onboarding communication.

**Workflow boundary:** Campaign planning, advertising account status, platform access and technical setup are deferred to kick-off or subsequent campaign planning.

#### 03. Problem Being Solved

Manual client information review, requirement reconciliation and personalised email preparation are time-consuming activities, requiring an estimated **25 minutes per substantive communication**. With AI-assisted drafting and human verification, preparation time could decrease to **10 minutes — a 60% reduction**.
For an illustrative agency handling six prospective clients monthly, with four substantive communications per prospect, this represents **72 hours of potential annual time savings**, equivalent to **AUD $3,600 in labour capacity**.
Beyond efficiency, inconsistent communication creates client relationship and service delivery risks. Overlooked requirements, outdated information and unnecessary clarification exchanges may delay onboarding, undermine client confidence and create avoidable rework during campaign planning.

**Pain points addressed:**
- Repetitive administrative work that reduces capacity for strategic and client-facing activities.
- Overlooked client updates and conflicting requirements.
- Inconsistent communication quality and internal documentation.
- Delayed responses and unnecessary clarification exchanges.

P01 standardises information handling and communication preparation while retaining client-specific personalisation, supporting faster onboarding, stronger client relationships and more reliable downstream campaign planning.
#### 04. Automation Potential

**Level: High** — Information reconciliation, email drafting and internal-note preparation are repetitive, language-based tasks suitable for substantial AI assistance. Research demonstrates productivity and quality improvements in AI-assisted professional writing (Noy & Zhang, 2023).

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring client enquiries and follow-up communications |
| Data availability | Client intake forms, correspondence and subsequent updates |
| AI-supported activities | Information reconciliation, gap identification, email drafting and internal-note preparation |
| Human judgement | Verification of client details, tone, clarification questions and commitments |
| Integration potential | CRM-based enquiry processing and email preparation |
| Estimated time saving | 60% — from 25 to 10 minutes per communication, including human review |

**Human-in-the-loop role:** The Account Manager verifies client information, reviews the email and internal note, resolves outstanding matters and approves communication before sending.

**Scaling potential:** At 24 communications monthly (288 annually), estimated preparation decreases from 120 to 48 hours, potentially saving **72 staff hours annually**, equivalent to **AUD $3,600 in labour capacity** at an illustrative rate of $50 per hour. Reusable inputs and potential CRM integration enable consistent application as client volumes increase.

**Business value:** Reduced administrative workload, faster client responses, improved communication consistency and increased capacity for client relationship management and strategic activities.

**Success measures:** Preparation time, factual correction rate and client response turnaround.


#### 05. Risks and Limitations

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

#### 06. Version History & Audit Log
**Full development history:** [P01 Version History & Audit Log](prompts/01-client-onboarding/P01-onboarding-email-drafter.md#6-version-history--audit-log).
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired structure | Accurate client information; premature questions and repetitive notes | Define clarification and output boundaries |
| v1.1 | Refined subject, questions and note requirements | Improved relevance and conciseness; technical questions remained | Constraints require workflow-specific boundaries |
| v1.2 | Defined workflow boundaries and strengthened update handling | Improved scope discipline and next-step guidance; note repetition remained | Task decomposition improves workflow alignment |
| **v1.3 (Final)** | Improved enquiry responsiveness, note requirements and approval safeguards | More informative, accurate and concise output | Balance factual grounding, usability and human oversight |

#### 07. Testing & Evaluation Results

**Method:** Comparative testing using identical synthetic client inputs (WF01-T01 — GlowCo Skincare) and six evaluation criteria rated on a 1–5 scale.

| Criterion | v1.0 | v1.1 | v1.2 | v1.3 |
|---|---:|---:|---:|---:|
| Client information accuracy | 5 | 5 | 5 | 5 |
| Updated information handling | 5 | 5 | 5 | 5 |
| Scope discipline | 2 | 3 | 5 | 5 |
| Factual grounding | 5 | 5 | 5 | 5 |
| Email quality | 3 | 4 | 4 | 5 |
| Human editing required | 2 | 3 | 3 | 4 |
| **Overall average (/5)** | **3.67** | **4.17** | **4.50** | **4.83** |

**Key findings:** Explicit workflow boundaries improved scope discipline from 2 to 5/5, while refined output requirements improved email quality from 3 to 5/5 and reduced editing requirements.

**Additional validation:** v1.3 passed all **three additional tests** covering incomplete client information, unstructured enquiries and multiple dated updates.

**Final version selection:** v1.3 achieved the highest baseline score (4.83/5), demonstrating improved quality and adaptability.

**Testing limitations:** Minor internal-note repetition remains. Synthetic testing does not establish production reliability or measured operational savings.


### 3.2. P02 — Client Kick-Off & Meeting Planner

**Final version:** v1.2  
**Workflow:** WF01 — Client Onboarding  
**Prompt documentation:** [P02 — Full Documentation & Evaluation](prompts/01-client-onboarding/P02-kickoff-planner.md)

#### 01. Prompt Text

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with relevant client and meeting information. Enter `None` if no standard agency agenda is available.

```text
Role:
You are an Account Management Assistant at an Australian digital marketing agency.

Action:
Prepare a [MEETING_MINUTES]-minute kick-off meeting plan for [CLIENT_NAME], scheduled for [MEETING_DATE]. Identify discussion priorities, organise the agenda and propose follow-up actions.

Context:
Use the internal onboarding note and consider the meeting attendees: [ATTENDEES].

Adapt the standard agency agenda if provided. Otherwise, create a suitable agenda.

Expected Output:
1. Discussion Priorities
- Identify and prioritise outstanding questions based on their importance and impact on next steps.
- Briefly state why each matters and who can provide information or approve decisions.
- Distinguish matters that block specific subsequent activities from other discussion topics.
2. Meeting Agenda
- Provide a timed agenda that fits the scheduled meeting duration, including topics, durations and meeting leads.
- Include 2–3 concise, client-specific talking points under each agenda item.
- Briefly explain significant adjustments to the standard agenda.
3. Proposed Follow-Up Actions
- Provide a table with actions, one accountable owner per action and proposed due dates.
- Distinguish responsibility for coordinating approval from authority to grant it. Do not assume an approval process that has not been supplied.
- Use deadlines stated in the supplied information; otherwise, write "To agree".
- End with a separate highlight label: Draft – Review and approval required before use.

Constraints:
- Use only supplied information; do not invent facts, approvals, deadlines or commitments.
- Keep unresolved decisions visible, including matters requiring absent decision-makers.
- Do not develop a campaign strategy or recommend advertising tactics.
- Refer to the standard agency agenda without repeating its document metadata.
- Keep the output within 550 words; avoid repeating details across sections.

Tone:
Professional, concise and action-oriented.

Internal Onboarding Note:
[INTERNAL_NOTE]

Standard Agency Agenda:
[STANDARD_AGENDA]
```

**Placeholders & Input Requirements**

| Placeholder | Source | Required |
|---|---|---|
| `[CLIENT_NAME]` | Client onboarding records | Yes |
| `[MEETING_DATE]` | Meeting invitation | Yes |
| `[MEETING_MINUTES]` | Scheduled meeting duration | Yes |
| `[ATTENDEES]` | Meeting invitation and known participant responsibilities | Yes |
| `[INTERNAL_NOTE]` | Reviewed and updated P01 internal note | Yes |
| `[STANDARD_AGENDA]` | Agency meeting template | Optional — enter `None` if unavailable |

Reuse the reviewed P01 internal note, incorporating material developments following client confirmation, meeting details and known approval responsibilities.

#### 02. Intended Workflow or Task

P02 is **Step 2 of 2** in WF01 — Client Onboarding.

- **Trigger:** Confirmed client engagement requiring kick-off meeting preparation.
- **Actor:** Account Manager — verifies and approves the meeting plan.
- **Timing:** After engagement confirmation and before the kick-off meeting.
- **Output:** Prioritised discussion items, timed agenda and proposed follow-up actions.
- **Next step:** Confirmed meeting decisions, requirements and actions inform WF02 — Campaign Planning & Changes, including P03 where KPI assessment is required.

**Workflow sequence:**

```text
Reviewed onboarding note + Meeting details → [P02 runs] → Account Manager review
                                                        → Approved meeting plan
                                                        → Kick-off → Campaign preparation
```

P02 converts onboarding information into a client-specific meeting plan, ensuring critical decisions, approval dependencies and follow-up responsibilities are identified before campaign preparation.

**Workflow boundary:** P02 supports meeting preparation and follow-up planning. Campaign strategy, advertising execution and formal client approvals remain outside its scope.

#### 03. Problem Being Solved

Manual review of onboarding information, identification of outstanding decisions and preparation of client-specific meeting agendas require an estimated **45 minutes per kick-off meeting**. With AI-assisted preparation and human verification, this could decrease to **15 minutes — approximately a 67% reduction**.

For an illustrative agency onboarding six clients monthly, this represents **36 hours of potential annual time savings**, equivalent to **AUD $1,800 in labour capacity**.

Beyond efficiency, inadequate kick-off preparation creates coordination and service delivery risks. Overlooked approval dependencies, unresolved client requirements and unclear action ownership may delay campaign preparation, increase rework and weaken accountability.

**Pain points addressed:**

- Repetitive information review and meeting preparation.
- Generic agendas that overlook client-specific priorities.
- Unresolved decisions and unclear approval responsibilities.
- Ambiguous follow-up actions that delay campaign preparation.

P02 standardises meeting preparation while adapting priorities and actions to individual client requirements, supporting focused discussions, clearer accountability and a more reliable transition to campaign planning.

#### 04. Automation Potential

**Level: High** — Meeting preparation involves recurring information synthesis, prioritisation and document-generation tasks supported by existing onboarding records and structured agenda requirements. Research demonstrates that generative AI can improve productivity and output quality in suitable knowledge-based tasks (Kalyan et al., 2026).

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring preparation for each confirmed client kick-off |
| Data availability | Reviewed onboarding notes, meeting details and agency agenda templates |
| AI-supported activities | Discussion prioritisation, agenda adaptation and follow-up planning |
| Human judgement | Verification of priorities, timing, responsibilities and approval authority |
| Integration potential | CRM records, meeting templates and task-management systems |
| Estimated time saving | 67% — from 45 to 15 minutes per meeting, including human review |

**Human-in-the-loop role:** The Account Manager verifies discussion priorities, agenda timing, decision dependencies and proposed actions before approving the meeting plan. Actual decisions, responsibilities and commitments are confirmed during or after the meeting.

**Scaling potential:** At six kick-off meetings monthly (72 annually), estimated preparation decreases from 54 to 18 hours, potentially saving **36 staff hours annually**, equivalent to **AUD $1,800 in labour capacity** at an illustrative rate of $50 per hour. Reusable meeting templates and potential CRM integration support consistent preparation as client volumes increase.

**Business value:** Faster meeting preparation, more focused client discussions, clearer action accountability and reduced risk of campaign preparation delays. Released staff capacity can support client relationship management and strategic campaign planning.

**Success measures:** Preparation time, agenda completeness, action ownership accuracy and unresolved critical actions following kick-off.

#### 05. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect or outdated information | Medium | Misaligned discussion priorities | Verify against the latest onboarding information |
| Outstanding requirements overlooked | Medium | Additional follow-up and campaign preparation delays | Confirm that critical requirements and dependencies are included |
| Unconfirmed approval authority | Medium | Incorrect decision responsibilities or approval assumptions | Verify participants' roles and decision authority |
| Unrealistic agenda timing | Low | Inefficient discussions or incomplete agenda coverage | Review time allocation against the meeting duration |
| Unsupported actions or deadlines | Medium | Unclear accountability and unrealistic expectations | Verify proposed owners and source-supported deadlines |
| Privacy and confidentiality | Medium | Unauthorised exposure of client information | Minimise sensitive inputs, restrict access and use approved AI tools (OAIC, 2024) |

**Overall risk rating: Medium** — suitable for substantial AI assistance, subject to approved data-handling controls, factual verification and mandatory Account Manager approval.

**Operational boundary:** AI prepares meeting plans and proposes follow-up actions; it does not make client decisions, confirm approval authority, authorise expenditure or commit meeting participants to actions.

#### 06. Version History & Audit Log

**Full development history:** [P02 Version History & Audit Log](prompts/01-client-onboarding/P02-kickoff-planner.md#6-version-history--audit-log).

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired structure for meeting preparation | Relevant agenda and decision awareness; unclear priorities and action ownership | Define prioritisation and accountability requirements |
| v1.1 | Added prioritisation, ownership, deadline guidance and output constraints | Improved decision awareness and accountability; limited talking points and unsupported deadlines remained | Balance conciseness with practical guidance and factual grounding |
| **v1.2 (Final)** | Refined talking points, deadline grounding, approval boundaries and review safeguards | Improved agenda usability, action accountability and deadline accuracy | Explicit decision boundaries and structured outputs improve operational usefulness |

#### 07. Testing & Evaluation Results

**Method:** Comparative testing using a consistent synthetic client scenario (WF01 — GlowCo Skincare Kick-Off) and six evaluation criteria rated on a 1–5 scale, accounting for minor test-data refinements.

| Criterion | v1.0 | v1.1 | v1.2 |
|---|---:|---:|---:|
| Client information accuracy | 4 | 5 | 5 |
| Discussion relevance | 4 | 5 | 5 |
| Agenda quality | 4 | 4 | 5 |
| Decision awareness | 4 | 5 | 5 |
| Actionability | 3 | 4 | 5 |
| Human editing required | 3 | 4 | 4 |
| **Overall average (/5)** | **3.67** | **4.50** | **4.83** |

**Key findings:** Clearer prioritisation and approval boundaries improved decision awareness from 4 to 5/5, while single accountable owners and source-grounded deadlines improved actionability from 3 to 5/5.

**Additional validation:** v1.2 passed both additional tests covering incomplete onboarding information and the absence of a standard agency agenda.

**Final version selection:** v1.2 achieved the highest baseline score (4.83/5), demonstrating improved agenda quality, accountability and adaptability.

### WF02 — Campaign Planning & Changes

**Workflow documentation:** [WF02 — Campaign Planning & Changes](workflows/WF02-campaign-planning.md)

### 3.3 P03 — Campaign KPI & Measurement Readiness Checker

**Final version:** v1.3  
**Workflow:** WF02 — Campaign Planning & Changes

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P03 — Full Prompt Documentation, Version History & Evaluation](prompts/02-campaign-planning/P03-kpi-alignment.md)

---

### 3.4 P04 — Campaign Change & Budget Impact Reviewer

**Final version:** v1.2  
**Workflow:** WF02 — Campaign Planning & Changes

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P04 — Full Prompt Documentation, Version History & Evaluation](prompts/02-campaign-planning/P04-budget-impact-planner.md)

---

### WF03 — Campaign Monitoring & Issue Response

**Workflow documentation:** [WF03 — Campaign Monitoring & Issue Response](workflows/WF03-campaign-monitoring.md)

### 3.5 P05 — Campaign Data Quality & Readiness Reviewer

**Final version:** v1.3  
**Workflow:** WF03 — Campaign Monitoring & Issue Response

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P05 — Full Prompt Documentation, Version History & Evaluation](prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md)

---

### 3.6 P06 — Campaign Performance & Anomaly Interpreter

**Final version:** v1.3  
**Workflow:** WF03 — Campaign Monitoring & Issue Response

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P06 — Full Prompt Documentation, Version History & Evaluation](prompts/03-campaign-monitoring/P06-performance-interpreter.md)

---

### 3.7 P07 — Campaign Issue Response & Escalation Planner

**Final version:** v1.2  
**Workflow:** WF03 — Campaign Monitoring & Issue Response

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P07 — Full Prompt Documentation, Version History & Evaluation](prompts/03-campaign-monitoring/P07-issue-escalation-planner.md)

---

### WF04 — Client Reporting & Follow-Up

**Workflow documentation:** [WF04 — Client Reporting & Follow-Up](workflows/WF04-client-reporting-followup.md)

### 3.8 P08 — Action Follow-Up Reviewer

**Final version:** v1.2  
**Workflow:** WF04 — Client Reporting & Follow-Up

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P08 — Full Prompt Documentation, Version History & Evaluation](prompts/04-client-reporting-followup/P08-action-followup-reviewer.md)

---

### 3.9 P09 — Client Report Generator

**Final version:** v1.2  
**Workflow:** WF04 — Client Reporting & Follow-Up

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P09 — Full Prompt Documentation, Version History & Evaluation](prompts/04-client-reporting-followup/P09-client-report-generator.md)

---

### 3.10 P10 — Report Evidence & Compliance Reviewer

**Final version:** v1.3  
**Workflow:** WF04 — Client Reporting & Follow-Up

#### 01. Prompt Text

#### 02. Intended Workflow or Task

#### 03. Problem Being Solved

#### 04. Automation Potential

#### 05. Risks and Limitations

**Supporting evidence:** [P10 — Full Prompt Documentation, Version History & Evaluation](prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md)

---

## 4. Iterative Testing & Evaluation

### 4.1 Testing & Evaluation Methodology

<!-- Explain the testing environment, model, synthetic scenarios, reference answers, evaluation criteria, scoring methods and iterative refinement process. -->

### 4.2 Consolidated Iteration Results

| Prompt | Versions Tested | Key Refinement | Observed Effect | Lesson Learned |
|---|---|---|---|---|
| P01 | | | | |
| P02 | | | | |
| P03 | | | | |
| P04 | | | | |
| P05 | | | | |
| P06 | | | | |
| P07 | | | | |
| P08 | | | | |
| P09 | | | | |
| P10 | | | | |

### 4.3 Additional Testing & Validation

| Prompt | Additional Test Scenario | Evaluation Focus | Observed Result |
|---|---|---|---|
| | | | |

<!-- Summarise additional testing conducted beyond the baseline scenarios, including adaptability, missing information, alternative client requirements and exception handling. -->

### 4.4 Key Findings & Remaining Limitations

<!-- Critically evaluate observed improvements, effective prompting techniques, remaining weaknesses and implications for business use. -->

**Supporting evidence:**

- [Prompt Index & Audit Log](prompts/README.md)
- [Recorded AI Outputs & Evaluation Evidence](evaluations/)
- [Synthetic Test Data & Reference Answers](test-data/)

---

## 5. Business Value & Automation Potential

### 5.1 Operational & Strategic Value

| Workflow | Expected Operational Benefit | Expected Strategic Benefit |
|---|---|---|
| WF01 — Client Onboarding | | |
| WF02 — Campaign Planning & Changes | | |
| WF03 — Campaign Monitoring & Issue Response | | |
| WF04 — Client Reporting & Follow-Up | | |

### 5.2 Estimated Workload & Efficiency Opportunity

| Workflow | Workload Assumptions | Estimated Annual Workload | AI-Assisted Opportunity |
|---|---|---:|---|
| WF01 — Client Onboarding | | | |
| WF02 — Campaign Planning & Changes | | | |
| WF03 — Campaign Monitoring & Issue Response | | | |
| WF04 — Client Reporting & Follow-Up | | | |
| **Total** | | | |

<!-- Distinguish illustrative workload estimates, potential efficiency improvements and actual observed testing results. -->

### 5.3 Business Success Measures

| Business Objective | Proposed Performance Measure | Evaluation Approach |
|---|---|---|
| Operational efficiency | | |
| Output accuracy | | |
| Process consistency | | |
| Reduced rework | | |
| Staff usability | | |
| Responsible AI use | | |

**Supporting evidence:** [Research & Evidence](research/README.md)

---

## 6. Risks, Governance & Human Oversight

### 6.1 Cross-Workflow Risks & Mitigations

| Risk | Potential Business Consequence | Mitigation & Governance Control |
|---|---|---|
| Hallucination and unsupported claims | | |
| Incomplete or unreliable inputs | | |
| Client confidentiality and privacy | | |
| Overreliance on AI | | |
| Unauthorised commitments or operational actions | | |
| Inconsistent outputs | | |

### 6.2 Human Responsibilities & Approval Boundaries

| Workflow | Responsible Role | AI-Assisted Responsibilities | Human Approval Boundary |
|---|---|---|---|
| WF01 — Client Onboarding | Account Manager | | |
| WF02 — Campaign Planning & Changes | Digital Marketing Specialist | | |
| WF03 — Campaign Monitoring & Issue Response | Marketing Analyst / Digital Marketing Specialist | | |
| WF04 — Client Reporting & Follow-Up | Account Manager | | |

### 6.3 Solution Limitations

<!-- Discuss synthetic testing limitations, model variability, input dependencies, manual information transfer, integration requirements and the distinction between a tested prompt library and a production-ready automated system. -->

**Supporting documentation:** [Workflow Overview & Individual Workflow Guides](workflows/README.md)

---

## 7. Implementation Recommendation & Conclusion

### 7.1 Implementation Recommendation

| Stage | Recommended Action | Evaluation & Decision Criteria |
|---|---|---|
| Stage 1 — Controlled Pilot | | |
| Stage 2 — Evaluation & Refinement | | |
| Stage 3 — Conditional Scaling | | |

<!-- Recommend an appropriate adoption approach, considering business value, implementation readiness, human oversight and remaining risks. -->

### 7.2 Conclusion

<!-- Summarise the proposed solution, observed evaluation findings, business value, limitations and final recommendation. -->

---

## References

<!-- Insert verified APA 7 references in alphabetical order. Ensure every listed source corresponds to an in-text citation. -->

<!-- Reference categories:
- Digital marketing agency operations and industry context
- Business workload assumptions and operational challenges
- Prompt engineering frameworks and techniques
- Generative AI evaluation and model limitations
- AI governance, privacy and responsible use
- AI adoption and implementation
-->

**Supporting research documentation:** [Research & Evidence](research/README.md)
