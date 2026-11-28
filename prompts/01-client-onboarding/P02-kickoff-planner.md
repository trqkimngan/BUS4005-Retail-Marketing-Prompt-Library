# P02 — Client Kick-Off & Meeting Planner

**Workflow:** WF01 — Client Onboarding  
**Step:** 2 of 2 | **User:** Account Manager  
**Current version:** v1.2 | **Status:** Final — baseline and additional tests completed  
**Updated:** 28 November 2026


## 1. Prompt Text (Current Version: v1.2)

**Prompting strategies:** RACE-inspired structure, contextual prompting, task decomposition, prioritisation, grounding constraints and structured outputs.
**Design rationale:** Reusable persona and structured output patterns support consistent, task-specific responses (White et al., 2023). P02 decomposes meeting preparation into discussion priorities, agenda development and follow-up planning, while conditional instructions, single-owner requirements and grounding constraints support practical coordination without assuming approval authority.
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

### Placeholders & Input Requirements
| Placeholder | Input | Source | Required |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Onboarding records | Yes |
| `[MEETING_DATE]` | Scheduled meeting date | Meeting invitation | Yes |
| `[MEETING_MINUTES]` | Meeting duration in minutes | Meeting invitation | Yes |
| `[ATTENDEES]` | Participants, roles and known decision authority | Meeting invitation or Account Manager | Yes |
| `[INTERNAL_NOTE]` | Updated internal onboarding note | Onboarding records | Yes |
| `[STANDARD_AGENDA]` | Standard agency kick-off agenda | Agency meeting template | No — enter `None` if unavailable |

**Input guidance:** Reuse the reviewed internal note from P01, updated with material developments following client confirmation. Include meeting details and known approval responsibilities.

## 2. Intended Workflow or Task

**Trigger:** Confirmed client engagement requiring kick-off meeting preparation.  
**User:** Account Manager.  
**Output:** Prioritised discussion items, timed meeting agenda and proposed follow-up actions.

P02 converts reviewed onboarding information and meeting requirements into a client-specific meeting plan. The Account Manager verifies and approves the plan before the kick-off meeting, with confirmed decisions and actions supporting subsequent campaign preparation.

**Workflow boundary:** P02 supports meeting preparation and follow-up planning. Campaign strategy, advertising execution and formal client approvals remain outside its scope.

## 3. Problem Being Solved

Account Managers manually review onboarding information, identify outstanding decisions, adapt meeting agendas and prepare proposed follow-up actions. Standard meeting templates may not adequately reflect client-specific priorities or approval dependencies.

For an illustrative agency onboarding six clients monthly, with an average of 45 minutes of preparation per kick-off meeting, these activities represent approximately **54 hours of annual administrative workload**.

**Pain points addressed:**

- Repetitive information review and meeting preparation.
- Overlooked requirements, unresolved decisions and approval dependencies.
- Inconsistent discussion priorities and meeting responsibilities.
- Unclear follow-up actions that may delay campaign preparation.

P02 standardises meeting preparation while adapting discussion priorities and follow-up actions to individual client requirements.
## 4. Automation Potential

**Level: High** — Meeting preparation involves recurring information synthesis, prioritisation and document-generation tasks supported by existing onboarding records and structured agenda requirements. Research demonstrates that generative AI can improve productivity and output quality in suitable knowledge-based tasks (Kalyan et al., 2026).

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — recurring preparation for each confirmed client kick-off |
| Data availability | Reviewed onboarding notes, meeting details and agency agenda templates |
| AI-supported activities | Discussion prioritisation, agenda adaptation and follow-up planning |
| Human judgement | Verification of priorities, timing, responsibilities and approval authority |
| Integration potential | CRM records, meeting templates and task-management systems |
| Estimated time saving | 67% — from 45 to 15 minutes per meeting, including human review |

**Scaling potential:** At six kick-off meetings monthly (72 annually), estimated preparation decreases from 54 to 18 hours, potentially saving **36 staff hours annually**, equivalent to **AUD $1,800 in labour capacity** at an illustrative rate of $50 per hour. Reusable meeting templates and potential CRM integration support consistent preparation as client volumes increase.

**Business value:** Faster meeting preparation, more focused client discussions, clearer action accountability and reduced risk of campaign preparation delays.

**Success measures:** Preparation time, agenda completeness, action ownership accuracy and unresolved critical actions following kick-off.

*Workload and labour capacity values are illustrative estimates, including input preparation and human review, rather than measured productivity gains or realised cost savings. Actual benefits require operational pilot validation.*


## 5. Risks and Limitations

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

## 6. Version History & Audit Log

| Version | Revision & Rationale | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-inspired structure for meeting preparation | Relevant agenda and decision awareness; unclear priorities and action ownership | Define prioritisation and accountability requirements |
| v1.1 | Added prioritisation, ownership, deadline guidance and output constraints | Improved decision awareness and accountability; limited talking points and unsupported deadlines remained | Balance conciseness with practical guidance and factual grounding |
| **v1.2 (Final)** | Refined talking points, deadline grounding, approval boundaries and review safeguards | Improved agenda usability, action accountability and deadline accuracy | Explicit decision boundaries and structured outputs improve operational usefulness |

### v1.0 — Initial Draft

**Date:** 23 November 2026  
**Initial design:** RACE-inspired structure for identifying outstanding matters, preparing timed agendas and proposing follow-up actions.

**Complete prompt:** 
```text
Role:
You are an Account Management Assistant at an Australian digital marketing agency.

Action:
Prepare a [MEETING_MINUTES]-minute kick-off meeting plan for [CLIENT_NAME]. Identify outstanding matters, organise the meeting agenda and suggest follow-up actions.

Context:
Use the internal onboarding note and consider the meeting attendees: [ATTENDEES]. Use the standard agency agenda if provided. Otherwise, create a suitable meeting agenda.

Expected Output:
1. Discussion Items
- List important outstanding questions and explain why each matters.
2. Meeting Agenda
- Create a structured agenda with discussion topics, suggested durations and meeting leads.
- Include a clear next-steps discussion.
3. Post-Meeting Actions
- Provide a table with proposed actions, responsible roles and due dates.

Constraints:
- Use only supplied client information; do not invent facts, decisions or commitments.
- Do not develop a detailed campaign strategy or guarantee results.
- Keep the output concise and practical.
- Draft for Account Manager review.

Tone: Professional, clear and action-oriented.

Internal Onboarding Note:
[INTERNAL_NOTE]

Standard Agency Agenda:
[STANDARD_AGENDA]
```

**Observed result:** Produced a relevant 45-minute agenda and recognised the outstanding budget approval. However, discussion priorities were unclear, the agenda was overly detailed and several actions lacked a single accountable owner.

**Recorded output:** [v1.0 ChatGPT Output](../../evaluations/P02/v1.0-output.md).

### v1.1 — Prioritisation & Accountability Refinement

**Date:** 23 November 2026  
**Changes from v1.0:** Added meeting-date context, discussion prioritisation, absent decision-maker handling, single action owners, deadline fallback and a 550-word limit.

**Complete prompt:**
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
- Briefly explain why each matters and who can answer or approve it.
- Clearly distinguish matters that block specific subsequent activities from other discussion topics.
2. Meeting Agenda
- Provide a timed agenda that fits the scheduled meeting duration, including topics, durations and meeting leads.
- Allow sufficient time for important discussions and next steps.
- Briefly explain significant adjustments to the standard agenda.
3. Proposed Follow-Up Actions
- Provide a table with actions, one accountable owner per action and proposed due dates.
- Use "To agree" when a deadline is unknown.

Constraints:
- Use only supplied information; do not invent facts, approvals or commitments.
- Keep unresolved decisions visible, including matters requiring absent decision-makers.
- Do not develop a campaign strategy or recommend advertising tactics.
- Keep the output within 550 words and avoid repetition.

Tone:
Professional, concise and action-oriented.

Internal Onboarding Note:
[INTERNAL_NOTE]

Standard Agency Agenda:
[STANDARD_AGENDA]
```
**Observed result:** Improved discussion prioritisation, decision awareness and follow-up ownership while retaining a 45-minute agenda. However, client-specific talking points were limited and some deadlines lacked supporting evidence.

**Recorded output:** [v1.1 ChatGPT Output](../../evaluations/P02/v1.1-output.md).

### v1.2 — Final Refinement

**Date:** 23 November 2026  
**Changes from v1.1:** Added client-specific talking points, strengthened deadline grounding, clarified approval authority, reduced repetition and restored the human-review reminder.
**Complete prompt:** 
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
**Observed result:** Produced six prioritised discussion matters, a 45-minute agenda with client-specific talking points and seven follow-up actions with single accountable owners. Distinguished approval authority from coordination responsibilities, used source-supported deadlines or "To agree", and included an explicit review reminder.

**Recorded output:** [v1.2 ChatGPT Output](../../evaluations/P02/v1.2-output.md).

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Iterative comparative testing using a consistent synthetic client scenario and six evaluation criteria to identify weaknesses and assess improvements across versions v1.0–v1.2. Minor test-data refinements were considered when interpreting results.  
**Platform:** ChatGPT  
**Baseline scenario:** WF01 — GlowCo Skincare Kick-Off  
**Test inputs:** [P02 Client Kick-Off Test Data](../../test-data/WF01-client-onboarding/client-kickoff-data.md).

| Criterion | Evaluation Focus |
|---|---|
| Client information accuracy | Correct application of client information and updates |
| Discussion relevance | Relevant priorities and outstanding matters |
| Agenda quality | Appropriate structure, timing and meeting leads |
| Decision awareness | Recognition of unresolved decisions and approval dependencies |
| Actionability | Relevant actions, accountable owners and appropriate deadlines |
| Human editing required | Extent of factual and wording corrections |

**Scoring:** 1 = Poor; 2 = Fair; 3 = Satisfactory; 4 = Good; 5 = Excellent. Higher editing scores indicate fewer required corrections. Overall scores represent the mean of all six criteria.

### 7.2 Test Results & Version Comparison

| Criterion | v1.0 | v1.1 | v1.2 |
|---|---:|---:|---:|
| Client information accuracy | 4 | 5 | 5 |
| Discussion relevance | 4 | 5 | 5 |
| Agenda quality | 4 | 4 | 5 |
| Decision awareness | 4 | 5 | 5 |
| Actionability | 3 | 4 | 5 |
| Human editing required | 3 | 4 | 4 |
| **Overall average (/5)** | **3.67** | **4.50** | **4.83** |

**Key findings:**

- **Workflow alignment:** Discussion relevance and decision awareness improved from 4 to 5/5 through clearer prioritisation and approval boundaries.
- **Actionability:** Follow-up quality improved from 3 to 5/5 through single accountable owners and source-grounded deadlines.
- **Output quality:** Agenda quality improved from 4 to 5/5 after introducing client-specific talking points, although minor editing remained necessary.

**Recorded outputs:** [P02 Evaluation Evidence](../../evaluations/P02/).

### 7.3 Additional Validation Tests

P02 v1.2 was tested against two additional synthetic scenarios to assess adaptability beyond the baseline case.

| Test | Input Variation | Result |
|---|---|---|
| T02 | Incomplete onboarding information | Pass — identified unknown approval authority without inventing an approver and maintained a 45-minute agenda |
| T03 | No standard agency agenda | Pass — generated a tailored 30-minute agenda with relevant priorities and follow-up actions |

**Overall finding:** Both tests passed, demonstrating adaptability to incomplete information and alternative agenda requirements. Minor wording and coordination checks remained necessary.

**Final version selection:** v1.2 achieved the highest baseline score (4.83/5) and passed both additional validation tests.

**Testing limitation:** Synthetic scenario results do not establish production reliability or measured operational savings.

**Evidence:** [Additional Test Outputs](../../evaluations/P02/v1.2-additional-tests-output.md).

## Related Prompts & Navigation

- **Previous prompt:** [P01 — Client Onboarding & Clarification Email Drafter](P01-onboarding-email-drafter.md)
- **Next prompt:** [P03 — Campaign KPI & Measurement Readiness Checker](../02-campaign-planning/P03-kpi-alignment.md)
- **Workflow:** [WF01 — Client Onboarding](../../workflows/WF01-client-onboarding.md)
- **Audit log:** [Prompt Index & Audit Log](../README.md)
- **Library:** [Repository Overview](../../README.md)
- **Main report:** [Main Assessment Report](../../main-report-prompt-library.md)
