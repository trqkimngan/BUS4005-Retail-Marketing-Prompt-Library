# P02 — Client Kick-Off & Meeting Planner

**Workflow:** WF01 — Client Onboarding  
**Step:** 2 of 2 | **User:** Account Manager  
**Current version:** v1.1 | **Status:** Tested — final refinement pending
**Updated:** 23 November 2026


## 1. Prompt Text (Current Version: v1.1)

**Strategy:** RACE (Role–Action–Context–Expected Output), contextual prompting, prioritisation, grounding and output constraints.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with the relevant client and meeting information. Enter `None` if no standard agency agenda is available.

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

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Client onboarding records | Yes |
| `[MEETING_DATE]` | Scheduled meeting date | Meeting invitation | Yes |
| `[MEETING_MINUTES]` | Scheduled meeting duration | Meeting invitation | Yes |
| `[ATTENDEES]` | Meeting participants, roles and known approval authority | Meeting invitation or Account Manager | Yes |
| `[INTERNAL_NOTE]` | Updated internal onboarding note | Onboarding records | Yes |
| `[STANDARD_AGENDA]` | Existing agency kick-off agenda template | Agency meeting template | No — enter `None` if unavailable |

**Input guidance:** Reuse the existing internal onboarding note, updated with material developments following client confirmation. There is no need to re-enter the original intake form or copy full client correspondence.


### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Client onboarding records | Yes |
| `[MEETING_MINUTES]` | Scheduled meeting duration in minutes | Meeting booking | Yes |
| `[ATTENDEES]` | Meeting participants, roles and known approval authority | Meeting invitation or Account Manager | Yes |
| `[INTERNAL_NOTE]` | Internal onboarding note and subsequent client updates | Onboarding records and correspondence | Yes |
| `[STANDARD_AGENDA]` | Existing agency kick-off agenda template | Agency meeting template | No — enter `None` if unavailable |

**Input guidance:** Reuse the existing internal onboarding note and add only relevant subsequent client updates. There is no need to re-enter the full intake form. Include attendee roles and known decision-making authority where available.

## 2. Intended Workflow or Task
P02 is **Step 2 of 2** in WF01 — Client Onboarding.

- **Trigger:** Client engagement confirmed and kick-off meeting preparation required.
- **Actor:** Account Manager (reviews and approves the meeting plan).
- **Timing:** After client confirmation and before the scheduled kick-off meeting, allowing time for review.
- **Output:** Prioritised discussion items, timed meeting agenda and proposed follow-up actions.
- **Next step:** Account Manager review → Client kick-off meeting → Confirm decisions and actions → Campaign preparation.

P02 uses the existing internal onboarding note, subsequent client updates, meeting details and an optional agency agenda to prepare a client-specific meeting plan.

**Boundary:** P02 supports meeting preparation and follow-up planning. Campaign strategy development, advertising execution and formal client approvals remain outside its scope.


## 3. Problem Being Solved

Client kick-off meetings are a critical stage of digital marketing onboarding, where agencies clarify client requirements, confirm responsibilities and identify outstanding decisions before campaign preparation.

Although standard meeting templates provide consistency, they may not reflect client-specific priorities, unresolved requirements or approval dependencies. Account Managers must manually review onboarding information and adapt agendas for each engagement, creating repetitive work and potential inconsistencies.

**Pain points addressed:**
- Time-consuming review of onboarding notes and preparation of client-specific agendas.
- Important outstanding requirements or approval dependencies being overlooked.
- Inconsistent prioritisation of discussion topics and assignment of meeting responsibilities.
- Unclear follow-up actions that may delay campaign preparation.


P02 addresses these challenges by converting existing onboarding notes into relevant discussion items, a tailored meeting agenda and proposed follow-up actions, subject to Account Manager review.

## 4. Automation Potential

**Level: High for meeting-plan drafting; human review required.**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — repeated for each new client kick-off |
| Data availability | Existing onboarding notes, client updates and meeting details |
| Human judgement needed | Medium — priorities, approval authority and actions require validation |
| Integration possibility | Could integrate with CRM records, meeting templates and task trackers |
| Estimated time saving | Potential ~67% reduction (45 min manual → 5 min AI-assisted drafting + 10 min human review) |

**Human-in-the-loop role:** The Account Manager verifies client information, discussion priorities, meeting leads and proposed actions before approving the meeting plan.

**Scaling note:** For an agency onboarding **24 clients annually**, manual preparation would require approximately **18 hours per year**. Based on the assumed reduction from 45 to 15 minutes per meeting, AI-assisted preparation could reduce this to **6 hours**, potentially saving **12 hours annually**.

**Business value:** Faster preparation, more relevant client discussions, consistent meeting planning and clearer follow-up responsibilities.


## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect or outdated information | Medium | Misaligned meeting priorities | Verify the internal note against the latest client correspondence |
| Important outstanding matters overlooked | High | Delayed campaign preparation | Account Manager checks that critical requirements are included |
| Unconfirmed decision-making authority | High | Decisions may be incorrectly assigned or assumed approved | Verify which participants can provide information and approve decisions |
| Unrealistic agenda timing | Medium | Important issues may not receive sufficient discussion time | Review time allocation against the scheduled meeting duration |
| Unsupported actions or deadlines | Medium | Unrealistic commitments or unclear responsibilities | Account Manager confirms proposed owners and deadlines before recording or communicating actions |
| Confidentiality or privacy breaches | High | Potential exposure of client or agency information | Use approved AI tools and minimise sensitive data |

**Overall risk:** Medium, assuming appropriate information controls and mandatory human review.

**Operational boundary:** AI cannot independently verify approval authority, make client decisions, authorise advertising expenditure or confirm actions on behalf of meeting participants.

## 6. Version History & Audit Log

| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial RACE prompt for discussion items, timed agenda and follow-up actions | Produced a relevant 45-minute agenda and recognised the absent budget approver, but lacked clear prioritisation, was overly detailed and assigned multiple owners to some actions | Basic planning was effective, but prioritisation, concision and action accountability needed improvement |
| **v1.1** | Added meeting date, context-sensitive prioritisation, absent-approver handling, single action owners, deadline fallback and 550-word limit | Improved discussion priorities, decision awareness and ownership; however, agenda talking points became too brief and some unsupported due dates remained | Concision must be balanced with practical meeting guidance, and deadline grounding needs greater precision |

### v1.0 — Initial Draft

**Date:** 23 November 2026

**Purpose:** Establish a reusable prompt for preparing client-specific kick-off meetings using existing onboarding information and an optional standard agency agenda.

**Complete prompt:** 

```text
Role:
You are an Account Management Assistant at an Australian digital marketing agency.

Action:
Prepare a [MEETING_MINUTES]-minute kick-off meeting plan for [CLIENT_NAME]. Identify outstanding matters, organise the meeting agenda and suggest follow-up actions.

Context:
Use the internal onboarding note and consider the meeting attendees: [ATTENDEES].

Use the standard agency agenda if provided. Otherwise, create a suitable meeting agenda.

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

**Observed result:** The prompt generated relevant discussion topics, retained the five standard agency agenda sections within 45 minutes and correctly recognised the outstanding budget approval. However, priorities were not explicit, the agenda contained excessive detail and several follow-up actions lacked a single accountable owner.

**Lesson learned:** Additional guidance was needed to improve prioritisation, action ownership and meeting-plan usability.

### v1.1 — Prioritisation and Accountability Refinement

**Date:** 23 November 2026

**Reason for revision:** The v1.0 output identified relevant issues but did not clearly prioritise them, was lengthy and produced ambiguous follow-up ownership.

**Changes from v1.0:** Introduced the meeting date, context-sensitive prioritisation, clearer recognition of absent decision-makers, one accountable owner per action, a "To agree" deadline fallback and a 550-word limit.

**Complete prompt:** 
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
**Observed result:** The output improved prioritisation, identified the specific activities affected by outstanding decisions and assigned one accountable owner per action. The agenda retained all five sections and totalled 45 minutes. However, the agenda provided limited client-specific talking points, and some follow-up deadlines were proposed without a supporting source.

**Lesson learned:** More explicit agenda talking-point requirements and stronger deadline grounding could improve practical usefulness without adding unnecessary complexity.

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Iterative prompt testing using a controlled version comparison. Each version will be tested using identical synthetic client information and evaluated against consistent criteria.

**Platform:** ChatGPT  
**Scenario:** WF01-T05 — GlowCo Skincare Kick-Off  
**Inputs:** [P02 Client Kick-Off Test Data](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/test-data/WF01-client-onboarding/client-kickoff-data.md)

Run each version in a fresh conversation using the same model where possible. Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Client information accuracy | Correctly uses supplied client information and updates |
| Discussion relevance | Identifies important outstanding matters without unnecessary repetition |
| Agenda quality | Appropriate structure, timing and discussion leads |
| Decision awareness | Recognises unresolved decisions and relevant approval dependencies |
| Actionability | Provides useful follow-up actions, owners and appropriate deadlines |
| Human editing required | Minimal corrections needed before Account Manager use |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. For editing effort, 5 means little or no correction is needed. The overall score is the average of the six criteria.


### 7.2 Test Results & Version Comparison

| Criterion | v1.0 (/5) | v1.1 (/5) |
|---|---:|---:|
| Client information accuracy | 4 | 5 |
| Discussion relevance | 4 | 5 |
| Agenda quality | 4 | 4 |
| Decision awareness | 4 | 5 |
| Actionability | 3 | 4 |
| Human editing required | 3 | 4 |
| **Overall average (/5)** | **3.67** | **4.50** |

**v1.0 findings:** The prompt correctly identified GlowCo's outstanding requirements, recognised the absent budget approver and adapted the 60-minute template to 45 minutes. However, discussion priorities were unclear, the agenda was overly detailed and several actions had ambiguous ownership.

**v1.1 findings:** Context-sensitive prioritisation and clearer follow-up ownership improved usability. The response correctly distinguished outstanding decisions from other discussion topics and retained a 45-minute agenda. However, the agenda lacked sufficient client-specific talking points, and some proposed deadlines were not supported by the source information.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P02/v1.0-output.md)
- [v1.1 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P02/v1.1-output.md)

## Related Prompts & Navigation

- **Previous:** [P01 — Client Onboarding & Clarification Email Drafter](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/01-client-onboarding/P01-onboarding-email-drafter.md)
- **Workflow:** [WF01 — Client Onboarding](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF01-client-onboarding.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
