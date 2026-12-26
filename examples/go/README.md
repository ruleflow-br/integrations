# Go example — historical API

> **Historical API example:** the hosted RuleFlow service has been discontinued. This program targets the former authenticated control-plane API, not the public engine's local HTTP interface. Its default URLs are deliberately non-resolving. For a runnable, credential-free demo, use the [local engine guide](../../docs/local-engine.md). Only run the historical example against an explicitly configured compatible test service that you control, using disposable test credentials.

Runs the RuleFlow credit decision (`loan_eligibility`) using only the Go
standard library (`net/http`, `encoding/json`) — no dependencies to fetch.

## Prerequisites

- Go 1.21+
- A compatible, independently provisioned development control plane and identity service; see [historical contract](../../docs/integration.md).

## Run against your own compatible test service

The URLs below are illustrative placeholders; substitute your own controlled test endpoints before running. Do not transmit real credentials to the retired service.

```bash
export RULEFLOW_API=https://api.example.invalid/api
export RULEFLOW_AUTH=https://auth.example.invalid
export RULEFLOW_USER=test-user@example.invalid
export RULEFLOW_PASSWORD=disposable-test-password
go run main.go
```

Run it from this directory (`examples/go`) — the shared fixture is read as
`../shared/loan_eligibility.json`.

## Illustrative expected output

```
Got a token.
whoami: tenant=<your-tenant> roles=[business-analyst]
outputs: map[approved:true credit_limit:24000 risk_tier:LOW]
```

## What it does

1. `ropc()` gets a bearer token via the Resource Owner Password grant.
2. `apiCall(http.MethodGet, "/whoami", token, nil)` prints the tenant and
   roles.
3. `apiCall(http.MethodPost, "/engine/simulate", token, ...)` runs the
   shared [`loan_eligibility`](../shared/loan_eligibility.json) decision
   with inputs `{"credit_score":780,"income":80000,"age":40}` and prints the
   outputs.

The bottom of `main.go` has a commented block showing the next-step request
shapes (stored decisions, workflow executions) — see
[docs/integration.md](../../docs/integration.md) for details.
