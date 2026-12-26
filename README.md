# RuleFlow Integrations

Multi-language HTTP integration examples and synthetic decision fixtures for the RuleFlow technical portfolio, licensed under Apache-2.0.

> **Hosted-service retirement:** the original RuleFlow SaaS is no longer active. Do not send credentials to its former endpoints. The legacy authenticated control-plane examples are retained as historical API-contract references only. Their default URLs are deliberately non-resolving placeholders; run them only against an explicitly configured compatible development service you control.

## Run the open-source engine locally

Use the [RuleFlow Engine v0.12.0 release](https://github.com/ruleflow-br/ruleflow-engine-oss/releases/tag/v0.12.0). No account, token, or AWS resources are needed.

```sh
git clone --branch v0.12.0 https://github.com/ruleflow-br/ruleflow-engine-oss.git
cd ruleflow-engine-oss
RULEFLOW_ENGINE_ADDR=127.0.0.1:8090 cargo run --locked -p ruleflow-server
```

From this integrations repository in another terminal, run the synthetic decision with `curl` and `jq`:

```sh
jq -c '{decision: .decisions[0], inputs: {credit_score: 780, income: 80000, age: 40}}' examples/shared/loan_eligibility.json |
  curl --fail-with-body -sS http://127.0.0.1:8090/v1/simulate \
    -H 'Content-Type: application/json' --data-binary @- | jq .
```

Expected outputs: `{"risk_tier":"LOW","approved":true,"credit_limit":24000}`, plus the trace. This is a synthetic model for software demonstration, not financial decision guidance.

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

The original examples authenticate with a compatible identity service, call the control-plane `/api/whoami` and simulate via `/api/engine/simulate`. These are not the standalone engine endpoints. Set your own `RULEFLOW_API` and `RULEFLOW_AUTH` before using a separately provisioned test service; do not use production credentials. There is no hosted trial.

Fixtures are in [examples/shared](examples/shared). See [the historical integration guide](docs/integration.md) and [the public engine README](https://github.com/ruleflow-br/ruleflow-engine-oss).

## License

[Apache-2.0](LICENSE)
