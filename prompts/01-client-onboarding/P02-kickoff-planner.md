# P02 — Client Kick-Off & Meeting Planner

**Workflow:** WF01 — Client Onboarding  
**Step:** 2 of 2 | **User:** Account Manager  
**Current version:** v1.0 | **Status:** Initial draft — testing pending  
**Created:** 23 November 2026

## 1. Prompt Text (Current Version: v1.0)

**Strategy:** RACE (Role–Action–Context–Expected Output), contextual prompting and structured output.

> Copy the prompt below into an AI tool and replace the [PLACEHOLDERS] with the relevant client and meeting information. Enter `None` if no standard agency agenda is available.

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

Standard Agency Agenda (optional):
[STANDARD_AGENDA]
```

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
- **Output:** Outstanding discussion items, timed meeting agenda and proposed follow-up actions.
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
| **v1.0** | Initial RACE prompt for discussion questions, meeting agenda and follow-up actions | Pending testing | Pending evaluation |

### v1.0 — Initial Draft

**Date:** 23 November 2026

**Purpose:** Establish a reusable prompt for preparing client-specific kick-off meetings using existing onboarding information and an optional standard agency agenda.

**Complete prompt:** See Section 1 — Prompt Text (Current Version: v1.0). Retain this initial wording when creating subsequent versions.

**Test outcome:** Pending.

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

**v1.0 test:** Pending.

**Evaluation focus:** Assess whether the initial prompt produces relevant discussion questions, a usable meeting agenda and appropriate follow-up actions without inventing client information or commitments.

**Evidence:** To be added after testing.

## Related Prompts & Navigation

- **Previous:** [P01 — Client Onboarding & Clarification Email Drafter](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/01-client-onboarding/P01-onboarding-email-drafter.md)
- **Workflow:** [WF01 — Client Onboarding](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF01-client-onboarding.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
