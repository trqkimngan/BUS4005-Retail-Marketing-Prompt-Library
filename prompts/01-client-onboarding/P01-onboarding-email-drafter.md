# P01 — Client Onboarding & Clarification Email Drafter

**Workflow:** WF01 — Client Onboarding  
**Workflow step:** Step 1 of 2  
**Intended user:** Account Manager  
**Current version:** v1.0  
**Status:** Drafted — not tested  
**Last updated:** 21 November 2026

---

## 1. Prompt Text (v1.0 — Initial Draft)

**Prompting strategy:** RACE framework (Role–Action–Context–Expected Output), with basic personalisation and constraints.

> Copy the prompt below into your AI tool. Replace all `[PLACEHOLDERS]` before running. Use the agency's standard New Client Intake Form and include any subsequent client updates.

```text
Role:
You are an Account Management Assistant at an Australian digital marketing agency specialising in Google Ads and Meta Ads.

Action:
Draft a warm, professional onboarding email for a new client. Acknowledge their business goals and requested services, and ask relevant questions if important information is missing or unclear.

Context:
Use the New Client Intake Form and any additional or updated information below. If the client has clearly updated an earlier detail, use the latest confirmed information. Do not invent missing information or promise campaign results.

Expected Output:
- An email subject line
- A personalised email of no more than 200 words
- A brief internal note highlighting any unresolved information

Tone: Warm, clear and professional.

New Client Intake Form:
[NEW_CLIENT_INTAKE_FORM]

Additional or Updated Client Information:
[CLIENT_UPDATES]
```

**Placeholders to fill:**

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[NEW_CLIENT_INTAKE_FORM]` | Completed standard New Client Intake Form | Agency onboarding form | Yes |
| `[CLIENT_UPDATES]` | Additional or corrected information received after intake | Client emails, messages or meeting notes | No — enter `None` if unavailable |

**Input guidance:** The New Client Intake Form contains eight standard fields: business identity, primary contact, requested services, business objective, target market, budget, commencement timing and existing advertising arrangements. Include the dates of client updates where available.


## 2. Intended Workflow or Task

**Business function:** Client Account Management  
**Trigger:** New-client intake received  
**Responsible user:** Account Manager  
**Output:** Personalised onboarding or clarification email  
**Next step:** Account Manager review and communication → P02 Kick-Off & Meeting Planner

The Account Manager checks the email, confirms the information and approves communication. The verified information and remaining questions support P02's meeting preparation.


## 3. Problem Being Solved

Account Managers repeatedly draft personalised onboarding emails using intake forms and follow-up correspondence. Manual drafting can result in inconsistent communication, overlooked client updates and unnecessary clarification questions.

P01 standardises initial client communication while adapting to each client's information and requirements.


## 4. Automation Potential

**Level: High — email drafting**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — similar communication is required for each new client |
| Data availability | Standard intake form and client updates |
| Human judgement | Required to verify information and approve communication |
| Integration potential | Could support CRM-based onboarding and email preparation |
| Expected benefit | Reduced drafting effort and improved communication consistency; not yet measured |

**Human-in-the-loop:** The Account Manager checks client details, clarification questions and wording before sending.


## 5. Risks and Limitations

| Risk / Limitation | Level | Mitigation |
|---|---|---|
| Incorrect or outdated client information | Medium | Review intake and updates; Account Manager verification |
| Irrelevant or unnecessary questions | Medium | Request only important unresolved information |
| Invented commitments or campaign promises | High | Explicit exclusions and mandatory human review |
| Generic or unsuitable tone | Low | Personalisation instructions and Account Manager editing |
| Confidential information disclosed | High | Use approved AI tools and minimise client data |

**Overall risk rating:** Medium — preliminary, with mandatory human review.

**Operational boundary:** The prompt drafts communications only; it cannot send emails, approve budgets or confirm campaign commitments.

## 6. Version History

| Prompt Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial RACE-based prompt with client information, basic clarification instructions and a 200-word limit | Not yet tested | Pending |

*Future versions will be developed from observed test findings.*

## 7. Iteration & Testing Evidence

**Test approach:** Use a synthetic intake form and client updates, with predefined expected email content and clarification requirements.

| Evaluation Criterion | v1.0 Result |
|---|---|
| Accurate client information | Not yet tested |
| Correct handling of updated information | Not yet tested |
| Relevant clarification questions | Not yet tested |
| No invented information or commitments | Not yet tested |
| Professional tone and format | Not yet tested |
| Editing required before sending | Not yet tested |

**Supporting evidence:** Test inputs, expected-output criteria, actual AI responses and future version comparisons will be linked after testing.


## Related Prompts & Navigation

- **Next in chain:** [P02 — Client Kick-Off & Meeting Planner](P02-kickoff-planner.md)
- **Parent workflow:** [WF01 — Client Onboarding](../../workflows/WF01-client-onboarding.md)
- **Library index:** [README.md](../../README.md)
