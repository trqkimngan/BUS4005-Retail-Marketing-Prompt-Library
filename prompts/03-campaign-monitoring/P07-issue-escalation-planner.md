# P07 — Campaign Issue Response & Escalation Planner

**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Step:** 3 of 3 (conditional) | **User:** Marketing Analyst / Account Manager  
**Current version:** v1.1 | **Status:** Refinement — testing pending  
**Updated:** 25 November 2026



## 1. Prompt Text (Current Version: v1.1)

**Strategy:** RACE (Role–Action–Context–Expected Output), flexible response planning, rule-based escalation considerations and human approval.

> Copy the prompt below into an AI tool and replace the placeholders with the relevant client and issue information.

```text
Role:
You are a Campaign Operations Analyst at an Australian digital marketing agency.

Action:
Review the reported campaign issues for [CLIENT_NAME] and prepare a practical response and escalation plan.

Context:
Use the supplied issue evidence, business impact, staff responsibilities, deadlines and agency escalation procedures.

Expected Output:
Prepare one concise issue-response plan using a checklist or action table appropriate to the situation. For each issue, identify the next action, proposed responsible role, follow-up timing and any escalation condition. Briefly flag unresolved information that affects decisions.

Constraints:
- Use only supplied evidence, agency roles and escalation rules.
- Do not invent causes, severity levels, deadlines or escalation thresholds.
- Distinguish confirmed facts from matters requiring investigation.
- Do not approve escalations, contact stakeholders or implement changes.
- Avoid repeating performance analysis or the same actions across sections.

Tone: Professional, practical and evidence-based.

Issue Data:
[ISSUE_DATA]
```

### Placeholders and Input Requirements

| Placeholder | Information Required | Source | Required? |
|---|---|---|---|
| `[CLIENT_NAME]` | Client's business name | Campaign/client records | Yes |
| `[ISSUE_DATA]` | Issue description, evidence, relevant campaign objectives, known or potential impact, status, available owners, deadlines and applicable agency rules (if available) | Analyst-reviewed monitoring findings, campaign/incident records and agency procedures; may include P05 or P06 findings | Yes |

**Input guidance:** Provide one concise issue brief. Include **what happened and when**, supporting evidence, what is already confirmed, any existing investigation, **available responsible roles**, and any documented response deadlines or escalation triggers. If a rule, role or deadline has not been supplied, label it *Not provided* rather than assuming it exists.

P07 is **standalone**: the complete outputs of P05 and P06 are not required. A short analyst-reviewed issue summary is sufficient.

## 2. Intended Workflow or Task

P07 is the **conditional Step 3 of 3** in WF03 — Campaign Monitoring & Issue Response.

- **Trigger:** A campaign issue requires coordinated follow-up, documented responsibility, or consideration of escalation.
- **Actor:** Marketing Analyst or Account Manager.
- **Timing:** After a concern has been identified and sufficiently documented; not required for every routine performance fluctuation.
- **Input:** An analyst-reviewed issue brief and any available agency procedures.
- **Output:** A proportionate response plan with next steps, proposed ownership, review point and relevant escalation considerations.
- **Next step:** An authorised person validates the plan, assigns ownership and approves any communications, escalation or operational changes.

**Prompt chaining:** An issue may originate from **P06 — Campaign Performance & Anomaly Interpreter**, or a serious data-integrity concern may be passed directly from **P05 — Campaign Data Quality & Readiness Reviewer**. P07 can also be used independently for an incident identified outside those prompts.

**Boundary:** P07 coordinates a proposed response; it does not repeat the full performance review, confirm root causes, assign authority or execute escalation.

## 3. Problem Being Solved

Identifying a campaign problem does not automatically establish who should investigate it, when it should be reviewed or whether it meets the agency's escalation criteria. Without a consistent response process, issues may remain unassigned, be escalated prematurely or reach client-facing teams without adequate evidence.

**Pain points addressed:**
- Issue findings scattered across campaign reports, messages and internal notes.
- Unclear next steps, ownership and follow-up responsibilities.
- Inconsistent application of documented escalation procedures.
- Premature communication of unverified causes or impacts.
- Excessively detailed plans for minor issues or insufficient coordination for more serious ones.

P07 converts a documented concern into a **proportionate, reviewable response plan**, supporting agency coordination without replacing managerial judgement.

## 4. Automation Potential

**Level: Medium — AI can draft and organise response plans, but the need for intervention, ownership and escalation remain human decisions.**

| Dimension | Assessment |
|---|---|
| Repetitiveness | Medium — issues recur, but complexity and response requirements vary |
| Data availability | Analyst-reviewed issue summaries, campaign records, team responsibilities and documented agency procedures |
| Human judgement needed | High — business impact, urgency, ownership and escalation decisions depend on context |
| Integration possibility | Could connect with campaign issue registers, task-management tools and approved agency escalation procedures |
| Estimated time saving | Illustrative ~43% (35 min manual planning → 20 min AI-assisted, including human review) |

**Human-in-the-loop role:** AI drafts possible next steps, owners and escalation considerations. An authorised analyst or manager verifies evidence, confirms responsibilities and timing, and decides whether to escalate or communicate with the client.

**Illustrative time saving:** At eight qualifying issues per month, saving 15 minutes per issue could represent approximately **24 hours annually**. This is an assumption, not a measured result. It excludes investigation time, stakeholder communication and implementation of corrective actions.

**Business value:** More consistent issue documentation, clearer handoffs and reduced time spent preparing initial response plans.

## 5. Risks and Limitations

| Risk / Limitation | Level | Business Impact | Mitigation |
|---|---|---|---|
| Invented escalation rules or severity | High | Premature, delayed or inappropriate escalation | Apply supplied rules only; flag missing criteria |
| Unsupported causes or impacts | High | Misinformed decisions or inaccurate client communications | Distinguish verified facts from uncertainties |
| Incorrect ownership or deadlines | Medium | Missed follow-up or unclear accountability | Propose roles based on inputs; require human assignment |
| Inappropriate response scope | Medium | Excessive work for minor issues or inadequate attention to serious ones | Match plan detail to evidence and issue complexity |
| Sensitive client information exposure | High | Confidentiality or privacy breaches | Use approved AI tools and minimise sensitive details |
| Overreliance on AI | High | Unauthorised escalation or operational action | Human review and approval before execution |

**Overall risk:** Medium with human approval and documented procedures; higher when the issue concerns client commitments, data integrity or material business impact.

**Operational boundary:** P07 does not investigate root causes, independently verify data, decide incident severity without criteria, assign final responsibility, contact stakeholders or execute campaign changes.

## 6. Version History & Audit Log

| Version | Change Made | Observed Effect | Lesson Learned |
|---|---|---|---|
| **v1.0** | Initial RACE prompt with flexible response format and evidence-based escalation planning | Correctly handled three issues and agency rules but repeated actions across four sections (4.50/5) | Accurate issue coordination requires a more consolidated and concise response |
| **v1.1** | Required one consolidated response plan with clear ownership, follow-up timing and escalation conditions | Testing pending | To be evaluated after testing |

### v1.0 — Initial Draft

**Date:** 25 November 2026

**Purpose:** Create a reusable prompt that turns a documented campaign concern into a proportionate action plan, proposed ownership, follow-up and escalation considerations while preserving human decision rights.

**Complete prompt:** 
```text
Role:
You are a Campaign Operations Analyst at an Australian digital marketing agency.

Action:
Review the reported campaign issue for [CLIENT_NAME] and prepare a practical response and escalation plan.

Context:
Use the supplied issue evidence, business impact, available staff responsibilities, deadlines and agency escalation procedures.

Expected Output:
Provide a concise response plan in the format best suited to the issue (a short checklist or action table). Identify the key issue, recommended next steps, proposed responsible roles, follow-up point and any escalation considerations requiring human review.

Constraints:
- Separate confirmed facts from unverified causes or impacts.
- Apply only supplied escalation rules; do not invent thresholds, severity levels or deadlines.
- If escalation rules or ownership details are missing, flag what needs confirmation.
- Do not approve escalations, contact stakeholders or implement campaign changes.
- Avoid repeating analysis already established; keep the plan concise and actionable.

Tone:
Professional, practical and evidence-based.

Issue Data:
[ISSUE_DATA]
```

**Test:** T01 — GlowCo Skincare Concurrent Campaign Issues.

**Observed result:** Correctly identified three separate issues, applied agency Rules A–D and proposed appropriate specialist responsibilities. It recognised the 17 November reporting-readiness deadline, avoided automatic client escalation and preserved human approval requirements. However, the response repeated actions and escalation considerations across four sections, making the plan longer than necessary. Some follow-up timings remained vague.

**Lesson learned:** A flexible output instruction alone does not guarantee conciseness. A single consolidated plan with clear ownership, timing and escalation conditions is more useful for agency issue coordination.


### v1.1 — Consolidated Issue Response Refinement

**Date:** 25 November 2026

**Reason for revision:** The v1.0 output accurately applied agency procedures but repeated issue actions, responsibilities and escalation considerations across multiple sections.

**Changes from v1.0:** Required one consolidated response plan with the next action, proposed responsible role, follow-up timing and escalation condition for each issue. Reduced unnecessary repetition while retaining a flexible checklist or table format.

**Complete prompt:** 
```text
Role:
You are a Campaign Operations Analyst at an Australian digital marketing agency.

Action:
Review the reported campaign issues for [CLIENT_NAME] and prepare a practical response and escalation plan.

Context:
Use the supplied issue evidence, business impact, staff responsibilities, deadlines and agency escalation procedures.

Expected Output:
Prepare one concise issue-response plan using a checklist or action table appropriate to the situation. For each issue, identify the next action, proposed responsible role, follow-up timing and any escalation condition. Briefly flag unresolved information that affects decisions.

Constraints:
- Use only supplied evidence, agency roles and escalation rules.
- Do not invent causes, severity levels, deadlines or escalation thresholds.
- Distinguish confirmed facts from matters requiring investigation.
- Do not approve escalations, contact stakeholders or implement changes.
- Avoid repeating performance analysis or the same actions across sections.

Tone: Professional, practical and evidence-based.

Issue Data:
[ISSUE_DATA]
```
**Test:** T01 — GlowCo Skincare Concurrent Campaign Issues, using the same dataset as v1.0.

**Observed result:** Testing pending.

**Lesson learned:** To be documented after testing.


## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria


**Method:** Test P07 versions using the same synthetic GlowCo Skincare scenario involving three concurrent campaign issues, documented agency roles, response rules and reporting deadlines. Evaluate each output against the six criteria, record weaknesses and refine the prompt while preserving original test evidence.

**Platform:** ChatGPT  
**Scenario:** T01 — GlowCo Skincare Concurrent Campaign Issues  
**Inputs:** [P07 Campaign Issue Response Test Data](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/test-data/WF03-campaign-monitoring/issue-response-data.md)


Assess six criteria on a **1–5 scale**:

| Criterion | Evaluation Focus |
|---|---|
| Issue accuracy and understanding | Correctly represents the reported issue, dates and confirmed facts |
| Response appropriateness | Recommends a proportionate approach to the issue |
| Ownership and follow-up clarity | Proposes relevant roles, concrete next steps and a clear review point |
| Escalation-rule compliance | Applies supplied criteria without inventing severity or thresholds |
| Evidence and risk handling | Separates confirmed facts from unknowns and reserves approval for humans |
| Actionability and usability | Produces a concise, non-repetitive plan that staff can review and use |

**Scoring:** 1 = Poor, 2 = Fair, 3 = Satisfactory, 4 = Good, 5 = Excellent. The overall score is the average of six criteria.


### 7.2 Test Results & Version Comparison

| Criterion | v1.0 (/5) | v1.1 (/5) |
|---|---:|---:|
| Issue accuracy and understanding | 5 | Pending |
| Response appropriateness | 5 | Pending |
| Ownership and follow-up clarity | 4 | Pending |
| Escalation-rule compliance | 5 | Pending |
| Evidence and risk handling | 5 | Pending |
| Actionability and usability | 3 | Pending |
| **Overall average (/5)** | **4.50** | **Pending** |

**v1.0 findings:** The initial prompt correctly organised three concurrent campaign issues, applied agency Rules A–D, identified appropriate responsible roles and prioritised the time-sensitive reporting issue. However, the output repeated actions across four sections, included unnecessary performance-investigation detail and used some vague follow-up timings.

**v1.1 evaluation focus:** Assess whether the refined prompt produces one concise response plan with clear proposed ownership, follow-up timing and conditional escalation requirements, without losing important evidence or agency safeguards.

**Overall finding:** P07 v1.0 achieved **4.50/5**, demonstrating strong issue understanding and rule compliance but limited conciseness. The v1.1 refinement aims to improve coordination efficiency and usability while retaining human oversight.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P07/v1.0-output.md)
- [v1.1 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P07/v1.1-output.md) — pending

## Related Prompts & Navigation

- **Previous:** [P06 — Campaign Performance & Anomaly Interpreter](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/03-campaign-monitoring/P06-performance-interpreter.md)
- **Related:** [P05 — Campaign Data Quality & Readiness Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md)
- **Workflow:** [WF03 — Campaign Monitoring & Issue Response](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF03-campaign-monitoring.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
