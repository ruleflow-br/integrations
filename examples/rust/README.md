# Rust example — historical API

> **Historical API example:** the hosted RuleFlow service has been discontinued. This program targets the former authenticated control-plane API, not the public engine's local HTTP interface. Its default URLs are deliberately non-resolving. For a runnable, credential-free demo, use the [local engine guide](../../docs/local-engine.md). Only run the historical example against an explicitly configured compatible test service that you control, using disposable test credentials.

Runs the RuleFlow credit decision (`loan_eligibility`) using
[`ureq`](https://crates.io/crates/ureq) (a small blocking HTTP client) and
`serde_json` — no async runtime, no HTTP framework.

## Prerequisites

- Stable Rust, via [rustup](https://rustup.rs) (CI builds the locked dependencies on stable)
- A compatible, independently provisioned development control plane and identity service; see [historical contract](../../docs/integration.md).

## Run against your own compatible test service

The URLs below are illustrative placeholders; substitute your own controlled test endpoints before running. Do not transmit real credentials to the retired service.

```bash
export RULEFLOW_API=https://api.example.invalid/api
export RULEFLOW_AUTH=https://auth.example.invalid
export RULEFLOW_USER=test-user@example.invalid
export RULEFLOW_PASSWORD=disposable-test-password
cargo run --locked
```

Run it from this directory (`examples/rust`) — the shared fixture is
embedded at compile time from `../shared/loan_eligibility.json` via
`include_str!`, so no path resolution happens at runtime.

## Illustrative expected output

```
Got a token.
whoami: tenant=<your-tenant> roles=["business-analyst"]
outputs: {"approved":true,"credit_limit":24000,"risk_tier":"LOW"}
```

## What it does

1. `ropc()` gets a bearer token via the Resource Owner Password grant.
2. `api_call(&api, "GET", "/whoami", &token, None)` prints the tenant and
   roles.
3. `api_call(&api, "POST", "/engine/simulate", &token, ...)` runs the
   shared [`loan_eligibility`](../shared/loan_eligibility.json) decision
   with inputs `{"credit_score":780,"income":80000,"age":40}` and prints the
   outputs.

The bottom of `src/main.rs` has a commented block showing the next-step
request shapes (stored decisions, workflow executions) — see
[docs/integration.md](../../docs/integration.md) for details.
