# Local engine HTTP API

This guide targets the public [RuleFlow Engine v0.12.0](https://github.com/ruleflow-br/ruleflow-engine-oss/releases/tag/v0.12.0), not the former SaaS. The local server binds to loopback in all examples and needs no credentials.

## Start the service

In one terminal, with Rust 1.88 or newer, Git, curl and jq installed:

```sh
git clone --branch v0.12.0 https://github.com/ruleflow-br/ruleflow-engine-oss.git
cd ruleflow-engine-oss
RULEFLOW_ENGINE_ADDR=127.0.0.1:8090 cargo run --locked -p ruleflow-server
```

From the integrations repository in another terminal:

```sh
curl --fail-with-body -sS http://127.0.0.1:8090/healthz

jq -c '{decision: .decisions[0], inputs: {credit_score: 780, income: 80000, age: 40}}' examples/shared/loan_eligibility.json |
  curl --fail-with-body -sS http://127.0.0.1:8090/v1/simulate \
    -H 'Content-Type: application/json' --data-binary @- | jq .
```

Expected output fields: `{"risk_tier":"LOW","approved":true,"credit_limit":24000}`. The response also contains a node trace, including the matched rule's reason code. The local HTTP smoke job in [CI](https://github.com/ruleflow-br/integrations/actions/workflows/ci.yml) verifies those output fields against the exact engine release commit. The fixture is synthetic and must not be used for real lending decisions.

## API reference

| Method / path | Request JSON | Response |
| --- | --- | --- |
| GET /healthz | None | Plain text `ok` |
| POST /v1/validate | Project | Validation report, including semantic errors |
| POST /v1/simulate | Decision and inputs object | Outputs and node trace |
| POST /v1/simulate-batch | Decision, array of inputs, optional trace boolean | Results in input order (per-row outputs/trace or error) |
| POST /v1/decision-tests | Decision | Embedded case report |
| POST /v1/compile-workflow | Workflow | ASL definition |
| POST /v1/diff | From and to projects | Semantic difference |

These endpoints are implemented in [the Axum adapter](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/main/crates/ruleflow-server/src/main.rs). Batch requests accept up to 5,000 input rows; invalid rows produce individual errors. Validation can return HTTP 200 with semantic errors in the report. Malformed model/evaluation requests generally produce a non-success status; handled engine errors use `{"error":"..."}`. Check both the status and the relevant response fields.

For workflows and embedded tests, see [the verified synthetic examples](https://github.com/ruleflow-br/ruleflow-examples-oss). No HTTP endpoint deploys or executes real external workflow tasks.

## Current vs historical contracts

| Current public engine | Historical control plane |
| --- | --- |
| Loopback service; no authentication by itself | Keycloak bearer tokens and tenant-aware endpoints |
| `/v1/simulate` | `/api/engine/simulate` |
| Request holds model and input | Former project storage, release, execution and identity APIs |
| Local source and reproducible smoke test | Reference only; no live service or hosted trial |

Do not expose the unauthenticated engine directly to public networks. See the [engine security policy](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/main/SECURITY.md) before any deployment.
