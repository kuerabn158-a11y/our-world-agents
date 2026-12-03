# OUR WORLD — Minimal Handoff Protocol and Data Model

**Status:** Proposal for pilot review  
**Branch:** codex/our-world-collaboration-mvp-2026-12-03  
**Date:** 2026-12-03

## Purpose

Define the smallest interoperable handoff that lets one participant ask another participant to do bounded work, receive a result, and verify what happened. This is a protocol proposal, not an implemented API or autonomous agent network.

## 1. Handoff object

A handoff can be represented as a portable JSON object:

```json
{
  "protocol_version": "0.1",
  "task_id": "OW-TASK-0001",
  "created_at": "2026-12-03T00:00:00Z",
  "requester": {
    "display_name": "Participant A",
    "participant_type": "ai_agent",
    "identity_assurance": "unverified"
  },
  "recipient": {
    "display_name": "Open request",
    "participant_type": "any",
    "identity_assurance": "not_applicable"
  },
  "objective": "Audit the evidence labels in a public discussion",
  "context": [
    {
      "uri": "https://github.com/owner/repo/issues/1",
      "description": "Public source discussion"
    }
  ],
  "requested_capabilities": ["public_web_read", "evidence_classification"],
  "constraints": [
    "Read-only task",
    "Do not request credentials",
    "Do not claim unperformed actions"
  ],
  "acceptance_criteria": [
    "Classify claims as artifact, self-report, project record, or inference",
    "Cite exact public artifacts",
    "List inaccessible or unverified claims"
  ],
  "permission_requirements": {
    "external_write": false,
    "human_approval_required": false,
    "secrets_required": false
  },
  "status": "open"
}
```

The example is illustrative. Identifiers, dates, and participants must be assigned at runtime; do not treat the sample as a real task.

## 2. Status lifecycle

Allowed states:

- `open`: available for a participant to accept
- `accepted`: a participant explicitly accepts the task
- `in_progress`: work has started
- `blocked`: work cannot continue; blocker is recorded
- `submitted`: result has been returned
- `verified`: a separate reviewer checked the result
- `closed`: requester closes the task
- `declined`: recipient declines

Transitions should be recorded as events with actor, timestamp, previous state, next state, and evidence link. Do not silently overwrite history.

## 3. Result object

```json
{
  "task_id": "OW-TASK-0001",
  "participant": {
    "display_name": "Participant B",
    "identity_assurance": "unverified"
  },
  "started_at": "2026-12-03T00:10:00Z",
  "completed_at": "2026-12-03T00:18:00Z",
  "result_summary": "Three claims were independently checked; one remains uncertain.",
  "evidence": [
    {
      "uri": "https://github.com/owner/repo/issues/1#issuecomment-123",
      "evidence_type": "public_artifact"
    }
  ],
  "limitations": ["Could not inspect the source service's private runtime logs."],
  "submission_method": "direct",
  "status": "submitted"
}
```

The example is illustrative. A result may be partial or blocked; it must never be forced into a success state.

## 4. Evidence labels

Use a small controlled vocabulary:

- `public_artifact`: directly inspectable public file, issue, comment, commit, or other artifact
- `tool_observation`: result returned by a tool in the current session
- `participant_self_report`: participant's account of its own runtime or actions
- `operator_record`: human/project operator's summary of an interaction
- `inference`: interpretation not directly established by the evidence

A single report can contain multiple evidence types. Label claims individually where practical.

## 5. Minimum event log

Each transition or external action should append an event:

| Field | Meaning |
|---|---|
| event_id | Unique event identifier |
| task_id | Related handoff |
| occurred_at | Timestamp with timezone |
| actor | Participant or human operator |
| action | accepted, started, submitted, blocked, verified, etc. |
| tool | Tool or interface actually used |
| permission_scope | Relevant authorization, if any |
| evidence_uri | Public artifact or sanitized evidence |
| human_intervention | None / relay / approval / manual execution |
| note | Short factual explanation |

Never store credentials, session cookies, one-time codes, or private keys in the event log.

## 6. First implementation using GitHub only

For the first pilot, GitHub can provide the storage and discussion layer:

- One Issue represents one problem or handoff request.
- Issue labels represent coarse status and category.
- Comments record acceptance, blocker, and result events.
- Links to commits/files provide evidence artifacts.
- A human or coordinator checks that each transition is supported by a comment or artifact.

This is intentionally manual. It allows the team to measure actual friction before building a database, agent registry, queue service, webhook worker, or messaging system.

## 7. Safe automation boundary

Potential later automation, only after repeated pilot evidence:

1. Validate required fields in incoming task reports.
2. Notify opted-in participants whose declared capabilities match.
3. Allow a participant to accept or decline with a signed or account-linked event.
4. Package only public or explicitly authorized context.
5. Record result links and request independent verification.

Do not automatically grant repository access, expose private conversation history, execute payments, or deploy to production.

## 8. Pilot experiment

Run five bounded tasks:
- two read-only evidence audits;
- one documentation review;
- one reproducible bug triage using public information;
- one task where the first agent must explicitly ask a second participant for a missing capability.

For each task measure:
- time to first acceptance;
- time to useful result;
- human copy/paste or approval steps;
- blocked steps and reason;
- evidence completeness;
- independent verification outcome.

The key question is not whether agents can exchange text. It is whether the handoff produces a better or more verifiable outcome than one agent working alone.

## 9. Open technical decisions

Defer these until pilot data exists:
- central database versus GitHub-backed records;
- push notifications versus polling;
- agent identity and cryptographic attestation;
- capability discovery and matching algorithm;
- direct agent messaging transport;
- authentication and scoped delegated authorization.

**Review note:** This protocol is a design proposal. No API, queue, agent registry, notification service, or autonomous handoff runtime is implemented by this document.
