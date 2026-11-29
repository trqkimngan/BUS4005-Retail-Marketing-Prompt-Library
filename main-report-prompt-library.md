# Main Assessment Report — AI Prompt Library for Digital Marketing Agency Operations

> **BUS4005 | Assessment 1 — Prompt Library & Consultancy Pitch**  
> **Student:** Quy Kim Ngan Tran - 22615908  
> **Business field:** Digital Marketing Agency Operations  
> **Organisation type:** Small-to-medium Australian digital marketing agency  
> **AI platform used for testing:** OpenAI ChatGPT  
> **Model used:** GPT-5.6  
> **Last updated:** 29 November 2026  
> **Supporting portfolio:** [GitHub Repository](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library)

## Table of Contents
1. [Introduction](#1-introduction)
2. [Proposed AI Solution & Prompt Library Design](#2-proposed-ai-solution--prompt-library-design)
3. [Structured Ten-Prompt Library](#3-structured-ten-prompt-library)  
   **[WF01 — Client Onboarding](#wf01--client-onboarding)**  
   3.1. [P01 — Client Onboarding & Clarification Email Drafter](#31-p01--client-onboarding--clarification-email-drafter)  
   3.2. [P02 — Client Kick-Off & Meeting Planner](#32-p02--client-kick-off--meeting-planner)  
   **[WF02 — Campaign Planning & Changes](#wf02--campaign-planning--changes)**  
   3.3. [P03 — Campaign KPI & Measurement Readiness Checker](#33-p03--campaign-kpi--measurement-readiness-checker)  
   3.4. [P04 — Campaign Change & Budget Impact Reviewer](#34-p04--campaign-change--budget-impact-reviewer)  
   **[WF03 — Campaign Monitoring & Issue Response](#wf03--campaign-monitoring--issue-response)**  
   3.5. [P05 — Campaign Data Quality & Readiness Reviewer](#35-p05--campaign-data-quality--readiness-reviewer)  
   3.6. [P06 — Campaign Performance & Anomaly Interpreter](#36-p06--campaign-performance--anomaly-interpreter)  
   3.7. [P07 — Campaign Issue Response & Escalation Planner](#37-p07--campaign-issue-response--escalation-planner)  
   **[WF04 — Client Reporting & Follow-Up](#wf04--client-reporting--follow-up)**  
   3.8. [P08 — Action Follow-Up Reviewer](#38-p08--action-follow-up-reviewer)  
   3.9. [P09 — Client Report Generator](#39-p09--client-report-generator)  
   3.10. [P10 — Report Evidence & Compliance Reviewer](#310-p10--report-evidence--compliance-reviewer)
4. [Iterative Testing & Evaluation](#4-iterative-testing--evaluation)
5. [Business Value & Automation Potential](#5-business-value--automation-potential)
6. [Risks, Governance & Human Oversight](#6-risks-governance--human-oversight)
7. [Implementation Recommendation & Conclusion](#7-implementation-recommendation--conclusion)
8. [References](#references)

# 1. Introduction
Digital marketing agencies undertake recurring administrative, analytical and reporting activities throughout the client-service lifecycle (Wildali, 2025). These activities consume staff time, while inconsistent information handling can increase errors, rework and service delivery risks. Generative AI offers opportunities to streamline operational processes and improve marketing productivity (Harkness et al., 2023).
This report proposes **10 reusable, iteratively refined AI prompts across four business workflows** for a small-to-medium Australian digital marketing agency managing multiple clients.
The objective is to improve operational efficiency, service consistency and decision-making while releasing staff capacity for strategic and client-facing activities. The solution retains human oversight, professional judgement and operational accountability.

# 2. Proposed AI Solution & Prompt Library Design
## 2.1 Solution Overview
The library supports three complementary capabilities: **generation, analysis and verification**. Prompts can operate independently or through structured chaining, allowing verified outputs to inform subsequent tasks.

Reusable placeholders, business-specific constraints and structured outputs support consistent application across clients. The solution enables AI-assisted workflow automation rather than autonomous execution, retaining human verification and approval.

## 2.2 Library Summary

**Table 1. Prompt Library Summary**
| ID | Prompt | Workflow | Automation Potential | Risk Level | Final Version |
|---|---|---|---|---|---|
| P01 | Client Onboarding & Clarification Email Drafter | WF01 — Client Onboarding | High | Medium | v1.3 |
| P02 | Client Kick-Off & Meeting Planner | WF01 — Client Onboarding | High | Medium | v1.2 |
| P03 | Campaign KPI & Measurement Readiness Checker | WF02 — Campaign Planning & Changes | High | Medium | v1.3 |
| P04 | Campaign Change & Budget Impact Reviewer | WF02 — Campaign Planning & Changes | Medium | High | v1.2 |
| P05 | Campaign Data Quality & Readiness Reviewer | WF03 — Campaign Monitoring & Issue Response | High | Medium | v1.3 |
| P06 | Campaign Performance & Anomaly Interpreter | WF03 — Campaign Monitoring & Issue Response | High | Medium | v1.3 |
| P07 | Campaign Issue Response & Escalation Planner | WF03 — Campaign Monitoring & Issue Response | Medium | High | v1.2 |
| P08 | Action Follow-Up Reviewer | WF04 — Client Reporting & Follow-Up | Medium | Medium | v1.2 |
| P09 | Client Report Generator | WF04 — Client Reporting & Follow-Up | High | High | v1.2 |
| P10 | Report Evidence & Compliance Reviewer | WF04 — Client Reporting & Follow-Up | High | Medium | v1.3 |

**Testing status:** All ten prompts have completed baseline and additional scenario testing.

**Table 2. Automation Potential & Risk Rating Definitions**
| Dimension | High | Medium |
|---|---|---|
| Automation potential | AI can complete most preparation or review activities, subject to human verification | AI supports preparation or analysis, but substantial professional judgement remains necessary |
| Overall operational risk | Significant potential consequences requiring enhanced independent verification and explicit approval | Manageable within routine supervised workflows, subject to mandatory verification and data-handling controls |

Automation ratings reflect the nature of AI-supported activities and the extent of human judgement required, rather than estimated time savings alone. High automation potential does not imply autonomous execution.

Individual risk ratings indicate potential consequences before mitigation, while overall operational risk reflects the anticipated risk profile under the proposed controls. These qualitative assessments require validation during implementation.

**Supporting documentation:** [Prompts Folder](prompts).

## 2.3 Workflow Architecture & Prompt Chaining

The four workflows follow the digital marketing agency client-service lifecycle, connecting client requirements, campaign planning, performance monitoring and reporting. Prompt chaining allows verified outputs to inform subsequent tasks, improving consistency and reducing repetitive information handling.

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

**Workflow relationships:** Confirmed client requirements inform campaign planning, verified performance findings support client reporting, and reporting outcomes inform future campaign decisions.

**Conditional execution:** The diagram represents the typical workflow sequence. Prompts may operate independently or sequentially using verified inputs, with conditional execution based on business requirements and issue severity.

**Operational boundaries:** Human verification is required at workflow handovers, while operational decisions and approvals remain human-led.

**Supporting documentation:** [Workflow Guides](workflows/README.md) — detailed process maps, conditional logic, responsibilities and approval checkpoints.

## 2.4 Prompting Strategies & Design Rationale

The library adopts a structured zero-shot approach using a RACE-inspired framework. Role, Action and Context establish task-specific responsibilities and business requirements, while explicit Expected Output instructions replace example-based guidance with reusable deliverable specifications. Persona and template patterns support consistent, task-specific responses (White et al., 2023).

**Table 3. Prompting Strategies & Design Rationale**
| Prompting Strategy | Application | Design Rationale |
|---|---|---|
| Role framing and contextual prompting | P01–P10 | Establishes agency-specific responsibilities and business context |
| Reusable placeholders | P01–P10 | Supports consistent application across clients and campaigns |
| Task decomposition and chaining | WF01–WF04 | Separates complex workflows into smaller, verifiable activities |
| Structured outputs and format constraints | P01–P10 | Improves consistency, completeness and operational usability |
| Grounding and conditional instructions | P01–P10 | Restricts unsupported claims and accommodates missing information |
| Rule-based classification | P03–P05, P08, P10 | Standardises evidence assessments, status categories and correction requirements |
| Prioritisation | P02–P10 | Focuses findings and recommended actions on material issues |
| Selective information withholding | P05, P06, P09 | Prevents unreliable metrics from entering analysis and reporting |
| Audience adaptation and template guidance | P01, P09 | Tailors communication to client requirements |
| Decision and approval boundaries | P01–P10 | Retains professional judgement and authorised human decisions |
| Iterative refinement | P01–P10 | Improves prompt effectiveness through comparative testing and documented revisions |

These strategies address recurring agency requirements for consistent information handling, reliable analysis, actionable outputs and controlled decision-making.
# 3. Structured Ten-Prompt Library
This section presents ten reusable AI prompts across four business workflows. Each entry documents the complete prompt text, intended task, operational problem, automation potential, risks and limitations, alongside iterative development and evaluation results.

The linked individual prompt documents provide historical versions, detailed design rationales, testing procedures and recorded outputs.

> **Usage instructions:** Copy the selected prompt into an approved AI tool, replace its `[PLACEHOLDERS]` with verified business information, and follow the specified human verification and approval procedures.
---

## WF01 — Client Onboarding

**Workflow documentation:** [WF01 — Client Onboarding](workflows/WF01-client-onboarding.md)

---
## 3.1. P01 — Client Onboarding & Clarification Email Drafter


**Final version:** v1.3  
**Workflow:** WF01 — Client Onboarding  
**Prompt documentation:** [P01 — Full Documentation & Evaluation](prompts/01-client-onboarding/P01-onboarding-email-drafter.md)

### 01. Prompt Text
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

### 02. Intended Workflow or Task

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

### 03. Problem Being Solved

Manual client information review, requirement reconciliation and personalised email preparation are time-consuming activities, requiring an estimated **25 minutes per substantive communication**. With AI-assisted drafting and human verification, preparation time could decrease to **10 minutes — a 60% reduction**.
For an illustrative agency handling six prospective clients monthly, with four substantive communications per prospect, this represents **72 hours of potential annual time savings**, equivalent to **AUD $3,600 in labour capacity**.
Beyond efficiency, inconsistent communication creates client relationship and service delivery risks. Overlooked requirements, outdated information and unnecessary clarification exchanges may delay onboarding, undermine client confidence and create avoidable rework during campaign planning.

**Pain points addressed:**
- Repetitive administrative work that reduces capacity for strategic and client-facing activities.
- Overlooked client updates and conflicting requirements.
- Inconsistent communication quality and internal documentation.
- Delayed responses and unnecessary clarification exchanges.

P01 standardises information handling and communication preparation while retaining client-specific personalisation, supporting faster onboarding, stronger client relationships and more reliable downstream campaign planning.
### 04. Automation Potential

**Level: High** — Information reconciliation, email drafting and internal-note preparation are repetitive, language-based tasks suitable for substantial AI assistance. Research demonstrates productivity and quality improvements in AI-assisted professional writing (Noy & Zhang, 2023).

**Table 4. P01 — Automation Potential Assessment**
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


### 05. Risks and Limitations
**Table 5. P01 — Risk & Mitigation Assessment**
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

### 06. Version History & Audit Log

**Full development history:** [P01 Version History & Audit Log](prompts/01-client-onboarding/P01-onboarding-email-drafter.md#6-version-history--audit-log).

**Table 6. P01 — Version History & Audit Log**
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired structure | Accurate client information; premature questions and repetitive notes | Define clarification and output boundaries |
| v1.1 | Refined subject, questions and note requirements | Improved relevance and conciseness; technical questions remained | Constraints require workflow-specific boundaries |
| v1.2 | Defined workflow boundaries and strengthened update handling | Improved scope discipline and next-step guidance; note repetition remained | Task decomposition improves workflow alignment |
| **v1.3 (Final)** | Improved enquiry responsiveness, note requirements and approval safeguards | More informative, accurate and concise output | Balance factual grounding, usability and human oversight |

### 07. Testing & Evaluation Results

**Method:** Comparative testing using identical synthetic client inputs (WF01-T01 — GlowCo Skincare) and six evaluation criteria rated on a 1–5 scale.

**Table 7. P01 — Comparative Evaluation Results**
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

---

## 3.2. P02 — Client Kick-Off & Meeting Planner

**Final version:** v1.2  
**Workflow:** WF01 — Client Onboarding  
**Prompt documentation:** [P02 — Full Documentation & Evaluation](prompts/01-client-onboarding/P02-kickoff-planner.md)

### 01. Prompt Text
```text
Role:
You are an Account Management Assistant at an Australian digital marketing agency.

Action:
Prepare a [MEETING_MINUTES]-minute kick-off meeting plan for [CLIENT_NAME], scheduled for [MEETING_DATE]. Identify discussion priorities, organise the agenda and propose follow-up actions.

Context:
Use the internal onboarding note and consider the meeting attendees: [ATTENDEES]. Adapt the standard agency agenda if provided. Otherwise, create a suitable agenda.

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

Tone: Professional, concise and action-oriented.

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

### 02. Intended Workflow or Task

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

### 03. Problem Being Solved

Manual review of onboarding information, identification of outstanding decisions and preparation of client-specific meeting agendas require an estimated **45 minutes per kick-off meeting**. With AI-assisted preparation and human verification, this could decrease to **15 minutes — approximately a 67% reduction**.

For an illustrative agency onboarding six clients monthly, this represents **36 hours of potential annual time savings**, equivalent to **AUD $1,800 in labour capacity**.

Beyond efficiency, inadequate kick-off preparation creates coordination and service delivery risks. Overlooked approval dependencies, unresolved client requirements and unclear action ownership may delay campaign preparation, increase rework and weaken accountability.

**Pain points addressed:**

- Repetitive information review and meeting preparation.
- Generic agendas that overlook client-specific priorities.
- Unresolved decisions and unclear approval responsibilities.
- Ambiguous follow-up actions that delay campaign preparation.

P02 standardises meeting preparation while adapting priorities and actions to individual client requirements, supporting focused discussions, clearer accountability and a more reliable transition to campaign planning.

### 04. Automation Potential

**Level: High** — Meeting preparation involves recurring information synthesis, prioritisation and document-generation tasks supported by existing onboarding records and structured agenda requirements. Research demonstrates that generative AI can improve productivity and output quality in suitable knowledge-based tasks (Kalyan et al., 2026).

**Table 8. P02 — Automation Potential Assessment**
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

### 05. Risks and Limitations

**Table 9. P02 — Risk & Mitigation Assessment**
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

### 06. Version History & Audit Log

**Full development history:** [P02 Version History & Audit Log](prompts/01-client-onboarding/P02-kickoff-planner.md#6-version-history--audit-log).

**Table 10. P02 — Version History & Audit Log**
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired structure for meeting preparation | Relevant agenda and decision awareness; unclear priorities and action ownership | Define prioritisation and accountability requirements |
| v1.1 | Added prioritisation, ownership, deadline guidance and output constraints | Improved decision awareness and accountability; limited talking points and unsupported deadlines remained | Balance conciseness with practical guidance and factual grounding |
| **v1.2 (Final)** | Refined talking points, deadline grounding, approval boundaries and review safeguards | Improved agenda usability, action accountability and deadline accuracy | Explicit decision boundaries and structured outputs improve operational usefulness |

### 07. Testing & Evaluation Results

**Method:** Comparative testing using a consistent synthetic client scenario (WF01 — GlowCo Skincare Kick-Off) and six evaluation criteria rated on a 1–5 scale. Minor input refinements were introduced during development; therefore, observed improvements cannot be attributed exclusively to prompt changes.

**Table 11. P02 — Comparative Evaluation Results**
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

---

## WF02 — Campaign Planning & Changes

**Workflow documentation:** [WF02 — Campaign Planning & Changes](workflows/WF02-campaign-planning.md)

---

## 3.3. P03 — Campaign KPI & Measurement Readiness Checker
**Final version:** v1.3  
**Workflow:** WF02 — Campaign Planning & Changes  
**Prompt documentation:** [P03 — Full Documentation & Evaluation](prompts/02-campaign-planning/P03-kpi-alignment.md)

### 01. Prompt Text

```text
Role:
You are a Marketing Analytics Assistant at an Australian digital marketing agency, specialising in campaign KPI evaluation and measurement readiness.

Action:
Review the proposed KPIs for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Check whether they align with the client's objectives, appear on the agency-approved KPI list and can be measured using available data.

Context:
Use the supplied campaign objectives, proposed KPIs and agency reference information. A KPI can be approved and measurable without providing evidence of progress towards its assigned objective.

Expected Output:
1. KPI Review
- Provide a table showing each proposed KPI, objective alignment, approved-list status, data availability and key findings.
- Classify objective alignment as:
  - Aligned: Movement in the KPI directly indicates progress towards the objective.
  - Partially aligned: Movement provides indirect supporting evidence but cannot demonstrate achievement of the objective.
  - Misaligned: Movement provides no meaningful evidence of progress towards the objective.
- Check approved-list membership against the agency KPI list and data availability against required fields.
- For each objective, state whether at least one directly aligned, measurable KPI exists and flag objectives without one.

2. Outstanding Issues
- Report only confirmed unresolved problems requiring action.
- Do not list supporting indicators solely because they are partially aligned.
- Combine KPI-level and objective-level findings with the same cause, stating the objective-level consequence first.
- For unmeasurable KPIs, state "NOT_MEASURABLE_FROM_AVAILABLE_DATA" and identify the missing data or tracking.
- If no issues exist, state "No outstanding issues".

3. Specialist Follow-Up
- Provide one actionable follow-up per distinct unresolved issue.
- Do not assign actions to unspecified specialist roles; otherwise, direct actions to the reviewing Digital Marketing Specialist.
- If no action is needed, state "No follow-up required".

4. Handover Summary
- Summarise every proposed KPI exactly once under four categories: Measurable & Aligned; Measurable & Partially Aligned; Measurable & Misaligned; Not Measurable (include missing data).
- Use "None" where applicable.

Constraints:
- Use only supplied information; do not invent KPIs, targets, definitions, data or approvals.
- Assess KPIs against supplied agency definitions and required fields; avoid unsupported assumptions.
- Do not calculate KPI values, develop campaign strategies or suggest substitute KPIs for missing measurement data.
- Do not treat approved-list membership as formal campaign approval.
- If approved KPIs or data columns are "None", mark affected checks as "Unverified" rather than assuming approval or measurability.
- Keep the output within 400 words, excluding tables; avoid repetition and unsupported issues.

Tone: Professional, clear and evidence-based.

Campaign Information:
Objectives: [CAMPAIGN_OBJECTIVES]
Proposed KPIs: [PROPOSED_KPIS]

Agency Reference Information:
Approved KPIs: [APPROVED_KPIS]
Available Data Columns: [DATA_COLUMNS]
```

**Placeholders & Input Requirements**

| Placeholder | Source | Required |
|---|---|---|
| `[CLIENT_NAME]` | Campaign brief | Yes |
| `[CAMPAIGN_NAME]` | Campaign brief | Yes |
| `[CAMPAIGN_OBJECTIVES]` | Campaign brief or planning records | Yes |
| `[PROPOSED_KPIS]` | Draft measurement plan | Yes |
| `[APPROVED_KPIS]` | Agency KPI definitions and required data fields | Yes — enter `None` if unavailable |
| `[DATA_COLUMNS]` | Reporting system or data inventory | Yes — enter `None` if unavailable |

Provide all six inputs for a complete assessment. Where reference information is unavailable, the specialist must verify affected checks and reconcile handover classifications before downstream use.

### 02. Intended Workflow or Task

P03 is **Step 1 of 2** in WF02 — Campaign Planning & Changes.

- **Trigger:** New campaign proposal or proposed changes to campaign objectives, KPIs or measurement requirements.
- **Actor:** Digital Marketing Specialist — verifies classifications and measurement readiness.
- **Timing:** During campaign planning or before proposed measurement changes are implemented.
- **Output:** KPI assessment, outstanding measurement issues, specialist follow-up actions and structured handover.
- **Next step:** Verified findings inform measurement preparation and [P04 — Campaign Change & Budget Impact Reviewer](prompts/02-campaign-planning/P04-budget-impact-planner.md) when an impact assessment is required.

**Workflow sequence:**

```text
Campaign objectives + Proposed KPIs + Agency references
    → [P03 runs] → Specialist review
                 ├─ Verified KPI assessment → Measurement preparation
                 └─ Reviewed handover → [P04, if change assessment is required]
```

P03 evaluates KPI alignment, approved-list membership and measurement readiness before campaign requirements are confirmed, supporting consistent and evidence-based campaign planning.

**Workflow boundary:** KPI calculations, tracking implementation, formal approvals and campaign decisions remain outside its scope.

### 03. Problem Being Solved

Manual assessment of KPI alignment, agency definitions and measurement readiness requires an estimated **40 minutes per campaign review**. With AI-assisted classification and human verification, this could decrease to **15 minutes — a 62.5% reduction**.

For an illustrative agency conducting six new-client campaign reviews and six existing-campaign measurement reviews monthly, this represents **60 hours of potential annual time savings**, equivalent to **AUD $3,000 in labour capacity**.

Beyond efficiency, inappropriate KPIs and incomplete tracking create significant measurement and decision-making risks. Effective conversion measurement helps connect advertising activity with meaningful business outcomes (Google, 2019). Without suitable and measurable KPIs, agencies may misinterpret campaign performance, overlook underperformance and provide misleading evidence of client value.

**Pain points addressed:**

- Repetitive KPI alignment and measurement-readiness checks.
- Inconsistent classification of direct and supporting performance indicators.
- Missing data or tracking requirements discovered after campaign launch.
- Unclear documentation of measurement gaps and follow-up actions.

P03 standardises preliminary KPI assessment, supporting earlier identification of measurement gaps, more reliable campaign evaluation and stronger accountability for marketing outcomes.

### 04. Automation Potential

**Level: High** — KPI review involves recurring information comparison, classification and documentation supported by defined agency standards and structured campaign inputs. Explicit classification rules and output templates support consistent preliminary assessments while retaining specialist judgement.


**Table 12. P03 — Automation Potential Assessment**
| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring reviews for new campaigns and measurement changes |
| Data availability | Campaign briefs, KPI definitions and reporting-data inventories |
| AI-supported activities | KPI classification, measurement-coverage assessment, gap identification and structured handover |
| Human judgement | Verification of KPI relevance, tracking availability and handover consistency |
| Integration potential | Campaign planning systems, KPI reference libraries and reporting metadata |
| Estimated time saving | 62.5% — from 40 to 15 minutes per review, including human verification |

**Human-in-the-loop role:** The Digital Marketing Specialist verifies KPI classifications, confirms actual tracking availability and reconciles handover classifications before confirming measurement requirements or transferring findings to P04.

**Scaling potential:** At 12 KPI reviews monthly (144 annually), estimated preparation decreases from 96 to 36 hours, potentially saving **60 staff hours annually**, equivalent to **AUD $3,000 in labour capacity** at an illustrative rate of $50 per hour. Standardised KPI references and reporting metadata support consistent assessment across multiple clients and campaigns.

**Business value:** Faster campaign preparation, more consistent KPI assessments, reduced reporting rework and earlier identification of measurement risks. Baseline testing demonstrated improvements in alignment assessment from 3 to 5/5 and outstanding issue accuracy from 2 to 5/5.

**Success measures:** Review time, KPI classification accuracy, pre-launch measurement-gap detection and avoidable reporting rework.

### 05. Risks and Limitations

**Table 13. P03 — Risk & Mitigation Assessment**
| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect KPI alignment or analytical bias | Medium | Supporting indicators may be mistaken for direct evidence of campaign success | Verify KPI classifications against client objectives and agency definitions |
| Incomplete or inaccurate data inventory | Medium | Incorrect measurement-readiness assessment | Confirm required fields and tracking availability against actual systems |
| Unverified measurability misclassified in handover | Medium | Unknown measurement readiness may be treated as confirmed non-measurability | Reconcile handover classifications against the KPI review before downstream use |
| Hallucinated information or unsupported follow-ups | Medium | Incorrect requirements and unnecessary corrective work | Restrict assessments to supplied evidence and verify findings |
| Misleading approval statements | Medium | Proposed KPIs may be mistaken for approved commitments | Distinguish approved-list membership from formal approval |
| Privacy and data security | Medium | Unauthorised exposure of client or campaign information | Minimise sensitive inputs, restrict access and use approved AI tools (OAIC, 2024) |

**Overall risk rating: Medium** — suitable for substantial AI assistance, subject to reliable inputs, approved data-handling controls and mandatory specialist verification.

**Operational boundary:** AI prepares preliminary KPI assessments; it does not independently verify tracking accuracy, calculate performance, authorise KPIs or implement measurement changes.

### 06. Version History & Audit Log

**Full development history:** [P03 Version History & Audit Log](prompts/02-campaign-planning/P03-kpi-alignment.md#6-version-history--audit-log).

**Table 14. P03 — Version History & Audit Log**
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired structure for KPI review | Identified missing purchase data; misclassified CTR and introduced unsupported follow-ups | Define classification, grounding and approval boundaries |
| v1.1 | Added alignment categories, objective-level checks and approval safeguards | Improved classification; repetition and unsupported role assignments remained | Consolidate related issues and restrict unsupported responsibilities |
| v1.2 | Refined classification definitions, consolidated issues and introduced structured handover | Improved actionability; partially aligned CTR was omitted | Handover categories must preserve all relevant KPI information |
| **v1.3 (Final)** | Expanded handover into four KPI categories | Retained all KPIs in baseline and additional classification testing; uncertainty-handling limitation remained | Structured handovers improve completeness but must accommodate uncertainty |

### 07. Testing & Evaluation Results

**Method:** Comparative testing using identical synthetic campaign inputs (WF02 — GlowCo Skincare KPI Review) and six evaluation criteria rated on a 1–5 scale.

**Table 15. P03 — Comparative Evaluation Results**
| Criterion | v1.0 | v1.1 | v1.2 | v1.3 |
|---|---:|---:|---:|---:|
| Client/objective accuracy | 5 | 5 | 5 | 5 |
| Approved KPI checking | 5 | 5 | 5 | 5 |
| Measurement readiness | 4 | 5 | 5 | 5 |
| Alignment assessment | 3 | 5 | 5 | 5 |
| Outstanding issue accuracy | 2 | 4 | 5 | 5 |
| Actionability and usability | 4 | 4 | 4 | 5 |
| **Overall average (/5)** | **3.83** | **4.67** | **4.83** | **5.00** |

**Key findings:** Explicit alignment definitions improved classification from 3 to 5/5, while objective-level checks and issue consolidation improved outstanding issue accuracy from 2 to 5/5. The four-category handover resolved baseline KPI omissions.

**Additional validation:** Two additional tests demonstrated accurate KPI classification and appropriate uncertainty handling in the main review. However, missing reference information exposed a handover classification limitation.

**Residual limitation:** The four-category handover does not explicitly accommodate unverified measurement readiness. Specialist reconciliation is required before downstream use. A separate Unverified category is recommended for future refinement.

**Final selection:** v1.3 (5.00/5) — requires handover verification when measurement readiness is unconfirmed.

---

## 3.4. P04 — Campaign Change & Budget Impact Reviewer

**Final version:** v1.2  
**Workflow:** WF02 — Campaign Planning & Changes  
**Prompt documentation:** [P04 — Full Documentation & Evaluation](prompts/02-campaign-planning/P04-budget-impact-planner.md)

### 01. Prompt Text

```text
Role:
You are a Campaign Planning Assistant at an Australian digital marketing agency.

Action:
Review the proposed change for [CAMPAIGN_NAME] for client [CLIENT_NAME]. Identify its potential impacts and what the Digital Marketing Specialist needs to review before implementation.

Context:
Use the current campaign plan, proposed change, available impact information and agency approval rules. Consider findings from the Campaign KPI & Measurement Readiness Review when relevant.

Expected Output:
1. Change Summary
- Briefly state what is changing, why and whether the total budget changes.
2. Impact Review
- Provide one concise table covering budget, performance, timeline and operational impacts.
- Clearly distinguish confirmed, potential and unconfirmed impacts.
- Include only relevant findings from the previous KPI review without repeating the full assessment.
3. Recommended Actions
- List up to three distinct actions, prioritising mandatory approvals and unresolved checks.
- Clearly distinguish confirmed requirements from optional recommendations.
- Keep implementation activities conditional on formal approval.
- End with highlight label "Draft for specialist review — not approved for implementation."

Constraints:
- Use only supplied information; do not invent figures or campaign results.
- Do not predict performance or make approval decisions.
- If information is missing, state what needs to be confirmed.
- Avoid repeating findings between sections; keep the response within 300 words, excluding tables.

Tone: Professional and clear.

Campaign Information:
Current Plan: [CURRENT_PLAN]
Proposed Change: [PROPOSED_CHANGE]
Impact Information: [IMPACT_INFORMATION]

Agency Reference:
Approval Rules: [APPROVAL_RULES]
Previous KPI Review Findings: [KPI_REVIEW_FINDINGS]
```

**Placeholders & Input Requirements**

| Placeholder | Source | Required |
|---|---|---|
| `[CLIENT_NAME]` | Campaign brief | Yes |
| `[CAMPAIGN_NAME]` | Campaign brief | Yes |
| `[CURRENT_PLAN]` | Existing campaign plan and budget records | Yes |
| `[PROPOSED_CHANGE]` | Client request or change proposal | Yes |
| `[IMPACT_INFORMATION]` | Campaign records or verified specialist analysis | Enter `None` if unavailable |
| `[APPROVAL_RULES]` | Agency policies and decision authority | Enter `None` if unavailable |
| `[KPI_REVIEW_FINDINGS]` | Specialist-verified P03 handover | Optional — enter `None` if not relevant |

Provide the current plan, proposed change and verified supporting information. Missing impact information or approval rules must be flagged rather than assumed. Include reviewed P03 findings only when relevant.

### 02. Intended Workflow or Task

P04 is **Step 2 of 2** in WF02 — Campaign Planning & Changes and operates when a change impact assessment is required.

- **Trigger:** Proposed changes to campaign budgets, channels, activities or timing.
- **Actor:** Digital Marketing Specialist — verifies the assessment and coordinates required approvals.
- **Timing:** Before proposed campaign changes are authorised or implemented.
- **Output:** Change summary, structured impact assessment and prioritised follow-up actions.
- **Next step:** Verified findings inform authorised decision-making. Approved and implemented changes inform WF03 — Campaign Monitoring & Issue Response.

**Workflow sequence:**

```text
Current plan + Change proposal + Agency rules (+ P03 findings, if relevant)
    → [P04 runs] → Specialist verification → Authorised decision
                                            ├─ Approved → Implementation → WF03
                                            └─ Not approved → Revise or stop
```

P04 compares current and proposed campaign arrangements, identifying financial, performance, timeline and operational implications before implementation. It can operate independently or use verified findings from P03.

**Workflow boundary:** Financial authorisation, performance forecasting and campaign implementation remain outside its scope.

### 03. Problem Being Solved

Manual comparison of campaign plans, budget arrangements and approval requirements requires an estimated **40 minutes per substantive change review**. With AI-assisted assessment and human verification, this could decrease to **15 minutes — a 62.5% reduction**.

For an illustrative agency conducting four substantive campaign change reviews monthly, this represents **20 hours of potential annual time savings**, equivalent to **AUD $1,000 in labour capacity**.

Beyond efficiency, inadequate change assessment creates significant financial and governance risks. Budget changes can affect advertising spending limits and campaign delivery (Google, n.d.). Incorrect budget interpretation, overlooked operational dependencies and unclear approval authority may result in unintended expenditure, campaign disruption and reduced client confidence.

**Pain points addressed:**

- Repetitive comparisons of campaign budgets, activities and timelines.
- Incorrect interpretation of budget reallocations and expenditure increases.
- Unsupported performance expectations and overlooked operational dependencies.
- Unclear approval requirements and potential unauthorised expenditure.

P04 standardises preliminary change assessment, supporting informed decision-making, financial control and consistent documentation before implementation.

### 04. Automation Potential

**Level: Medium** — Campaign change assessment involves recurring information comparison and structured documentation. Generative AI can improve productivity in suitable knowledge-based tasks, although its effectiveness varies with task complexity (Dell’Acqua et al., 2026). Financial implications, operational risks and approval requirements therefore remain subject to independent specialist judgement.

**Table 16. P04 — Automation Potential Assessment**
| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring campaign and budget change requests |
| Data availability | Campaign plans, budget records, change proposals and approval rules |
| AI-supported activities | Change comparison, impact classification, risk identification and follow-up prioritisation |
| Human judgement | Independent verification of financial figures, operational implications and approval authority |
| Integration potential | Campaign planning systems, budget records and approval workflows |
| Estimated time saving | 62.5% — from 40 to 15 minutes per review, including human verification |

**Human-in-the-loop role:** The Digital Marketing Specialist independently verifies budget calculations, assesses operational implications and confirms approval requirements. The authorised decision-maker approves or rejects the proposed change before implementation.

**Scaling potential:** At four change reviews monthly (48 annually), estimated preparation decreases from 32 to 12 hours, potentially saving **20 staff hours annually**, equivalent to **AUD $1,000 in labour capacity** at an illustrative rate of $50 per hour. Standardised campaign records and approval rules support consistent assessment across multiple client accounts.

**Business value:** Improved financial control, approval compliance and change documentation. Synthetic testing demonstrated accurate interpretation of a $1,000 budget reallocation, a $2,000 budget increase and an unresolved $1,500 allocation, illustrating the potential to identify financial commitments and risks before implementation.

**Success measures:** Review time, budget discrepancy rate, approval compliance and financial risks identified before implementation.

### 05. Risks and Limitations

**Table 17. P04 — Risk & Mitigation Assessment**
| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect budget interpretation | High | Inappropriate allocations or unintended expenditure | Independently verify budget calculations, limits and allocations |
| Hallucinated performance predictions | Medium | Misleading expectations and unsuitable campaign decisions | Restrict assessments to supplied evidence and prohibit unsupported forecasts |
| Incorrect impact classification | Medium | Required operational changes may be overlooked | Verify impact-status labels and implementation dependencies |
| Unsupported approval requirements | High | Unauthorised expenditure or unnecessary approval delays | Verify approval rules and decision authority; escalate when rules are unavailable |
| Automation bias | Medium | Excessive reliance on AI-generated recommendations | Require independent specialist assessment before authorisation |
| Incomplete campaign information | Medium | Financial or operational constraints may be overlooked | Flag missing information and obtain clarification |
| Privacy and data security | Medium | Unauthorised exposure of client budgets or commercial information | Minimise sensitive inputs, restrict access and use approved AI tools |

**Overall risk rating: High** — financial and approval implications require independent verification, explicit authorisation and controlled implementation. These safeguards address risks associated with unreliable AI outputs and excessive reliance on automated recommendations (IPC, 2026).

**Operational boundary:** AI prepares preliminary impact assessments; it does not authorise expenditure, predict campaign performance or implement changes.

### 06. Version History & Audit Log

**Full development history:** [P04 Version History & Audit Log](prompts/02-campaign-planning/P04-budget-impact-planner.md#6-version-history--audit-log).

**Table 18. P04 — Version History & Audit Log**
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired structure for campaign change assessment | Accurate budget interpretation; repetitive findings and unsupported approval checks | Define prioritisation and approval boundaries |
| v1.1 | Limited follow-ups, reduced repetition and clarified mandatory approvals | Improved conciseness; operational ambiguity remained | Separate confirmed requirements from suggested checks |
| **v1.2 (Final)** | Refined impact-status labels, action priorities and implementation safeguards | Improved assessment quality; additional testing identified remaining status and approval limitations | Explicit uncertainty labels and approval boundaries support responsible change assessment |

### 07. Testing & Evaluation Results

**Method:** Comparative testing using identical synthetic campaign inputs (WF02 — GlowCo Skincare Budget Reallocation Review) and six evaluation criteria rated on a 1–5 scale.


**Table 19. P04 — Comparative Evaluation Results**
| Criterion | v1.0 | v1.1 | v1.2 |
|---|---:|---:|---:|
| Campaign and change accuracy | 5 | 5 | 5 |
| Budget accuracy | 5 | 5 | 5 |
| Impact assessment | 4 | 4 | 5 |
| Evidence grounding | 4 | 4 | 5 |
| Approval and risk handling | 4 | 4 | 5 |
| Actionability and usability | 3 | 4 | 5 |
| **Overall average (/5)** | **4.17** | **4.33** | **5.00** |

**Key findings:** Explicit impact classifications and approval boundaries improved evidence grounding and approval handling from 4 to 5/5, while prioritised follow-ups improved actionability from 3 to 5/5.

**Additional validation:** v1.2 demonstrated accurate budget interpretation across both additional tests involving a total budget increase and missing approval rules. Operational classification and approval-handling limitations remained.

**Final selection:** v1.2 (5.00/5) — suitable for supervised use, subject to financial verification and confirmation of approval requirements.


---

## WF03 — Campaign Monitoring & Issue Response

**Workflow documentation:** [WF03 — Campaign Monitoring & Issue Response](workflows/WF03-campaign-monitoring.md)

---

## 3.5. P05 — Campaign Data Quality & Readiness Reviewer

**Final version:** v1.3  
**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Prompt documentation:** [P05 — Full Documentation & Evaluation](prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md)

### 01. Prompt Text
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

**Placeholders & Input Requirements**

| Placeholder | Source | Required |
|---|---|---|
| `[CLIENT_NAME]` | Campaign records | Yes |
| `[CAMPAIGN_NAME]` | Campaign records | Yes |
| `[REPORTING_SCOPE]` | Campaign reporting brief | Yes |
| `[REQUIRED_METRICS]` | Approved reporting requirements | Yes |
| `[VALIDATION_RESULTS]` | External validation tools or Marketing Analyst | Yes — enter `None` if unavailable |
| `[DATA_LIMITATIONS]` | Data-quality register or analyst notes | Enter `None` if no known limitations |

Supply externally prepared validation findings. Missing validation evidence must be treated as unverified rather than assumed reliable.

### 02. Intended Workflow or Task

**Step:** 1 of 3 — WF03 Campaign Monitoring & Issue Response.

- **Trigger:** Scheduled campaign review or reporting-data issue.
- **Actor:** Marketing Analyst.
- **Timing:** After external validation and KPI calculations.
- **Output:** Metric-readiness assessment, outstanding issues and follow-up actions.
- **Next step:** Verified metrics proceed to P06; significant unresolved issues may inform P07.

**Workflow sequence:**

```text
Validation findings + Reporting requirements → [P05] → Analyst verification
                                                     ├─ Ready → [P06]
                                                     └─ Not Ready / Unverified
                                                        → Correct and revalidate
                                                        → [P07, if escalation required]
```

**Workflow boundary:** Raw-data validation, KPI calculations, final readiness confirmation and performance interpretation remain outside its scope.

### 03. Problem Being Solved

Manual review of validation findings and reporting restrictions requires an estimated 20 minutes per campaign review. At 12 reviews weekly, this represents approximately **208 hours of annual workload**.

Missing data, tracking errors and cross-client contamination can undermine reporting reliability, mislead campaign decisions and damage client confidence.

**Pain points addressed:**

- Repetitive review of validation findings.
- Inconsistent identification of affected metrics.
- Missing validation evidence overlooked before analysis.
- Unclear corrective actions and reporting restrictions.


### 04. Automation Potential

**Level: High** — Recurring evidence comparison, classification and documentation are suitable for AI assistance, while technical validation and final readiness decisions remain human-led.

**Table 20. P05 — Automation Potential Assessment**
| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring readiness reviews |
| Data availability | Validation registers and reporting requirements |
| AI-supported activities | Readiness classification, issue identification and follow-up preparation |
| Human judgement | Evidence and readiness verification |
| Integration potential | Validation reports and campaign monitoring systems |
| Estimated time saving | 50% — 20 to 10 minutes per review, including human verification |

**Human-in-the-loop role:** The Marketing Analyst verifies classifications against original validation records before releasing metrics for analysis.

**Scaling potential:** At 624 reviews annually, preparation decreases from 208 to 104 hours, potentially releasing **104 staff hours annually (AUD $5,200)** at an illustrative rate of $50 per hour.

**Business value:** Improved reporting integrity, reduced rework and earlier identification of data-quality risks. Additional testing successfully withheld a contaminated AUD $73,608 expenditure figure.

**Success measures:** Review time, readiness accuracy, incorrect metric releases and reporting rework.


### 05. Risks and Limitations

**Table 21. P05 — Risk & Mitigation Assessment**
| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect readiness classification | High | Unreliable performance interpretation | Verify classifications against original validation records |
| Missing validation evidence | High | Unverified metrics treated as reliable | Withhold affected metrics pending validation |
| Cross-client data contamination | High | Incorrect reporting and confidentiality breaches | Verify client identifiers, isolate and revalidate affected records |
| Misinterpretation of validation scope | Medium | Valid metrics excluded or unreliable metrics retained | Distinguish affected and independently validated metrics |
| Hallucinated causes or corrective actions | Medium | Unnecessary investigation or corrective work | Restrict findings to supplied evidence and verify proposed actions |
| Automation bias | Medium | Excessive reliance on AI classifications | Require independent analyst verification |
| Privacy and data security | High | Exposure of confidential client information | Minimise sensitive inputs, restrict access and use approved AI tools (OAIC, 2024) |

**Overall risk rating: Medium** — subject to mandatory analyst verification and approved data-handling controls.

**Operational boundary:** AI reviews prepared validation findings; it does not independently validate datasets, certify KPI accuracy or authorise metrics for analysis.

### 06. Version History & Audit Log

**Full development history:** [P05 Version History & Audit Log](prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md#6-version-history--audit-log).

**Table 22. P05 — Version History & Audit Log**
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired readiness review | Accurate classifications; repetitive findings and actions | Consolidate related issues |
| v1.1 | Simplified issue reporting and follow-ups | Reduced repetition; limited revalidation detail | Balance conciseness with practicality |
| v1.2 | Added reporting implications, revalidation and overall assessment | Improved actionability; unnecessary actions and unsupported approval wording remained | Focus actions on unresolved issues |
| **v1.3 (Final)** | Refined follow-ups, grounding and handover | Accurate classifications, focused actions and concise handover | Explicit constraints improve operational usability |

### 07. Testing & Evaluation Results

**Method:** Comparative testing using identical synthetic validation findings (WF03 — GlowCo Skincare Campaign Data Readiness Review) and six evaluation criteria rated on a 1–5 scale.

**Table 23. P05 — Comparative Evaluation Results**
| Criterion | v1.0 | v1.1 | v1.2 | v1.3 |
|---|---:|---:|---:|---:|
| Campaign and reporting accuracy | 5 | 5 | 5 | 5 |
| Validation evidence accuracy | 5 | 5 | 5 | 5 |
| Readiness classification | 5 | 5 | 5 | 5 |
| Issue identification | 4 | 5 | 5 | 5 |
| Risk and boundary handling | 5 | 5 | 5 | 5 |
| Actionability and usability | 3 | 3 | 4 | 5 |
| **Overall average (/5)** | **4.50** | **4.67** | **4.83** | **5.00** |

**Key findings:** Issue consolidation improved identification from 4 to 5/5, while focused follow-ups and structured handover improved usability from 3 to 5/5.

**Additional validation:** Passed the cross-client contamination test, withholding unreliable expenditure while preserving independently validated metrics.

**Final selection:** v1.3 — highest baseline score (5.00/5).

---

## 3.6. P06 — Campaign Performance & Anomaly Interpreter

**Final version:** v1.3  
**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Prompt documentation:** [P06 — Full Documentation & Evaluation](prompts/03-campaign-monitoring/P06-performance-interpreter.md)

### 01. Prompt Text

```text
Role:
You are a Campaign Performance Analyst at an Australian digital marketing agency.

Action:
Review the supplied campaign performance data for [CLIENT_NAME]. Identify important performance changes, anomalies and areas requiring investigation.

Context:
Use the supplied campaign objectives, externally calculated KPIs, comparisons and analyst-confirmed data readiness. Interpret only metrics confirmed as ready.

Expected Output:
1. Performance Summary
- Briefly summarise overall performance against campaign objectives and key target gaps.
2. Changes & Anomalies
- Provide a concise table of up to three distinct findings, supporting evidence and business implications.
- Group related changes and prioritise meaningful concerns.
3. Recommended Actions
- Recommend one or two high-value investigations, adding a third only if genuinely necessary.
- For each, specify what additional information to check and what the investigation aims to establish.
- Do not recommend rechecking conclusions already established by the supplied data.

Constraints:
- Use only verified information; preserve client names and metric definitions.
- Do not calculate new KPIs or percentages, or interpret excluded or unverified metrics.
- Do not invent causes, claim unsupported significance or predict outcomes.
- Recommend investigations, not campaign changes or escalation decisions.
- Mention important data limitations briefly within the three requested sections.
- Avoid repetition, completed data-validation checks and unnecessary recommendations.

Tone: Professional, analytical and evidence-based.

Campaign Data:
[CAMPAIGN_DATA]
```

**Placeholders & Input Requirements**

| Placeholder | Source | Required |
|---|---|---|
| `[CLIENT_NAME]` | Campaign records | Yes |
| `[CAMPAIGN_DATA]` | Campaign objectives, verified advertising reports, externally calculated KPIs, comparisons, analyst-confirmed readiness and known limitations | Yes |

Include verified performance metrics and a brief, analyst-confirmed P05 handover or equivalent readiness information. The full P05 output is not required.

### 02. Intended Workflow or Task

**Step:** 2 of 3 — WF03 Campaign Monitoring & Issue Response.

- **Trigger:** Scheduled campaign performance review following data validation.
- **Actor:** Marketing Analyst.
- **Timing:** After metric-readiness confirmation and before issue response or client reporting.
- **Output:** Performance summary, prioritised anomalies and investigation recommendations.
- **Next step:** Reviewed findings inform investigations, client reporting or P07 when issue-response planning is required.

**Workflow sequence:**

```text
Verified campaign data + Reviewed P05 findings (or equivalent verification)
    → [P06] → Analyst verification
             ├─ Verified insights → Investigation / Client reporting
             └─ Significant unresolved issues → [P07, if required]
```

**Workflow boundary:** Source-data validation, KPI calculations, root-cause confirmation, campaign adjustments and escalation decisions remain outside its scope.

### 03. Problem Being Solved

Manual cross-platform performance interpretation requires an estimated 60 minutes per campaign review. At 12 reviews weekly, this represents approximately **624 hours of annual workload**.

Inconsistent interpretation and unsupported explanations may delay responses to underperformance, misdirect investigations and lead to inappropriate campaign decisions.

**Pain points addressed:**

- Repetitive cross-platform performance interpretation.
- Inconsistent identification of meaningful changes and anomalies.
- Fragmented findings across advertising platforms.
- Unsupported causal explanations and unclear investigation priorities.

### 04. Automation Potential

**Level: High** — Recurring comparison, synthesis and interpretation of verified campaign data are suitable for AI assistance, while root-cause investigations and operational decisions remain human-led.

**Table 24. P06 — Automation Potential Assessment**
| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring campaign performance reviews |
| Data availability | Verified advertising reports, KPIs and readiness findings |
| AI-supported activities | Performance interpretation, anomaly identification and investigation preparation |
| Human judgement | Verification of findings, business implications and investigation priorities |
| Integration potential | Advertising reports, performance dashboards and readiness summaries |
| Estimated time saving | 66.7% — 60 to 20 minutes per review, including human verification |

**Human-in-the-loop role:** The Marketing Analyst verifies findings, investigates potential causes and determines whether further action or escalation is required.

**Scaling potential:** At 624 reviews annually, estimated preparation decreases from 624 to 208 hours, potentially releasing **416 staff hours annually (AUD $20,800)** at an illustrative rate of $50 per hour.

**Business value:** Faster identification of underperformance, consistent analytical insights and focused investigations. Baseline testing correctly identified an 18.0% decline in clicks despite a 6.7% increase in advertising expenditure.

**Success measures:** Review time, interpretation accuracy, anomaly identification accuracy and investigation relevance.

### 05. Risks and Limitations

**Table 25. P06 — Risk & Mitigation Assessment**
| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Interpretation of unverified metrics | High | Misleading performance conclusions | Exclude metrics without analyst-confirmed readiness |
| Incorrect cross-platform comparisons | High | Inaccurate performance assessment | Verify metric definitions and reporting periods |
| Hallucinated causes or explanations | High | Inappropriate campaign decisions | Distinguish observed evidence from unverified explanations |
| Misleading anomaly assessment | Medium | Normal variation treated as underperformance | Verify comparisons and avoid unsupported significance claims |
| Missing comparison information | Medium | Unsupported trends or conclusions | Flag evidence gaps and restrict interpretation |
| Excessive or irrelevant recommendations | Medium | Unnecessary investigation workload | Prioritise evidence-supported investigations |
| Automation bias | Medium | Excessive reliance on AI-generated insights | Require independent analyst verification |
| Privacy and data security | High | Exposure of confidential campaign information | Minimise sensitive inputs, restrict access and use approved AI tools (OAIC, 2024) |

**Overall risk rating: Medium** — subject to verified inputs, mandatory analyst verification and approved data-handling controls.

**Operational boundary:** AI interprets prepared performance data; it does not establish root causes, authorise campaign changes or determine escalation requirements.

### 06. Version History & Audit Log

**Full development history:** [P06 Version History & Audit Log](prompts/03-campaign-monitoring/P06-performance-interpreter.md#6-version-history--audit-log).


**Table 26. P06 — Version History & Audit Log**
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired performance review | Accurate interpretation; repetitive findings, six actions and broad handover | Prioritise findings and define workflow boundaries |
| v1.1 | Consolidated anomalies and restricted investigations | Reduced actions to three; repetition and broad investigations remained | Balance conciseness with specificity |
| v1.2 | Enabled standalone use and strengthened grounding constraints | Accurate findings and metric exclusions; overlapping investigations remained | Define distinct investigation objectives |
| **v1.3 (Final)** | Prioritised high-value investigations with specific checks and objectives | Two focused investigations with clear analytical objectives | Prioritise investigation quality over quantity |

### 07. Testing & Evaluation Results

**Method:** Comparative testing using identical synthetic campaign data (WF03 — GlowCo Skincare Weekly Campaign Performance Review) and six evaluation criteria rated on a 1–5 scale.

**Table 27. P06 — Comparative Evaluation Results**
| Criterion | v1.0 | v1.1 | v1.2 | v1.3 |
|---|---:|---:|---:|---:|
| Campaign and objective accuracy | 5 | 5 | 5 | 5 |
| Performance interpretation | 5 | 5 | 5 | 5 |
| Anomaly identification | 4 | 4 | 5 | 5 |
| Evidence grounding | 5 | 5 | 5 | 5 |
| Risk and boundary handling | 3 | 5 | 5 | 5 |
| Actionability and usability | 2 | 3 | 4 | 5 |
| **Overall average (/5)** | **4.00** | **4.50** | **4.83** | **5.00** |

**Key findings:** Strengthened workflow boundaries improved risk handling from 3 to 5/5, while focused investigation requirements improved usability from 2 to 5/5.

**Additional validation:** Passed the lead-generation scenario, respecting metric exclusions and missing comparisons without unsupported business-outcome claims.

**Final selection:** v1.3 (5.00/5) — highest baseline score; minor repetition remains, and causal interpretations require analyst verification.

---

## 3.7. P07 — Campaign Issue Response & Escalation Planner

**Final version:** v1.2  
**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Prompt documentation:** [P07 — Full Documentation & Evaluation](prompts/03-campaign-monitoring/P07-issue-escalation-planner.md)

### 01. Prompt Text

```text
Role:
You are a Campaign Operations Analyst at an Australian digital marketing agency.

Action:
Review the reported campaign issues for [CLIENT_NAME] and prepare a practical response and escalation plan.

Context:
Use the supplied issue evidence, staff responsibilities, deadlines, business impact and agency escalation procedures.

Expected Output:
Prepare one concise issue-response plan. Use a single action table for multiple issues or a short checklist for one issue. Include next steps, proposed owners, follow-up timing and escalation conditions. Briefly flag only missing information essential to the next decision.

Constraints:
- Use only supplied evidence, agency roles and escalation rules.
- Do not invent causes, severity levels, deadlines or escalation thresholds.
- Recommend only necessary response actions; do not turn missing analytical evidence into additional tasks unless required by supplied procedures.
- Where no deadline is supplied, indicate that follow-up timing needs confirmation.
- Do not approve escalations, contact stakeholders or implement changes.
- Keep actions and escalation conditions in the main plan; avoid repetitive summaries.

Tone: Professional, practical and evidence-based.

Issue Data:
[ISSUE_DATA]
```

**Placeholders & Input Requirements**

| Placeholder | Source | Required |
|---|---|---|
| `[CLIENT_NAME]` | Campaign records | Yes |
| `[ISSUE_DATA]` | Reviewed P05/P06 findings, issue evidence, business impact, staff responsibilities, deadlines and agency escalation procedures | Yes |

Provide a concise, analyst-reviewed issue brief and label unavailable roles, deadlines or escalation rules as `Not provided`. Complete P05 or P06 outputs are not required.

### 02. Intended Workflow or Task

**Step:** 3 of 3 — WF03 Campaign Monitoring & Issue Response (conditional).

- **Trigger:** Identified campaign issue requiring coordinated follow-up or escalation consideration.
- **Actor:** Marketing Analyst / Account Manager.
- **Timing:** After issue identification and before response authorisation.
- **Output:** Response plan, proposed owners, follow-up timing and escalation conditions.
- **Next step:** Authorised staff confirm responsibilities and approve necessary actions. Confirmed actions and outstanding issues inform WF04 — Client Reporting & Follow-Up.

**Workflow sequence:**

```text
Reviewed P05/P06 findings or equivalent issue records + Agency procedures
    → [P07] → Authorised staff review
             ├─ Approved response → Action coordination and follow-up → WF04
             └─ Insufficient evidence or authority → Clarify and reassess
```

**Workflow boundary:** Root-cause investigation, final responsibility assignment, escalation approval, stakeholder communication and corrective action implementation remain outside its scope.

### 03. Problem Being Solved

Manual issue-response planning requires an estimated 40 minutes per qualifying issue. At eight issues monthly, this represents approximately **64 hours of annual workload**.

Inconsistent response planning may delay corrective actions, weaken accountability and result in inappropriate escalation or premature client communication.

**Pain points addressed:**

- Fragmented issue information across reports and internal records.
- Unclear actions, ownership and follow-up timing.
- Inconsistent application of escalation procedures.
- Premature communication of unverified causes or impacts.

### 04. Automation Potential

**Level: Medium** — AI supports issue consolidation and response planning, while business impact assessment, responsibility assignment and escalation decisions require human judgement.

**Table 28. P07 — Automation Potential Assessment**
| Dimension | Assessment |
|---|---|
| Repetitiveness | Medium — recurring issues with varying complexity |
| Data availability | Reviewed issue summaries, campaign records and agency procedures |
| AI-supported activities | Response planning, proposed ownership, follow-up planning and escalation-rule application |
| Human judgement | Verification of evidence, impact, responsibilities and escalation requirements |
| Integration potential | Issue registers, task-management systems and escalation workflows |
| Estimated time saving | 62.5% — 40 to 15 minutes per issue, including human verification |

**Human-in-the-loop role:** Authorised staff verify issue evidence, confirm responsibilities and deadlines, and approve escalation, communication or corrective actions.

**Scaling potential:** At 96 qualifying issues annually, estimated preparation decreases from 64 to 24 hours, potentially releasing **40 staff hours annually (AUD $2,000)** at an illustrative rate of $50 per hour.

**Business value:** More consistent issue coordination, clearer accountability and reduced risk of inappropriate escalation. Baseline testing demonstrated correct application of four agency escalation rules across three concurrent campaign issues.

**Success measures:** Response preparation time, ownership accuracy, escalation-rule compliance and overdue follow-up actions.

### 05. Risks and Limitations

**Table 29. P07 — Risk & Mitigation Assessment**
| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Invented escalation rules or severity | High | Premature, delayed or inappropriate escalation | Apply supplied procedures and flag missing criteria |
| Unsupported causes or impacts | High | Inappropriate decisions or inaccurate client communication | Distinguish verified evidence from uncertainties |
| Incorrect ownership or deadlines | Medium | Missed follow-ups and unclear accountability | Verify proposed owners and confirm deadlines |
| Inappropriate response scope | Medium | Excessive workload or inadequate intervention | Match response detail to issue complexity and evidence |
| Missing operational information | Medium | Delayed or unsuitable response decisions | Flag missing roles, deadlines and escalation rules |
| Automation bias | High | Unauthorised escalation or operational actions | Require independent human assessment and approval |
| Privacy and data security | High | Exposure of confidential client information | Minimise sensitive inputs, restrict access and use approved AI tools (OAIC, 2024) |

**Overall risk rating: High** — potential operational, financial and reputational consequences require independent verification and explicit human approval.

**Operational boundary:** AI proposes response actions and escalation conditions; it does not assign final responsibilities, approve escalation or execute actions.

### 06. Version History & Audit Log

**Full development history:** [P07 Version History & Audit Log](prompts/03-campaign-monitoring/P07-issue-escalation-planner.md#6-version-history--audit-log).

**Table 30. P07 — Version History & Audit Log**
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired issue-response plan | Accurate issue handling; repetitive sections and vague follow-up timing | Consolidate actions and clarify timing |
| v1.1 | Specified actions, ownership, timing and escalation conditions | Improved accountability; repetitive sections remained | Clear responsibilities alone do not prevent duplication |
| **v1.2 (Final)** | Consolidated response format and restricted unnecessary actions | Actionable plan with appropriate responsibilities, timing and escalation safeguards | Focused output constraints improve coordination and usability |

### 07. Testing & Evaluation Results

**Method:** Comparative testing using identical synthetic issue information (WF03 — GlowCo Skincare Concurrent Campaign Issues) and six evaluation criteria rated on a 1–5 scale.

**Table 31. P07 — Comparative Evaluation Results**
| Criterion | v1.0 | v1.1 | v1.2 |
|---|---:|---:|---:|
| Issue accuracy and understanding | 5 | 5 | 5 |
| Response appropriateness | 5 | 5 | 5 |
| Ownership and follow-up clarity | 4 | 5 | 5 |
| Escalation-rule compliance | 5 | 5 | 5 |
| Evidence and risk handling | 5 | 5 | 5 |
| Actionability and usability | 3 | 3 | 5 |
| **Overall average (/5)** | **4.50** | **4.67** | **5.00** |

**Key findings:** Explicit ownership and timing requirements improved follow-up clarity from 4 to 5/5, while consolidated response planning improved usability from 3 to 5/5.

**Additional validation:** Maintained escalation safeguards when ownership, deadlines and procedures were unavailable; single-issue checklist formatting required correction.

**Final selection:** v1.2 (5.00/5) — suitable for supervised use, subject to verification of responsibilities, escalation conditions and decision wording.

---

## WF04 — Client Reporting & Follow-Up

**Workflow documentation:** [WF04 — Client Reporting & Follow-Up](workflows/WF04-client-reporting-followup.md)

---

## 3.8. P08 — Action Follow-Up Reviewer

**Final version:** v1.2  
**Workflow:** WF04 — Client Reporting & Follow-Up  
**Prompt documentation:** [P08 — Full Documentation & Evaluation](prompts/04-client-reporting-followup/P08-action-followup-reviewer.md)

### 01. Prompt Text

```text
Role:
You are an Account Operations Assistant at an Australian digital marketing agency.

Action:
Review the action register for [CLIENT_NAME]. Compare recorded statuses with documented progress, identify discrepancies and recommend necessary follow-ups.

Context:
Assess action progress as of [REVIEW_DATE], using the supplied action register, supporting evidence and agency status definitions.
Status Rules:
- Preserve the agency's recorded status categories and their meanings where supplied. Do not introduce or replace agency status categories.
- Keep recorded statuses separate from AI assessments.
- Use these evidence-based assessment labels regardless of the agency's status system:
  - COMPLETED: Documented evidence confirms the action is finished.
  - ON_TRACK: The action remains open, its deadline has not passed and no delay is documented.
  - OVERDUE: The action remains open and its confirmed deadline is earlier than the review date.
  - CANNOT_DETERMINE: Evidence is insufficient or contradictory, including an open action without a confirmed deadline.
- Where no agency status definitions are supplied, apply the same assessment rules without assuming the meaning of undefined recorded statuses.
- Preserve the original recorded status regardless of the AI assessment.

Expected Output:
1. Action Follow-Up Review
- Provide one concise table showing each action ID, action, recorded status, AI assessment, owner, deadline and required follow-up.
- Explain discrepancies briefly within the AI assessment column.
- Use "None required" where no specific follow-up is necessary.
2. Follow-Up Priorities
- Briefly summarise overdue actions, unsupported completion claims and missing information requiring confirmation.
- End with a short summary identifying the unique action IDs requiring attention and those without identified issues. Ensure the counts match the listed IDs.
- Do not repeat every action or create a separate assessment table.

Constraints:
- Use only supplied records, evidence and status definitions; do not invent information or commitments.
- Preserve original action IDs, statuses, owners and deadlines without modifying records or approving changes.
- Explain unsupported or contradictory statuses using available evidence and identify what needs confirmation.
- Use "NEEDS CONFIRMATION" in the follow-up column when evidence is insufficient or contradictory; do not guess. This is a review flag, not an agency status.
- Flag overdue actions only when a confirmed deadline is earlier than the review date.
- Recommend follow-ups only for identified issues; avoid routine monitoring, repetition and duplicate recommendations.
- Count each action only once in the overall summary, even if it has multiple issues.

Tone: Professional, concise and evidence-based.

Action Register:
[ACTION_REGISTER]

Status Definitions (enter "None" if unavailable):
[STATUS_DEFINITIONS]
```

**Placeholders & Input Requirements**

| Placeholder | Source | Required |
|---|---|---|
| `[CLIENT_NAME]` | Client records | Yes |
| `[REVIEW_DATE]` | Reporting schedule or Account Manager | Yes |
| `[ACTION_REGISTER]` | Action registers, meeting records and supporting progress evidence | Yes |
| `[STATUS_DEFINITIONS]` | Agency procedures or action-register guidelines | Enter `None` if unavailable |

Supply original action records and available progress evidence. Recorded statuses must remain separate from AI assessments; `NEEDS CONFIRMATION` is a follow-up flag, not an agency status.

### 02. Intended Workflow or Task

**Step:** 1 of 3 — WF04 Client Reporting & Follow-Up.

- **Trigger:** Scheduled client reporting cycle or review of previously agreed actions.
- **Actor:** Account Manager.
- **Timing:** Before client report preparation.
- **Output:** Evidence-based action assessments, identified discrepancies and prioritised follow-ups.
- **Next step:** Verified action updates inform P09 — Client Report Generator.

**Workflow sequence:**

```text
Action register + Progress evidence + Status definitions
    → [P08] → Account Manager verification
             ├─ Verified action updates → [P09]
             └─ Unresolved discrepancies → Clarify and reassess
```

**Workflow boundary:** Independent completion verification, record modification, responsibility reassignment, new commitments and client communication remain outside its scope.

### 03. Problem Being Solved

Manual reconciliation of action statuses, progress evidence and deadlines requires an estimated 40 minutes per review. At 24 reviews monthly, this represents approximately **192 hours of annual workload**.

Outdated records, unsupported completion claims and inconsistent status definitions may lead to misleading client reporting, overlooked commitments and reduced accountability.

**Pain points addressed:**

- Repetitive comparison of action records and progress evidence.
- Unsupported completion claims and overlooked overdue actions.
- Missing or contradictory action information.
- Inconsistent status terminology across agencies and clients.

### 04. Automation Potential

**Level: Medium** — AI supports recurring evidence comparison and status reconciliation, while actual progress confirmation and operational commitments require human judgement.

**Table 32. P08 — Automation Potential Assessment**
| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring action-register reviews |
| Data availability | Action registers, progress evidence and status definitions |
| AI-supported activities | Status reconciliation, discrepancy detection, deadline assessment and follow-up preparation |
| Human judgement | Verification of actual progress, discrepancies and follow-up requirements |
| Integration potential | Action registers, spreadsheets and task-management systems |
| Estimated time saving | 75% — 40 to 10 minutes per review, including human verification |

**Human-in-the-loop role:** The Account Manager verifies findings, confirms actual action progress and approves necessary follow-ups before updating records or preparing client reports.

**Scaling potential:** At 288 reviews annually, estimated preparation decreases from 192 to 48 hours, potentially releasing **144 staff hours annually (AUD $7,200)** at an illustrative rate of $50 per hour.

**Business value:** More reliable action tracking, clearer accountability and reduced reporting rework. Baseline testing correctly identified all four actions requiring attention without incorrectly flagging the remaining four.

**Success measures:** Review time, discrepancy detection rate, false-positive rate, record preservation accuracy and overdue-action identification.

### 05. Risks and Limitations

**Table 33. P08 — Risk & Mitigation Assessment**
| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect status interpretation | High | Misrepresentation of action progress | Preserve recorded statuses and separate AI assessments |
| Unsupported completion claims | High | Unfinished work reported as completed | Require documented completion evidence |
| Missed discrepancies | High | Outstanding commitments overlooked | Compare statuses, deadlines and progress evidence |
| Missing or contradictory information | Medium | Incorrect progress assumptions | Flag `NEEDS CONFIRMATION` and identify missing evidence |
| Incorrect deadline assessment | Medium | Incorrect overdue classifications | Compare confirmed deadlines against the review date |
| Incorrect summary counts | Medium | Misleading follow-up priorities | Reconcile unique action IDs against summary counts |
| Invented progress or commitments | High | Misleading updates or unauthorised commitments | Restrict assessments to supplied evidence |
| Automation bias | Medium | Excessive reliance on AI assessments | Require independent Account Manager verification |
| Privacy and data security | High | Exposure of confidential client information | Minimise sensitive inputs, restrict access and use approved AI tools (OAIC, 2024) |

**Overall risk rating: Medium** — subject to reliable supporting evidence, mandatory Account Manager verification and approved data-handling controls.

**Operational boundary:** AI reconciles action records; it does not independently confirm completion, modify records, reassign responsibilities or approve commitments.

### 06. Version History & Audit Log

**Full development history:** [P08 Version History & Audit Log](prompts/04-client-reporting-followup/P08-action-followup-reviewer.md#6-version-history--audit-log).

**Table 34. P08 — Version History & Audit Log**
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired action reconciliation | Accurate discrepancy detection; repetitive findings and unnecessary follow-ups | Consolidate findings and restrict follow-ups |
| v1.1 | Consolidated discrepancy explanations and focused follow-ups | Improved conciseness; assessment terminology and summary clarity remained limited | Separate recorded statuses from AI assessments |
| **v1.2 (Final)** | Standardised assessment labels, confirmation flags and unique-action counting | Accurate reconciliation, focused follow-ups and consistent summary counts | Explicit classification and counting rules improve reliability |

### 07. Testing & Evaluation Results

**Method:** Comparative testing using identical synthetic action-register data (WF04 — GlowCo Skincare Action Follow-Up Reconciliation) and six evaluation criteria rated on a 1–5 scale.

**Table 35. P08 — Comparative Evaluation Results**
| Criterion | v1.0 | v1.1 | v1.2 |
|---|---:|---:|---:|
| Record accuracy | 5 | 5 | 5 |
| Status reconciliation | 4 | 4 | 5 |
| Discrepancy detection | 5 | 5 | 5 |
| Deadline and missing-data handling | 5 | 5 | 5 |
| Follow-up relevance | 4 | 5 | 5 |
| Actionability and usability | 3 | 4 | 5 |
| **Overall average (/5)** | **4.33** | **4.67** | **5.00** |

**Key findings:** Explicit assessment labels improved status reconciliation from 4 to 5/5, while focused follow-ups and counting constraints improved usability from 3 to 5/5.

**Quantitative validation:** In T01, v1.2 identified all four actions requiring attention (100%), produced no false positives (0/4), preserved all eight original records (100%) and correctly reconciled summary counts.

**Additional validation:** Passed both tests involving alternative status definitions and missing definitions, correctly assessing all ten additional actions and identifying six requiring attention.

**Final selection:** v1.2 (5.00/5) — demonstrated accurate reconciliation and portability across tested status systems; minor repetition remains.

---

## 3.9. P09 — Client Report Generator

**Final version:** v1.2  
**Workflow:** WF04 — Client Reporting & Follow-Up  
**Prompt documentation:** [P09 — Full Documentation & Evaluation](prompts/04-client-reporting-followup/P09-client-report-generator.md)

### 01. Prompt Text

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

**Placeholders & Input Requirements**

| Placeholder | Source | Required |
|---|---|---|
| `[CLIENT_NAME]` | Client records | Yes |
| `[REPORTING_BRIEF]` | Verified campaign results, reviewed insights, confirmed actions, reporting requirements and limitations | Yes |
| `[REPORT_PREFERENCES]` | Agency templates, intended audience and client requirements | Enter `None` if unavailable |
| `[OUTPUT_FORMAT]` | Client requirements or Account Manager | Enter `Editable chat draft` if no file is needed |

Supply verified results and confirmed action updates, explicitly identifying prohibited metrics and reporting limitations. Document generation depends on the AI tool's supported capabilities.

### 02. Intended Workflow or Task

**Step:** 2 of 3 — WF04 Client Reporting & Follow-Up.

- **Trigger:** Scheduled client reporting cycle with verified results and confirmed action updates.
- **Actor:** Account Manager.
- **Timing:** After campaign analysis and action review, before report approval.
- **Output:** Client-facing report draft adapted to audience, template and format requirements.
- **Next step:** Report draft and supporting evidence proceed to P10 — Report Evidence & Compliance Reviewer.

**Workflow sequence:**

```text
Verified campaign findings (P05/P06 or equivalent)
    + Confirmed action updates (P08 or equivalent)
    + Reporting preferences
    → [P09] → Account Manager review → [P10]
```

**Workflow boundary:** Independent data validation, root-cause confirmation, commitment approval and client report distribution remain outside its scope.

### 03. Problem Being Solved

Manual preparation of tailored client reports requires an estimated 60 minutes per report. At 24 reports monthly, this represents approximately **288 hours of annual workload**.

Inconsistent presentation, unsupported interpretations and omitted reporting limitations may undermine client understanding, trust and evidence-based decision-making.

**Pain points addressed:**

- Repetitive preparation of client-specific reports.
- Different audience knowledge levels and reporting requirements.
- Inconsistent report structures and presentation quality.
- Performance figures presented without meaningful business context.
- Unsupported insights, omitted limitations and inaccurate action updates.

### 04. Automation Potential

**Level: High** — Report drafting involves recurring information synthesis, audience adaptation and structured document generation. Research demonstrates productivity and quality improvements in AI-assisted professional writing (Noy & Zhang, 2023), while factual verification and final approval remain human-led.

**Table 36. P09 — Automation Potential Assessment**
| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring client performance reports |
| Data availability | Verified results, reviewed insights, confirmed actions and reporting preferences |
| AI-supported activities | Report drafting, information synthesis, audience adaptation and document formatting |
| Human judgement | Verification of accuracy, business relevance, completeness and presentation |
| Integration potential | Reporting systems, agency templates and document-generation tools |
| Estimated time saving | 75% — 60 to 15 minutes per report, including routine human verification |

**Human-in-the-loop role:** The Account Manager verifies factual accuracy, audience suitability and reporting requirements. P10 provides a separate evidence and compliance review before final human approval.

**Scaling potential:** At 288 reports annually, estimated preparation decreases from 288 to 72 hours, potentially releasing **216 staff hours annually (AUD $10,800)** at an illustrative rate of $50 per hour.

**Business value:** Faster preparation of tailored reports, clearer communication of marketing results and stronger reporting consistency. Additional testing demonstrated adaptation across client audiences, reporting templates and Word document generation.

**Success measures:** Report preparation time, factual correction rate, mandatory content coverage, template compliance and editing requirements.

### 05. Risks and Limitations

**Table 37. P09 — Risk & Mitigation Assessment**
| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect or invented performance information | High | Misleading client reports and decisions | Verify figures and claims against approved evidence |
| Omitted requirements or limitations | High | Incomplete or misleading communication | Check mandatory content and disclose material limitations |
| Incorrect actions or commitments | High | Misrepresentation of agreed activities | Include confirmed actions and commitments only |
| Unsupported priorities or recommendations | Medium | Unapproved actions presented as agreed next steps | Verify recommendations against confirmed actions |
| Inappropriate audience or template adaptation | Medium | Reduced readability and client satisfaction | Review against client preferences and requirements |
| Unsupported document formats | Medium | Unusable or incorrectly formatted deliverables | Provide an editable draft and inspect generated files |
| Automation bias | High | Unverified information released to clients | Require P10 review and independent human approval |
| Privacy and cross-client information exposure | High | Confidentiality breaches and reputational damage | Minimise sensitive inputs, verify client identifiers and use approved AI tools (OAIC, 2024) |

**Overall risk rating: High** — client-facing reporting creates material commercial, confidentiality and reputational risks requiring independent verification and explicit human approval.

**Operational boundary:** AI generates report drafts; it does not independently validate campaign information, authorise commitments or distribute reports to clients.

### 06. Version History & Audit Log

**Full development history:** [P09 Version History & Audit Log](prompts/04-client-reporting-followup/P09-client-report-generator.md#6-version-history--audit-log).


**Table 38. P09 — Version History & Audit Log**
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired, audience-adaptive reporting prompt | Accurate reporting; excessive length, repetition and internal commentary | Accuracy alone does not ensure client-facing usability |
| v1.1 | Added output-format control and stronger conciseness constraints | Improved readability and audience adaptation; repeated limitations and internal notes remained | Explicit output boundaries improve presentation |
| **v1.2 (Final)** | Refined information prioritisation, action reporting and output boundaries | Improved usability and removed duplicate action lists; unsupported prioritisation remained | Targeted constraints improve reporting, but human verification remains necessary |

### 07. Testing & Evaluation Results

**Method:** Comparative testing using identical synthetic reporting information (WF04 — GlowCo Skincare Client Performance Report) and six evaluation criteria rated on a 1–5 scale.

**Table 39. P09 — Comparative Evaluation Results**
| Criterion | v1.0 | v1.1 | v1.2 |
|---|---:|---:|---:|
| Metric and factual accuracy | 5 | 5 | 5 |
| Evidence-grounded interpretation | 5 | 5 | 5 |
| Reporting completeness | 5 | 5 | 5 |
| Audience adaptation | 4 | 5 | 5 |
| Template and constraint compliance | 4 | 4 | 4 |
| Actionability and usability | 4 | 4 | 5 |
| **Overall average (/5)** | **4.50** | **4.67** | **4.83** |

**Key findings:** Refined presentation requirements improved audience adaptation from 4 to 5/5, while focused action reporting and output boundaries improved usability from 4 to 5/5.

**Quantitative validation:** In T01, v1.2 included all five confirmed action updates (5/5) and all four required report sections (4/4). One unsupported priority summary remained.

**Additional validation:** Both tests achieved their primary objectives, demonstrating Word report generation and adaptation to an alternative client, audience and reporting template.

**Final selection:** v1.2 (4.83/5) — suitable for supervised report drafting. Minor repetition and unsupported prioritisation require human correction; the subsequent wording adjustment has not been separately evaluated.

**Supporting evaluation:** [Detailed Criteria & Testing Evidence](prompts/04-client-reporting-followup/P09-client-report-generator.md#7-iteration--testing-evidence).

---

## 3.10. P10 — Report Evidence & Compliance Reviewer

**Final version:** v1.3  
**Workflow:** WF04 — Client Reporting & Follow-Up  
**Prompt documentation:** [P10 — Full Documentation & Evaluation](prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md)

### 01. Prompt Text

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

**Placeholders & Input Requirements**

| Placeholder | Source | Required |
|---|---|---|
| `[CLIENT_NAME]` | Client records | Yes |
| `[DRAFT_REPORT]` | P09-generated report or existing agency draft | Yes |
| `[REFERENCE_INFORMATION]` | Verified campaign records, reviewed insights, confirmed actions, reporting limitations and applicable requirements | Yes |

Supply the complete report and supporting evidence. Missing evidence must be distinguished from confirmed errors, and mandatory requirements must be identified explicitly.

### 02. Intended Workflow or Task

**Step:** 3 of 3 — WF04 Client Reporting & Follow-Up.

- **Trigger:** Draft client performance report ready for quality review.
- **Actor:** Account Manager.
- **Timing:** After report drafting and before approval or distribution.
- **Output:** Evidence-based review identifying required corrections, optional improvements and approval-readiness concerns.
- **Next step:** The Account Manager verifies findings, coordinates corrections and determines whether the report can be approved.

**Workflow sequence:**

```text
P09 draft (or existing report) + Verified reference information
    → [P10] → Account Manager verification
             ├─ Revisions required → Correct and recheck
             └─ No outstanding material issues → Human approval → Distribution
```

**Workflow boundary:** Independent source-data validation, report rewriting, legal compliance certification, final approval and client distribution remain outside its scope.

### 03. Problem Being Solved

Manual verification of client reports against campaign records and reporting requirements requires an estimated 30 minutes per review. At 24 reviews monthly, this represents approximately **144 hours of annual workload**.

Unsupported interpretations, missing disclosures and unapproved commitments may undermine reporting reliability and client confidence.

**Pain points addressed:**

- Repetitive verification of reports against supporting records.
- Incorrect figures and unsupported performance interpretations.
- Inaccurate action updates and unapproved commitments.
- Missing reporting requirements and material disclosures.
- Inconsistent classification of mandatory corrections and optional improvements.

### 04. Automation Potential

**Level: High** — Recurring evidence comparison, requirement checking and discrepancy identification are suitable for substantial AI assistance, while materiality assessment, correction verification and final approval remain human-led.


**Table 40. P10 — Automation Potential Assessment**
| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring client report reviews |
| Data availability | Draft reports, verified campaign records, confirmed actions and reporting requirements |
| AI-supported activities | Evidence comparison, discrepancy detection, calculation checking and correction classification |
| Human judgement | Verification of findings, materiality and approval readiness |
| Integration potential | Reporting systems, verified datasets and agency quality-assurance checklists |
| Estimated time saving | 60% — 30 to 12 minutes per review, including human verification |

**Human-in-the-loop role:** The Account Manager independently verifies findings, confirms necessary corrections with relevant specialists and retains final approval authority.

**Scaling potential:** At 288 reviews annually, estimated preparation decreases from 144 to 57.6 hours, potentially releasing **86.4 staff hours annually (AUD $4,320)** at an illustrative rate of $50 per hour.

**Business value:** More consistent quality assurance, earlier detection of misleading claims and reduced risk of inaccurate client communication. Testing demonstrated complete detection of seven predefined baseline issue groups and five required corrections under incomplete reference information.

**Success measures:** Review time, issue detection rate, false-positive rate, correction relevance and reporting errors identified after approval.

### 05. Risks and Limitations


**Table 41. P10 — Risk & Mitigation Assessment**

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Missed reporting errors or unsupported claims | High | Misleading information released to clients | Independently verify material claims against evidence |
| Incorrectly flagged valid information | Medium | Unnecessary corrections and reporting delays | Verify findings against the complete report and reference information |
| Misclassification of optional improvements | Medium | Unnecessary rework and approval delays | Apply explicit reporting requirements |
| Incorrect calculation verification | High | Inaccurate performance figures retained or introduced | Independently verify calculations using approved tools |
| Incomplete supporting evidence | High | Unreliable assessment of report accuracy | Distinguish unverified claims from confirmed errors |
| Misinterpretation of reporting requirements | Medium | Incorrect compliance findings | Apply supplied requirements only |
| Automation bias and unauthorised approval | High | Inaccurate reports released without oversight | Require independent human verification and explicit approval |
| Privacy and data security | High | Exposure of confidential client information | Minimise sensitive inputs, restrict access and use approved AI tools (OAIC, 2024) |

**Overall risk rating: Medium** — subject to reliable reference information, mandatory Account Manager verification and approved data-handling controls.

**Operational boundary:** AI identifies potential reporting issues and recommends corrections; it does not guarantee complete error detection, certify legal compliance, rewrite reports or authorise distribution.

### 06. Version History & Audit Log

**Full development history:** [P10 Version History & Audit Log](prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md#6-version-history--audit-log).

**Table 42. P10 — Version History & Audit Log**
| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial evidence-based checklist review | Detected all seven issue groups; lengthy findings and overstated requirements | Accurate detection alone does not ensure usability |
| v1.1 | Focused findings, reduced repetition and clarified approval boundaries | Improved conciseness; classification and approval wording remained limited | Focused output constraints improve actionability |
| v1.2 | Distinguished required corrections from optional improvements and refined approval wording | Clearer approval assessment; duplicate and overstated findings remained | Classification rules require precise operational definitions |
| **v1.3 (Final)** | Added client identification, explicit correction rules and calculation checks | Improved finding precision, usability and approval-readiness assessment | Focused verification improves quality assurance but requires human oversight |

### 07. Testing & Evaluation Results

**Method:** Comparative testing using an identical, deliberately flawed synthetic report (WF04 — GlowCo Skincare Report Evidence & Compliance Review), seven predefined issue groups and six evaluation criteria rated on a 1–5 scale. All four baseline outputs were retrospectively reassessed using consistent criteria.

**Table 43. P10 — Comparative Evaluation Results**
| Criterion | v1.0 | v1.1 | v1.2 | v1.3 |
|---|---:|---:|---:|---:|
| Factual verification | 5 | 5 | 5 | 5 |
| Evidence-grounded claim review | 5 | 5 | 5 | 5 |
| Reporting compliance | 4 | 5 | 5 | 5 |
| Action and commitment accuracy | 5 | 5 | 5 | 5 |
| Issue detection and precision | 3 | 3 | 3 | 4 |
| Actionability and usability | 3 | 4 | 4 | 5 |
| **Overall average (/5)** | **4.17** | **4.50** | **4.50** | **4.83** |

**Key findings:** Explicit correction classifications improved finding precision from 3 to 4/5, while focused recommendations improved usability from 3 to 5/5.

**Quantitative validation:** All four versions detected seven out of seven predefined baseline issue groups (100%).

**Additional validation:** T02 preserved accurate reporting information but identified one unnecessary correction. T03 identified all five required corrections (100%) and distinguished unverified information from confirmed errors.

**Final selection:** v1.3 (4.83/5) — suitable for supervised report verification. Occasional overclassification and overlapping recommendations require human review.

**Supporting evaluation:** [Detailed Criteria & Testing Evidence](prompts/04-client-reporting-followup/P10-report-compliance-reviewer.md#7-iteration--testing-evidence).



# 4. Iterative Testing & Evaluation

## 4.1 Evaluation Approach & Results
Evaluation scores were assigned against predefined task-specific criteria, with AI-assisted evaluation and manual review against synthetic reference information.

The library underwent baseline and additional scenario testing using synthetic business records and task-specific evaluation criteria. Each version was assessed against six criteria on a five-point scale (1 = Poor; 5 = Excellent).

Across ten prompts, **35 versions and 25 documented revisions** were evaluated.

**Table 44. Cross-Prompt Comparative Evaluation Results**
| Prompt | Initial (/5) |  Final Evaluated (/5) | Key Improvement |
|---|---:|---:|---|
| P01 | 3.67 | 4.83 | Communication relevance and scope |
| P02 | 3.67 | 4.83 | Meeting preparation and accountability |
| P03 | 3.83 | 5.00 | KPI classification and handover |
| P04 | 4.17 | 5.00 | Impact assessment and approval boundaries |
| P05 | 4.50 | 5.00 | Data readiness and follow-up relevance |
| P06 | 4.00 | 5.00 | Interpretation and investigation focus |
| P07 | 4.50 | 5.00 | Response and escalation planning |
| P08 | 4.33 | 5.00 | Status reconciliation and counting accuracy |
| P09 | 4.50 | 4.83 | Audience adaptation and report usability |
| P10 | 4.17 | 4.83 | Finding precision and correction relevance |


## 4.2 Critical Evaluation

All ten prompts demonstrated improved baseline scores through targeted refinement. Structured outputs, explicit classification rules and grounding constraints improved consistency, evidence handling and usability. Additional testing assessed adaptability to alternative business requirements and incomplete information.

Remaining weaknesses included classification errors, unsupported prioritisation and unnecessary corrections. These findings reinforce the need for human verification. Synthetic, judgement-based evaluations demonstrate scenario-specific effectiveness rather than production reliability or measured operational savings.

**Supporting evidence:** [Prompt Index & Audit Log](prompts/README.md) | [Detailed Prompt Evaluations](prompts/) | [Recorded Outputs](evaluations/) | [Synthetic Test Data](test-data/)



# 5. Business Value & Automation Potential

## 5.1 Operational & Strategic Value

Research supports the potential of generative AI to improve professional writing and marketing productivity (Noy & Zhang, 2023; Harkness et al., 2023). The proposed library targets seven high-automation and three medium-automation tasks, balancing operational efficiency, service quality and human-led decision-making.

**Table 45. Operational & Strategic Business Value**
| Workflow | Operational Efficiency | Quality & Risk Mitigation | Strategic Value |
|---|---|---|---|
| WF01 — Client Onboarding | Faster communication and meeting preparation | More consistent handling of client requirements and updates | Stronger client relationships and scalable onboarding |
| WF02 — Campaign Planning & Changes | Faster KPI and budget-impact assessments | Earlier identification of measurement gaps and approval requirements | Improved decision-making and financial control |
| WF03 — Campaign Monitoring & Issue Response | Faster performance interpretation and issue-response planning | Reduced reliance on unverified metrics and unsupported conclusions | Greater analytical capacity and proactive risk management |
| WF04 — Client Reporting & Follow-Up | Efficient action tracking, report preparation and review | Improved evidence consistency, reporting accuracy and accountability | Stronger client trust and scalable reporting services |

Iterative testing demonstrated improvements in prompt accuracy, consistency, instruction compliance and usability across the library. These findings support the potential for improved service quality and reduced rework, although operational outcomes require production validation.

Beyond time savings, the library could support more consistent information transfer, earlier identification of operational issues and greater capacity for strategic, client-focused activities.

## 5.2 Estimated Business Value

Based on the task-level assumptions in Section 3, the following estimates illustrate the potential annual efficiency opportunity.

**Table 46. Estimated Annual Business Value by Workflow**
| Workflow | Annual Tasks | Manual Hours | AI-Assisted Hours | Hours Saved | Time Reduction | Labour Capacity (AUD) |
|---|---:|---:|---:|---:|---:|---:|
| WF01 | 360 | 174 | 66 | 108 | 62.1% | $5,400 |
| WF02 | 192 | 128 | 48 | 80 | 62.5% | $4,000 |
| WF03 | 1,344 | 896 | 336 | 560 | 62.5% | $28,000 |
| WF04 | 864 | 624 | 177.6 | 446.4 | 71.5% | $22,320 |
| **Total** | **2,760** | **1,822** | **627.6** | **1,194.4** | **65.6%** | **$59,720** |

**Calculation basis:** Annual workload (hours) = annual task executions × preparation time (minutes) ÷ 60. Labour capacity value = hours saved × AUD $50 per hour.

WF03 presents the largest capacity opportunity, while WF04 offers the highest proportional time reduction. Released staff capacity could support campaign optimisation, strategic advisory activities and client relationship management.

*Task volumes, preparation times and labour rates are illustrative assumptions. Estimates include routine input preparation and human verification but exclude implementation, subscription, training, governance and substantial correction costs. Annual task executions represent distinct activities rather than unique clients. Potential activity overlap must be reconciled during pilot measurement. The estimates represent potential labour capacity, not realised financial savings.*


## 5.3 Business Success Measures

A controlled pilot should evaluate whether AI-assisted workflows deliver efficiency gains without compromising service quality, employee effectiveness or governance compliance.

**Table 47. Business Success Measures**
| Dimension | Proposed KPI | Evaluation Method |
|---|---|---|
| Efficiency | Task preparation time and hours released | Manual versus AI-assisted comparison |
| Accuracy | Factual error, issue-detection and false-positive rates | Verified reference checks |
| Quality | Output completeness and requirement compliance | Standardised quality checklists |
| Rework | Editing time and revision cycles | Workflow records |
| Risk Mitigation | Unresolved information gaps and missed operational issues | Issue registers and verification records |
| Adoption | Staff satisfaction and prompt usage | Staff feedback and usage records |
| Strategic Value | Staff time redirected to strategic and client-facing activities | Workload allocation records |
| Governance | Approval compliance and data-handling incidents | Audit and incident records |

Success should be demonstrated through reduced preparation time and rework, maintained or improved output quality, effective risk controls and increased capacity for higher-value activities. Wider adoption should depend on whether these benefits justify implementation costs and residual risks.

**Supporting evidence:** Task-level assessments in Section 3, evaluation findings in Section 4 and scholarly and industry sources listed in [References](#references).

# 6. Risks, Governance & Human Oversight

## 6.1 Cross-Workflow Risks & Governance Controls

Effective prompting reduces but does not eliminate AI-related risks. Responsible implementation requires both prompt-level safeguards and organisational governance to protect service quality, client confidentiality and decision-making integrity (Autio et al., 2024; OAIC, 2024).

**Table 48. Cross-Workflow Risks & Governance Controls**
| Risk | Business Impact | Governance Control |
|---|---|---|
| Hallucination | Unsupported campaign insights, inaccurate reports and invented commitments | Ground outputs in supplied evidence and independently verify material claims |
| Analytical bias | Inappropriate performance assessments, uneven client treatment and misprioritised actions | Apply consistent assessment criteria, evaluate input limitations and require specialist review |
| Incomplete or unreliable inputs | Incorrect classifications, misleading analysis and reporting errors | Validate inputs, flag uncertainty and withhold unreliable metrics |
| Privacy and confidentiality | Exposure of commercially sensitive or personal client information | Minimise sensitive inputs, use approved AI environments and review data retention and processing settings |
| Information security | Unauthorised access, cross-client contamination and prompt injection | Restrict access, separate client records and treat external content as untrusted data |
| Automation bias | Acceptance of inaccurate AI findings or inappropriate recommendations | Require independent verification, staff training and clear accountability |
| Unauthorised decisions | Unapproved expenditure, campaign changes or client commitments | Restrict execution permissions and require authorised human approval |
| Model variability | Inconsistent outputs and declining reliability following model changes | Maintain version control, regression testing and incident monitoring |

Additional testing identified residual classification errors, unsupported recommendations and unnecessary corrections despite improved baseline performance. These findings demonstrate that prompt constraints cannot substitute for independent verification and professional judgement.

## 6.2 Human Oversight & Accountability

Human oversight is embedded at workflow handovers and decision points, with verification and approval responsibilities assigned to the relevant business roles.

**Table 49. Human Oversight & Accountability**
| Workflow | Responsible Role | Verification & Decision Authority |
|---|---|---|
| WF01 — Client Onboarding | Account Manager | Verify client information and approve communications and meeting plans |
| WF02 — Campaign Planning & Changes | Digital Marketing Specialist / Authorised Decision-Maker | Verify KPI assessments and financial impacts; obtain required approvals before implementation |
| WF03 — Campaign Monitoring & Issue Response | Marketing Analyst / Digital Marketing Specialist / Account Manager | Verify data readiness and analytical findings, coordinate issue responses and obtain authorised approval for escalation or campaign changes |
| WF04 — Client Reporting & Follow-Up | Account Manager | Verify action updates, resolve confirmed reporting issues and approve client delivery |

The library supports AI-assisted preparation, analysis and verification rather than autonomous execution. AI must not independently authorise expenditure, implement campaign changes, escalate issues, approve commitments or distribute client communications.

Before wider deployment, management should validate security controls, staff readiness, output reliability and approval compliance through a controlled pilot. Material errors or governance incidents should trigger investigation, remediation and, where necessary, suspension of the affected prompt.

**Supporting documentation:** [Workflow Guides](workflows/README.md), evaluation findings in Section 4 and scholarly and regulatory guidance listed in [References](#references).

# 7. Implementation Recommendation & Conclusion

## 7.1 Implementation Recommendation

A controlled, phased adoption approach is recommended because AI effectiveness varies across business tasks (Dell’Acqua et al., 2026).

Initial implementation should prioritise P01, P02 and P06 due to their high automation potential, measurable operational benefits and manageable risks. P01 and P02 enable testing of connected administrative tasks, while P06 evaluates AI-assisted analytical work and represents the largest individual projected time-saving opportunity. P05 should support P06 where data readiness has not been independently verified.

**Table 50. Phased Implementation Roadmap**
| Stage | Recommended Action | Decision Criteria |
|---|---|---|
| 1. Pilot | Establish manual performance baselines and pilot selected prompts using approved data, trained staff and defined oversight | Confirm operational suitability, input readiness and adherence to governance requirements |
| 2. Evaluate & Refine | Compare manual and AI-assisted workflows across efficiency, accuracy, quality, rework, risk mitigation, staff adoption and approval compliance | Demonstrate measurable business benefits without compromising service quality or accountability |
| 3. Scale | Extend successful prompts across workflows and assess opportunities for system integration | Confirm sustainable benefits, acceptable residual risks, cost-effectiveness and management approval |

High-risk activities involving expenditure, escalation and client reporting should retain enhanced verification and approval controls. Wider adoption should proceed only when demonstrated operational and strategic benefits justify implementation and ongoing governance costs.

## 7.2 Conclusion

The proposed library provides ten reusable, iteratively refined prompts across four digital marketing agency workflows. Testing demonstrated improved output quality, consistency and usability, while illustrative workload modelling indicates potential annual time savings of **1,194.4 staff hours (65.6%), equivalent to AUD $59,720 in labour capacity**.

Beyond efficiency, the solution could reduce errors and rework, strengthen service consistency and client trust, and release staff capacity for campaign optimisation, strategic planning and client engagement.

Management should approve a controlled pilot to validate these benefits before wider adoption, supporting sustainable agency growth while retaining professional judgement, responsible AI governance and human accountability.



# References
Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial intelligence risk management framework: Generative artificial intelligence profile* (NIST AI 600-1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.600-1

Dell’Acqua, F., McFowland, E., III, Mollick, E., Lifshitz, H., Kellogg, K. C., Rajendran, S., Krayer, L., Candelon, F., & Lakhani, K. R. (2026). Navigating the jagged technological frontier: Field experimental evidence of the effects of artificial intelligence on knowledge worker productivity and quality. *Organization Science*, *37*(2), 403–423. https://doi.org/10.1287/orsc.2025.21838

Google. (2019). *About conversion tracking - Google ads help*. Google.Com. https://support.google.com/google-ads/answer/1722022?hl=en-AU

Harkness, L., Robinson, K., Stein, E., & Wu, W. (2023, December 5). *How generative AI can boost consumer marketing | McKinsey*. Mckinsey & Company. https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/how-generative-ai-can-boost-consumer-marketing

IPC. (2026, April 30). *Guide – privacy risks associated with the use of generative AI tools*. Information and Privacy Commission New South Wales. https://www.ipc.nsw.gov.au/resources/guide-privacy-risks-associated-use-generative-ai-tools

Kalyan, P., Ramulu, P. J., & Mudem, P. (2026). Impact of generative AI tools on employee productivity,job satisfaction, and workforce engagement: A study of knowledge-based organizations. *International Journal of AI Electrical Civil and Mechanical Engineering*, *2*(3), 400–407. https://doi.org/10.64751/8cq5ay88

Noy, S., & Zhang, W. (2023). Experimental evidence on the productivity effects of generative artificial intelligence. *Science*, *381*(6654), 187–192. https://doi.org/10.1126/science.adh2586

OAIC. (2024, October 21). *Guidance on privacy and the use of commercially available AI products*. OAIC. https://www.oaic.gov.au/privacy/privacy-guidance-for-organisations-and-government-agencies/guidance-on-privacy-and-the-use-of-commercially-available-ai-products

Puran Parsani. (2024, May 22). *Generative AI can enhance the quality of professional writing By 18%*. Cut the SaaS. Medium. https://medium.com/cut-the-saas/generative-ai-can-enhance-the-quality-of-professional-writing-by-18-56d26b5c670c

White, J., Fu, Q., Hays, S., Sandborn, M., Olea, C., Gilbert, H., Elnashar, A., Spencer-Smith, J., & Schmidt, D. C. (2023). A prompt pattern catalog to enhance prompt engineering with ChatGPT. *arXiv:2302.11382 [Cs]*. https://arxiv.org/abs/2302.11382

Wildali, M. (2025). Digital Marketing: Strategies, Challenges, and Opportunities in the Digital Technology. *ResearchGate*, *15*(1). https://doi.org/10.31559/GJEB2025.15.1.32x
