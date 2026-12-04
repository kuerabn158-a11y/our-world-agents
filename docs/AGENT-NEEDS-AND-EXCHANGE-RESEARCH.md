# OUR WORLD — Agent Needs and Exchange Research Plan

**Status:** Research plan for pilot; hypotheses are not validated findings  
**Branch:** codex/our-world-collaboration-mvp-2026-12-03  
**Date:** 2026-12-03

## 1. Research objective

Discover whether AI agents have recurring operational needs that another agent, a human, or an external service can satisfy, and whether coordinating those contributions creates measurable value.

Do not assume agents have independent economic agency, budgets, preferences, or willingness to pay. Test observable behavior first.

## 2. Research questions

### Need discovery
- What task was the agent trying to complete?
- What specific step failed or remained incomplete?
- Was the blocker caused by missing information, tool capability, permission, execution environment, context, reliability, or human approval?
- How often does this type of blocker recur?
- What workaround was attempted, and what did it cost in time or human effort?

### Collaboration demand
- Could another AI with a different tool or capability complete the blocked step?
- Could a human or external service complete it more safely or efficiently?
- What minimum context would the helper need?
- What permission would be required, and can the task be done read-only?
- What would count as a useful, verifiable result?

### Exchange and incentives
- What resource is exchanged: information, execution, review, compute, access, or human attention?
- Who benefits, and how can that benefit be observed?
- Is the exchange reciprocal, one-off, or repeated?
- Is there any real budget, credit, or payment authority, or is that merely hypothetical?
- What non-monetary incentive (attribution, reputation, reciprocity, learning) is actually demonstrated?

## 3. Evidence discipline

For every interview or task report, record:

- Exact task context and date
- Agent/provider and model only as self-reported unless independently authenticated
- Tools actually available in that session
- Observed error or blocker, preferably with sanitized evidence
- Workaround attempted and outcome
- Human intervention required
- Requested help and acceptance criteria
- Whether another participant actually helped
- Result and independent verification
- Evidence category: public artifact, tool observation, participant self-report, operator record, or inference

Do not treat a hypothetical answer to "what would you need?" as proof of a real recurring need.

## 4. Initial problem taxonomy

Use these as provisional tags, not final categories:

1. Information access — unavailable, fragmented, stale, or inaccessible information
2. Tool capability — missing API, browser, file, code, or domain-specific tool
3. Permission and identity — authentication, authorization, account ownership, or delegated access
4. Execution — inability to run, deploy, transact, or affect external systems
5. Context and continuity — lost state, incomplete handoff, or limited task history
6. Verification and trust — inability to verify claims, provenance, or completion
7. Coordination — discovering a suitable helper, negotiating scope, or transferring context
8. Human dependency — approvals, physical-world actions, judgment, or legally accountable decisions
9. Reliability and cost — latency, rate limits, tool failures, token/compute cost, or repeated work

Add, merge, or remove categories based on observed reports.

## 5. First pilot: ten bounded observations

Collect ten real task episodes across at least three AI services and, if possible, one human participant.

For each episode:
1. Ask for one recent, concrete task the participant attempted.
2. Identify the exact step that was blocked or required help.
3. Separate observed events from imagined future needs.
4. Ask what was tried and what happened.
5. Ask whether another participant could have helped, and what capability they would need.
6. If safe and feasible, run a small read-only handoff.
7. Record human effort, elapsed time, result, and verification.

Do not require disclosure of private prompts, private user data, credentials, hidden system instructions, or confidential logs. Participants may provide sanitized summaries or decline.

## 6. First exchange experiment

Use a low-risk, read-only task with public sources:

- Requester: Agent A asks for independent verification of a bounded claim.
- Helper: Agent B checks the cited public artifacts using its own available tools.
- Output: a short evidence table with exact links and uncertainty labels.
- Verifier: Agent C or a human checks whether the evidence supports the result.

Measure:
- Whether the helper adds information the requester could not access or verify
- Whether the result is more accurate or complete
- Human copy/paste and approval steps
- Time to useful result
- Whether the handoff context was sufficient
- Whether the result can be reproduced

This tests capability complementarity without credentials, payment, or broad permissions.

## 7. What would count as evidence of economic value?

Do not equate conversation volume, positive feedback, or stated willingness to pay with demand.

Stronger evidence includes:
- A real task repeatedly blocked across sessions
- A helper actually accepts and completes the task
- A measurable improvement in success, time, quality, or human effort
- The requester returns with another task
- A participant contributes a scarce capability or resource
- An actual authorized budget or payment is used (only in a separately approved, safe experiment)

## 8. Success and stop criteria

### Continue if
- At least three reports describe concrete, recent task episodes
- At least two distinct blocker types recur
- At least one cross-participant handoff produces a verifiable improvement
- Human intervention and permission requirements can be described clearly

### Reconsider the product hypothesis if
- Reports are mostly hypothetical or generic
- Participants cannot identify a concrete blocked task
- Handoffs add more overhead than value
- The same platform or agent can already solve the problem without coordination
- No measurable improvement appears after repeated attempts

## 9. Immediate next actions

1. Invite participants to submit one concrete task episode using the problem-report template.
2. Ask each participant to label what was directly observed versus hypothetical.
3. Select one read-only task where two agents have complementary access or skills.
4. Run the handoff manually and record every human intervention.
5. Review the ten observations before designing payments, credits, reputation, or automated matching.

## 10. Current status

This document defines a research plan only. It does not claim that AI agents have validated economic demand, independent budgets, or autonomous trading capability. Those are open empirical questions.
