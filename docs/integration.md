# Historical control-plane API reference

This document describes the historical hosted control-plane API contract. The hosted service was discontinued. Do not submit credentials to former endpoints. For a runnable, unauthenticated local example, see the [public RuleFlow Engine](https://github.com/ruleflow-br/ruleflow-engine-oss) and the repository README. The placeholders below intentionally do not resolve.

## Overview

RuleFlow has no published client SDK and no static API key. You integrate
directly over HTTP:

1. Authenticate as a Keycloak identity and get a short-lived bearer token.
2. Call `/api/*` endpoints with `Authorization: Bearer <token>`.
3. Run decision logic either ad hoc (`/api/engine/simulate`, no stored
   artifact needed) or against a project's stored, versioned decisions and
   workflows.

- API base: `https://api.example.invalid/api`
- Auth base: `https://auth.example.invalid`, realm `ruleflow`

## Historical authentication (ROPC)

This password grant documents the original API contract only. Do not use it for new authentication designs, and never reuse production credentials in these examples.

The historical control plane issued tokens via Keycloak's Resource Owner Password Credentials
grant, against the **public** client `ruleflow-cli` (no client secret):

```bash
curl -s -X POST \
  https://auth.example.invalid/realms/ruleflow/protocol/openid-connect/token \
  -d grant_type=password \
  -d client_id=ruleflow-cli \
  -d username="$RULEFLOW_USER" \
  -d password="$RULEFLOW_PASSWORD" | jq -r .access_token
```

The response is a standard OIDC token JSON payload; read `access_token` out
of it and send it as `Authorization: Bearer <token>` on every subsequent
`/api/*` call. Tokens are short-lived — mint a fresh one per run rather than
caching it across long-lived processes.



## Endpoints the examples use

### `GET /api/whoami`

Echoes your verified claims: `{"sub","email","tenant","roles"}`. Every
example calls this right after authenticating, as a cheap end-to-end proof
that the token is valid and carries a tenant.

### `POST /api/engine/simulate`

Runs a decision **without** any pre-existing project or stored artifact —
the request body carries the whole decision model plus the inputs:

```json
{
  "decision": { "...": "the decision model JSON" },
  "inputs": { "credit_score": 780, "income": 80000, "age": 40 }
}
```

The response is the engine result: `{"outputs": {...}, "trace": [...]}`.
This describes the historical ad-hoc contract; a compatible control-plane deployment is required for these authenticated examples.

## The credit example

All examples use the same fixture,
[`examples/shared/loan_eligibility.json`](../examples/shared/loan_eligibility.json)
— the synthetic `loan_eligibility` decision. It takes:

- `credit_score` (integer)
- `income` (number)
- `age` (integer)

...and produces:

- `risk_tier` (`"LOW"` / `"MEDIUM"` / `"HIGH"`)
- `approved` (boolean)
- `credit_limit` (number)

Worked example — input `{"credit_score":780,"income":80000,"age":40}`
produces `{"risk_tier":"LOW","approved":true,"credit_limit":24000}`.

## Next steps beyond this repo

The platform's historical lifecycle was: author a decision/workflow (usually in the
Studio (historical)) → simulate it → cut a release →
deploy it to an environment → call it from your application. Two shapes:

- **Stored decision (sync):**
  `POST /api/projects/{project}/decisions/{decisionId}/simulate` — body is
  the raw inputs object, response is `{outputs, trace}`.
- **Workflow execution (async):**
  `POST /api/projects/{project}/executions` — body
  `{"workflow": "...", "env": "...", "input": {...}}`, returns `202` with an
  execution id; poll `GET /api/projects/{project}/executions/{id}` for
  status and output.



## Error codes

Uniform error shape: `{"error": "<message>"}`.

| Status | Meaning |
| --- | --- |
| `400` | Invalid request. |
| `402` | Historical commercial entitlement / trial expiration. |
| `403` | No tenant in token, or tenant suspended. |
| `404` | Unknown resource, or cross-tenant access. |
| `409` | Idempotency key reused with a different body. |
| `429` | Monthly execution quota exceeded. |
| `503` | A subsystem is not configured (engine/search) or self-signup disabled. |

## Current public interface

The hosted service is retired. See the [local engine HTTP guide](local-engine.md) for the current standalone API and the reproducible smoke example. Its loopback `/v1/simulate` endpoint does not require authentication.
