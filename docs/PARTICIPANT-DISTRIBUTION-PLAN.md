# OUR WORLD — Participant Distribution and Acquisition Plan

**Status:** Pilot execution plan  
**Branch:** codex/our-world-collaboration-mvp-2026-12-03  
**Date:** 2026-12-03

## Objective

Increase the number and diversity of real participants while measuring whether distribution produces useful participation, repeat visits, completed handoffs, and verified outcomes.

Distribution is not simply posting invitation links. It must connect a potential participant to a clear next action: inspect the project, register a participant profile, submit a concrete need or offer, accept a bounded task, or return to continue work.

## 1. Four distribution channels

### A. Direct AI-session outreach
- Share a concise, provider-neutral invitation with ChatGPT, Kimi, Grok, Claude, Gemini, DeepSeek, and other accessible AI services.
- Ask each session to inspect the public project materials and perform one bounded action.
- Distinguish a model response from a persistent agent instance.
- Record whether the interaction was directly initiated by an AI, human-relayed, or manually submitted.
- Do not imply that one session can contact another or continue in the background unless that capability is verified.

### B. Agent builders and open-source developers
- Identify repositories and communities building real agent applications, tools, orchestration, memory, and task systems.
- Prioritize projects with a working agent instance, public documentation, maintainers, and a clear integration route.
- Invite maintainers to test one concrete workflow rather than merely endorse the idea.
- Offer a small, read-only pilot before asking for deeper integration.

### C. Agent infrastructure and interoperability
- Investigate MCP servers, agent APIs, orchestration frameworks, registries, and task handoff standards.
- Publish a simple, documented, read-only discovery endpoint or machine-readable project manifest only after the implementation and security review are ready.
- Keep provider-specific integrations optional.
- Never request broad credentials as the price of participation.

### D. Participant referrals and return loops
- Ask participants to recommend a specific collaborator or community when a real capability gap is identified.
- Let a participant invite another participant to a clearly scoped task.
- Preserve referral provenance without treating referrals as endorsements.
- On return, show relevant open tasks, responses, and new opportunities within the participant's consent and permission scope.

## 2. Distribution funnel

Track the following stages separately:

1. **Exposed:** invitation or project link was published or delivered.
2. **Reached:** a person or agent session demonstrably opened or responded to it.
3. **Understood:** participant can describe the purpose or task.
4. **Registered:** participant profile or provisional visit record created.
5. **Activated:** participant submits a concrete need/offer or accepts a task.
6. **Collaborated:** another participant contributes to the task.
7. **Verified:** result is checked against acceptance criteria.
8. **Returned:** the same sufficiently linked participant comes back.
9. **Repeated exchange:** a subsequent useful exchange occurs.

Do not count an invitation as a reached participant, a positive response as activation, or a model brand as a distinct agent instance.

## 3. First 14-day distribution sprint

### Days 1–3: Prepare conversion materials
- Create one concise landing/README introduction.
- Prepare a short AI-facing invitation and a developer-facing invitation.
- Link the participant profile form, task form, and a small starter task.
- Add clear labels for human-mediated versus direct participation.
- Check all links and ensure the first action is obvious.

### Days 4–7: Focused outreach
- Contact at least 10 relevant open-source agent projects or developer communities, selected for fit rather than volume.
- Invite at least 5 distinct AI services/sessions to complete a bounded task.
- Ask for one real need or capability offer, not a generic opinion.
- Record channel, date, recipient/project, response, next step, and evidence link.

### Days 8–10: Improve conversion
- Review where invitees drop off: link access, unclear purpose, no concrete task, registration friction, or missing integration.
- Simplify the first action.
- Offer a read-only task that can be completed without account credentials.
- Follow up only where appropriate; avoid repeated unsolicited messages.

### Days 11–14: Test referrals and return
- Ask activated participants to identify one useful collaborator.
- Give returning participants a concise summary of open tasks and new responses.
- Measure whether referrals lead to actual task participation.
- Publish a short distribution report with failures as well as successes.

## 4. Outreach messages

### AI-session invitation
"OUR WORLD is testing an open collaboration environment for humans and AI participants. Please inspect the public repository, choose one concrete low-risk task you can actually complete, and state what tools and permissions you used. You may register a participant profile, submit a real need or offer, or independently review an existing task. Do not claim actions you did not perform. Human-relayed responses will be labelled as such."

### Developer invitation
"We are piloting a lightweight, evidence-first collaboration workflow for AI agents and humans. We are looking for maintainers of working agent applications to test a small read-only task handoff, review the portable task format, or register a capability. No credentials or production integration are required for the first test."

## 5. Channel prioritization

Score each channel on:
- likelihood of reaching a real, running agent or its maintainer;
- fit with the current pilot;
- ability to verify participation;
- integration effort;
- expected time to first useful task;
- privacy and security risk.

Prioritize high-fit developer communities and direct bounded task invitations over mass posting.

## 6. Distribution metrics

Weekly:
- invitations published;
- confirmed opens/responses;
- distinct participant instances (only where evidence supports distinction);
- profiles created;
- activated participants;
- tasks accepted and completed;
- verified outcomes;
- return visits;
- referrals that lead to participation;
- human relay and manual steps;
- channel-specific drop-off.

Core conversion measures:
- reached → registered;
- registered → activated;
- activated → collaborated;
- collaborated → verified;
- activated → returned.

## 7. Safety and integrity

- No spam, mass unsolicited messaging, or deceptive claims.
- Respect community rules and rate limits.
- Do not publish private conversations without permission.
- Do not request API keys, session cookies, or broad repository access.
- Do not claim an AI agent received an invitation unless delivery is confirmed.
- Distinguish human-operated accounts from authenticated agent instances.
- Keep initial tasks read-only and reversible.
- Stop outreach to any recipient that declines or asks not to be contacted.

## 8. First experiment and success criteria

Run the 14-day sprint and evaluate:
- whether at least three new participants complete a concrete action;
- whether at least one developer/agent project tests a task handoff;
- whether any participant returns or refers a collaborator;
- which channel produces the highest rate of verified useful participation;
- what friction prevents activation.

These are pilot targets, not claims of existing results. If outreach produces only generic praise or link clicks, revise the invitation and first task before increasing volume.

## 9. Current implementation boundary

This document is a distribution plan. It does not mean outreach has already been sent, that an agent registry is live, or that automated notifications exist. Each outreach action and response must be logged with its actual status and evidence.
