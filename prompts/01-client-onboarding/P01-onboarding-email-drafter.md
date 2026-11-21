# P01 — Client Onboarding & Clarification Email Drafter

**Workflow:** WF01 — Client Onboarding  
**Workflow step:** Step 1 of 2  
**Intended user:** Account Manager  
**Current version:** v1.0  
**Status:** Drafted — not tested  
**Last updated:** 21 November 2026

## 1. Prompt Text (v1.0 — Initial Draft)

**Prompting strategy:** Role-based prompting, conditional instructions and personalisation.

> Copy the prompt below into your AI tool. Replace all `[PLACEHOLDERS]` before running. Use the agency's standard New Client Intake Form and include any subsequent client updates.

```text
You are an Account Management Assistant at an Australian digital marketing agency specialising in Google Ads and Meta Ads.

Draft a warm, professional onboarding email for a new client using the information provided.

Review the New Client Intake Form and any additional client updates before writing.

Instructions:
1. Thank the client and acknowledge their business goals and requested services.
2. If important onboarding information is missing, unclear or contradictory, include relevant clarification questions.
3. If the client has explicitly corrected earlier information, use the updated details and avoid asking questions already answered.
4. If no important clarification is required, prepare a welcome and next-steps email instead.
5. Do not invent information, confirm unapproved budgets or promise campaign outcomes.

Output:
- Email subject line
- Professional email body (maximum 200 words)
- Brief internal note listing any unresolved information for the Account Manager

Tone: Warm, clear and professional.
The email must be ready for human review, not automatic sending.

NEW CLIENT INTAKE FORM:
[NEW_CLIENT_INTAKE_FORM]

ADDITIONAL OR UPDATED CLIENT INFORMATION:
[CLIENT_UPDATES]
```

**Placeholders to fill:**

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[NEW_CLIENT_INTAKE_FORM]` | Completed standard New Client Intake Form | Agency onboarding form | Yes |
| `[CLIENT_UPDATES]` | Additional, corrected or updated information received after the form | Client emails, messages or meeting notes | No — enter `None` if unavailable |

**Input guidance:** The New Client Intake Form contains the agency's eight core fields: business identity, primary contact, requested services, business objective, target market, budget context, commencement timing and existing advertising arrangements. Include the dates of subsequent updates where available.


## 2. Intended Workflow or Task

**Business function:** Client Account Management  
**Trigger:** New-client intake received  
**Responsible user:** Account Manager  
**Output:** Personalised onboarding or clarification email  
**Next step:** Account Manager review and communication → P02 Kick-Off & Meeting Planner

P01 is the first step in the client onboarding workflow. The Account Manager reviews the draft, confirms relevant client information and sends the approved email. The confirmed details and outstanding questions then support P02's kick-off preparation.


## 3. Problem Being Solved

Account Managers repeatedly prepare personalised onboarding emails using client intake forms and follow-up correspondence. This manual process can lead to inconsistent communication, overlooked updates and unnecessary clarification questions.

P01 helps standardise initial client communication while tailoring each email to the client's information and outstanding needs.


## 4. Automation Potential

**Level: High — email drafting**

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — similar onboarding communications are prepared for new clients |
| Data availability | Standard intake forms and subsequent client correspondence |
| Human judgement | Required to verify client details, questions and commitments |
| Integration potential | Could support CRM-based onboarding and email drafting |
| Expected business benefit | Reduced drafting effort, more consistent communication and fewer unnecessary follow-ups; not yet measured |

**Human-in-the-loop:** The Account Manager reviews the draft for factual accuracy, relevance and appropriate wording before sending it.


## 5. Risks and Limitations

| Risk / Limitation | Level | Mitigation |
|---|---|---|
| Incorrect or outdated client details | Medium | Review both the intake form and explicit updates; Account Manager verifies the draft |
| Unnecessary or irrelevant questions | Medium | Ask only about important unresolved onboarding information |
| Invented commitments or campaign promises | High | Explicit exclusions and mandatory review before sending |
| Generic or unsuitable communication | Low | Client-specific information, professional tone and human editing |
| Confidential client information disclosed | High | Use authorised AI tools and minimise unnecessary personal information |

**Overall risk rating: Medium** — preliminary rating, assuming human review and appropriate information safeguards.

**Operational boundary:** AI prepares an email draft only. It cannot independently contact the client, approve budgets, confirm campaign requirements or promise results.


## 6. Version History

| Prompt Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| v1.0 | Initial draft using role-based prompting, conditional email instructions, client updates and output constraints | Not yet tested | Pending |

*Future versions will be created based on actual testing results and documented improvements.*


## 7. Iteration & Testing Evidence

**Testing approach:** Run P01 using a synthetic New Client Intake Form and client updates. Compare the output against predefined expected information and communication requirements.

| Evaluation Criterion | v1.0 Result |
|---|---|
| Accurate client information | Not yet tested |
| Correct handling of updated information | Not yet tested |
| Relevant clarification questions | Not yet tested |
| No invented facts or commitments | Not yet tested |
| Professional tone and email structure | Not yet tested |
| Output usability and editing required | Not yet tested |

**Supporting evidence:** Synthetic inputs, expected-output criteria, exact prompt versions and actual AI responses will be linked here as testing progresses.


## Related Prompts & Navigation
- **Next in chain:** [P02 — Client Kick-Off & Meeting Planner](P02-kickoff-planner.md)
- **Parent workflow:** [WF01 — Client Onboarding](../../workflows/WF01-client-onboarding.md)
- **Library index:** [README.md](../../README.md)
