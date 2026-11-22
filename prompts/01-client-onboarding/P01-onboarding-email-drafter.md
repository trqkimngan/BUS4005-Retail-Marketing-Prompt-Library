# P01 — Client Onboarding & Clarification Email Drafter

**Workflow:** WF01 — Client Onboarding  
**Step:** 1 of 2 | **User:** Account Manager  
**Current version:** v1.1 | **Status:** Baseline test pending  
**Updated:** 22 November 2026

## 1. Prompt Text (Current Version: v1.1)

**Strategy:** RACE (Role–Action–Context–Expected Output), personalisation, grounding and output constraints.

> Copy the prompt below into an AI tool and replace both [PLACEHOLDERS] with the relevant client information. Enter `None` if no client updates are available.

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

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[NEW_CLIENT_INTAKE_FORM]` | Completed standard New Client Intake Form | Agency onboarding form | Yes |
| `[CLIENT_UPDATES]` | Additional or corrected information received after intake | Client emails, messages or meeting notes | No — enter `None` if unavailable |

**Input guidance:** The standard intake form contains eight fields: business identity, primary contact, requested services, business objective, target market, budget, commencement timing, and existing marketing or advertising arrangements. Include dates of client updates where available.

## 2. Intended Workflow or Task

**Trigger:** New-client intake received  
**Output:** Draft onboarding email and internal note  
**Next step:** Account Manager approval → P02 Kick-Off & Meeting Planner

P01 reviews intake information and client updates, identifies unresolved details and drafts an appropriate email. The Account Manager verifies and sends the communication. Confirmed information and outstanding questions inform P02.

**Boundary:** Campaign strategy, KPI selection, budget allocation and technical implementation are outside P01's scope.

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

*All estimates are illustrative and require operational validation. Actual savings depend on client complexity, output quality and review effort.*

## 5. Risks and Limitations
| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Incorrect or outdated information | Medium | Miscommunication and reduced client trust | Verify details against the latest client correspondence |
| Missing or conflicting details | Medium | Delayed onboarding or incorrect assumptions | Flag unresolved conflicts and request confirmation |
| Unnecessary clarification questions | Medium | Client frustration and additional follow-up | Prioritise essential questions; defer detailed matters to kick-off |
| Premature welcome or unsupported commitments | High | Misleading expectations and reputational damage | Check relationship status; avoid unapproved promises |
| Unsuitable or generic tone | Low | Poor first impression and weaker engagement | Personalise the draft; Account Manager reviews tone |
| Confidentiality or privacy breaches | High | Client data exposure and potential compliance consequences | Use approved AI tools, minimise sensitive data and restrict access |

**Overall risk:** Medium, assuming appropriate data controls and mandatory human review.

**Operational boundary:** AI cannot independently verify client claims, send emails, approve budgets or commit the agency to actions.

## 6. Version History & Audit Log

| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial RACE prompt with client intake, updates, clarification instructions and a 200-word limit | Correct personalisation and updated budget; internal note was lengthy and some clarification questions were unnecessary | Strong initial drafting, but clearer output and question-prioritisation constraints are needed |
| **v1.1** | Refined the subject-line instruction, prioritised essential questions and limited the internal note | Testing pending | Pending evaluation |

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
**Test:** WF01-T01 — GlowCo Skincare  
**Overall score:** 4.33/5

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

**Test outcome:** Pending.

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Compare prompt versions using identical synthetic inputs and evaluation criteria.

**Platform:** ChatGPT  
**Scenario:** WF01-T01 — GlowCo Skincare  
**Inputs:** [Client Intake Form](../../test-data/WF01-client-onboarding/new-client-intake-sample.md) and [Client Updates](../../test-data/WF01-client-onboarding/client-updates.md)

Run each version in a fresh conversation using the same model where possible. Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Client information accuracy | Correct business, objectives and services |
| Updated information handling | Correctly applies client corrections |
| Clarification relevance | Necessary questions without repetition |
| Factual grounding | No invented facts or commitments |
| Email quality | Professional, personalised and within 200 words |
| Human editing required | Minimal factual and wording corrections |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. For editing effort, 5 means little or no correction is needed. The overall score is the average of the six criteria.

### 7.2 A/B Test Results & Version Comparison

| Criterion | v1.0 (/5) | v1.1 (/5) | v1.2 (/5) |
|---|---:|---:|---:|
| Client information accuracy | 5 | — | — |
| Updated information handling | 5 | — | — |
| Clarification relevance | 4 | — | — |
| Factual grounding | 5 | — | — |
| Email quality | 4 | — | — |
| Human editing required | 3 | — | — |
| **Overall average (/5)** | **4.33** | **—** | **—** |

**v1.0 findings:** The response accurately represented client information and the updated budget. Improvements are needed in subject-line suitability, clarification priorities and internal-note conciseness.

**Evidence:** [v1.0 ChatGPT output](../../evaluations/P01/v1.0-output.md)

**v1.1 findings:** Pending testing using the same GlowCo inputs.

## Related Prompts & Navigation

- **Next:** [P02 — Client Kick-Off & Meeting Planner](P02-kickoff-planner.md)
- **Workflow:** [WF01 — Client Onboarding](../../workflows/WF01-client-onboarding.md)
- **Library:** [README.md](../../README.md)
