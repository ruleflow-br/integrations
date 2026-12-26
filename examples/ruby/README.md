# Ruby example — historical API

> **Historical API example:** the hosted RuleFlow service has been discontinued. This program targets the former authenticated control-plane API, not the public engine's local HTTP interface. Its default URLs are deliberately non-resolving. For a runnable, credential-free demo, use the [local engine guide](../../docs/local-engine.md). Only run the historical example against an explicitly configured compatible test service that you control, using disposable test credentials.

Runs the RuleFlow credit decision (`loan_eligibility`) using only the Ruby
standard library (`net/http`, `uri`, `json`) — no gems to install.

## Prerequisites

- Ruby 2.7+ (any Ruby with `net/http` and `json` in the standard library)
- A compatible, independently provisioned development control plane and identity service; see [historical contract](../../docs/integration.md).

## Run against your own compatible test service

The URLs below are illustrative placeholders; substitute your own controlled test endpoints before running. Do not transmit real credentials to the retired service.

```bash
export RULEFLOW_API=https://api.example.invalid/api
export RULEFLOW_AUTH=https://auth.example.invalid
export RULEFLOW_USER=test-user@example.invalid
export RULEFLOW_PASSWORD=disposable-test-password
ruby main.rb
```

Run it from this directory (`examples/ruby`) — the shared fixture is read
as `../shared/loan_eligibility.json`, relative to the script.

## Illustrative expected output

```
Got a token.
whoami: tenant=<your-tenant> roles=["business-analyst"]
outputs: {"risk_tier"=>"LOW", "approved"=>true, "credit_limit"=>24000}
```

## What it does

1. `ropc()` gets a bearer token via the Resource Owner Password grant.
2. `api_call("GET", "/whoami", token)` prints the tenant and roles.
3. `api_call("POST", "/engine/simulate", token, ...)` runs the shared
   [`loan_eligibility`](../shared/loan_eligibility.json) decision with
   inputs `{"credit_score":780,"income":80000,"age":40}` and prints the
   outputs.

The bottom of `main.rb` has a commented block showing the next-step request
shapes (stored decisions, workflow executions) — see
[docs/integration.md](../../docs/integration.md) for details.
