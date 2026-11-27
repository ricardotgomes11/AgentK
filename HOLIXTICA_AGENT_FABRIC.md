# Holixtica Agent Fabric — Execution Contract

Status: integration contract staged for implementation; no remote runtime is assumed active.

## Roles

- Agent K is the task orchestrator. It decomposes work, assigns tasks, and returns a structured result.
- Actor Web Automation is the browser-execution worker. It receives a bounded URL and instruction set and returns an Apify run ID plus dataset/key-value output references.
- A2A is the agent-to-agent transport and discovery protocol. It carries task messages; it does not grant database or provider permissions.

## Shared task envelope

Every handoff MUST carry:
- `task_id`: globally unique idempotency key
- `correlation_id`: identifier shared by all child tasks
- `origin`: initiating controller identity
- `actor`: intended recipient
- `operation`: explicit operation name
- `resource_scope`: exact repositories, URLs, records, or dataset IDs in scope
- `access_mode`: `read` or `write`
- `input_digest`: SHA-256 of canonical input JSON
- `issued_at` and `expires_at`: UTC timestamps
- `approval_ref`: authorization record for any write operation

## State transitions

`PROPOSED -> AUTHORIZED -> DISPATCHED -> RUNNING -> RESULT_RECEIVED -> VERIFIED -> COMMITTED`

A task may instead transition to `RETRYABLE`, `REJECTED`, or `QUARANTINED`. A result is never committed merely because an agent reports success.

## Execution rules

1. The controller creates the task record before dispatch.
2. The orchestrator validates the task envelope, scope, expiry, and authorization reference.
3. A2A discovery resolves the recipient's Agent Card and supported skills; the card's URL and authentication scheme must be verified at runtime.
4. Browser work is dispatched to the Actor Web runtime only after the actor endpoint and required secret references are available. Secrets are injected by the runtime secret manager, never placed in task payloads or source control.
5. Each worker returns a structured result containing task and correlation IDs, execution status, timestamps, output references, and output digest.
6. The controller independently fetches and validates referenced outputs, computes its own digest, and appends the verified state transition.
7. Writes use idempotency keys and compare-and-swap/version checks. Repeated delivery must not duplicate a committed operation.
8. A failed or expired worker does not erase the task. It produces a recoverable state and a retry record.

## Minimum runtime configuration

- `AGENTK_BASE_URL`
- `A2A_AGENT_CARD_URL`
- `A2A_AUTH_REFERENCE`
- `APIFY_ACTOR_ID`
- `APIFY_TOKEN_SECRET_REF`
- `CONTROLLER_DB_PATH`

Values containing credentials must be resolved from a secret manager at runtime. Do not commit secret values.

## Activation acceptance tests

- Agent K health endpoint responds and reports its build/version.
- The A2A Agent Card resolves over HTTPS and advertises the expected task skill.
- An authenticated A2A handshake succeeds.
- The Actor Web runtime accepts a non-destructive test task and returns a run ID.
- The controller reads the result, verifies its digest, and records the task transition.
- A duplicate task ID is rejected or returns the original result without repeating the side effect.
- A write test is performed only against a designated test resource and records the authorization reference and before/after versions.

## Current evidence boundary

Repository access does not prove that Agent K, Apify, or an A2A endpoint is running. The activation tests above define the evidence required before the fabric is marked operational. This document is an integration contract, not a claim of deployed connectivity.
