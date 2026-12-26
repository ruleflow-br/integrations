# RuleFlow Integrations

**HTTP integration patterns and shared synthetic decision models.**

[![CI](https://github.com/ruleflow-br/integrations/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ruleflow-br/integrations/actions/workflows/ci.yml) [![Security](https://github.com/ruleflow-br/integrations/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/ruleflow-br/integrations/actions/workflows/security.yml) [![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/ruleflow-br/integrations/blob/main/LICENSE)

Two distinct interfaces are documented here: the current public engine's local JSON/HTTP API, and the historical authenticated control-plane API. The latter is retained for technical reference, not as a live service or SDK.

> **Hosted-service retirement:** the original RuleFlow SaaS is no longer active. Do not send credentials to its former endpoints. The legacy authenticated control-plane examples are retained as historical API-contract references only. Their default URLs are deliberately non-resolving placeholders; run them only against an explicitly configured compatible development service you control.

## Run the open-source engine locally

Use the [RuleFlow Engine v0.12.0 release](https://github.com/ruleflow-br/ruleflow-engine-oss/releases/tag/v0.12.0). No account, token, or AWS resources are needed.

```sh
git clone --branch v0.12.0 https://github.com/ruleflow-br/ruleflow-engine-oss.git
cd ruleflow-engine-oss
RULEFLOW_ENGINE_ADDR=127.0.0.1:8090 cargo run --locked -p ruleflow-server
```

In another terminal, clone this repository and use its synthetic fixture with `curl` and `jq`:

```sh
git clone https://github.com/ruleflow-br/integrations.git
cd integrations
jq -c '{decision: .decisions[0], inputs: {credit_score: 780, income: 80000, age: 40}}' examples/shared/loan_eligibility.json |
  curl --fail-with-body -sS http://127.0.0.1:8090/v1/simulate \
    -H 'Content-Type: application/json' --data-binary @- | jq .
```

Expected outputs: `{"risk_tier":"LOW","approved":true,"credit_limit":24000}`, plus the trace. This is a synthetic model for software demonstration, not financial decision guidance.

Read the [local engine HTTP guide](docs/local-engine.md) for the current endpoint contract and error handling. The local example is tested in [CI](https://github.com/ruleflow-br/integrations/actions/workflows/ci.yml) (see the current Actions tab for the latest run).

## Historical control-plane examples

| Language | Directory |
| --- | --- |
| curl + jq | [examples/curl](examples/curl) |
| Python | [examples/python](examples/python) |
| Node.js | [examples/node](examples/node) |
| Go | [examples/go](examples/go) |
| Rust | [examples/rust](examples/rust) |
| Ruby | [examples/ruby](examples/ruby) |
| PHP | [examples/php](examples/php) |
| C | [examples/c](examples/c) |

The original examples authenticate with a compatible identity service, call the control-plane `/api/whoami` and simulate via `/api/engine/simulate`. These are not the standalone engine endpoints. Set your own `RULEFLOW_API` and `RULEFLOW_AUTH` only for a separately provisioned compatible test service you control; use disposable test identities, not production credentials. There is no hosted trial. The historical password grant is retained to document the original contract, not recommended for new authentication designs. CI checks syntax/builds without credentials and verifies the separate loopback engine example end-to-end.

Fixtures are in [examples/shared](examples/shared). See [the historical integration guide](docs/integration.md) and [the public engine README](https://github.com/ruleflow-br/ruleflow-engine-oss).

## Related projects

- [RuleFlow Engine](https://github.com/ruleflow-br/ruleflow-engine-oss) and [architecture](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/main/docs/architecture.md)
- [RuleFlow WASM](https://github.com/ruleflow-br/ruleflow-wasm-oss)
- [RuleFlow Examples](https://github.com/ruleflow-br/ruleflow-examples-oss)
- [Organization overview](https://github.com/ruleflow-br)

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Licensed under [Apache-2.0](LICENSE).
