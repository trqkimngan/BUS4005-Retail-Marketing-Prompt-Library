# P07 — Campaign Issue Response & Escalation Planner

**Workflow:** WF03 — Campaign Monitoring & Issue Response  
**Step:** 3 of 3 (conditional) | **User:** Marketing Analyst / Account Manager  
**Current version:** v1.0 | **Status:** Initial draft — testing pending  
**Updated:** 25 November 2026

## 1. Prompt Text (Current Version: v1.0)

**Strategy:** RACE (Role–Action–Context–Expected Output), adaptable response format, evidence-based escalation planning and human approval.

> Copy the prompt below into an AI tool and replace the placeholders with the relevant client and issue information.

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
| **v1.0** | Initial standalone RACE prompt using a flexible checklist/table format and evidence-based response planning | Testing pending | To be recorded after testing |

### v1.0 — Initial Draft

**Date:** 25 November 2026

**Purpose:** Create a reusable prompt that turns a documented campaign concern into a proportionate action plan, proposed ownership, follow-up and escalation considerations while preserving human decision rights.

**Complete prompt:** See Section 1 — Prompt Text (Current Version: v1.0). Retain this exact wording in the version history when introducing a subsequent version.

**Test:** T01 — Campaign Issue Coordination Scenario (to be prepared).

**Observed result:** Testing pending.

**Lesson learned:** To be documented after reviewing the AI output.

## 7. Iteration & Testing Evidence

### 7.1 Testing Method & Evaluation Criteria

**Method:** Test v1.0 against a realistic synthetic campaign issue with confirmed facts, named agency roles and an applicable escalation policy. Assess whether the plan is proportionate, actionable and grounded in the supplied rules. Then test a second scenario with incomplete escalation information to check whether the prompt avoids inventing policies or decisions.

**Platform:** ChatGPT  
**Scenario:** T01 — Campaign Issue Coordination (pending)  
**Inputs:** Synthetic issue brief (pending creation)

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

| Criterion | v1.0 (/5) |
|---|---:|
| Issue accuracy and understanding | Pending |
| Response appropriateness | Pending |
| Ownership and follow-up clarity | Pending |
| Escalation-rule compliance | Pending |
| Evidence and risk handling | Pending |
| Actionability and usability | Pending |
| **Overall average (/5)** | **Pending** |

**v1.0 findings:** Testing pending.

**Overall finding:** Initial evaluation pending; future versions should be compared using the same baseline data and criteria.

**Evidence:**
- [v1.0 ChatGPT output](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/evaluations/P07/v1.0-output.md) — pending creation

## Related Prompts & Navigation

- **Previous:** [P06 — Campaign Performance & Anomaly Interpreter](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/03-campaign-monitoring/P06-performance-interpreter.md)
- **Related:** [P05 — Campaign Data Quality & Readiness Reviewer](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/prompts/03-campaign-monitoring/P05-data-readiness-reviewer.md)
- **Workflow:** [WF03 — Campaign Monitoring & Issue Response](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/workflows/WF03-campaign-monitoring.md)
- **Library:** [README.md](https://github.com/trqkimngan/BUS4005-Retail-Marketing-Prompt-Library/blob/main/README.md)
