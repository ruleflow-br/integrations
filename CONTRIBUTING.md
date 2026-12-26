# Contributing to RuleFlow Integrations

Thank you for improving the examples. This repository distinguishes the public local engine interface from the former hosted control-plane contract.

## Local engine examples

- Prefer a small, dependency-light example using the existing [shared synthetic fixture](examples/shared/loan_eligibility.json).
- Follow the [local HTTP contract](docs/local-engine.md). Use a loopback address and no token.
- Add an executable smoke check covering expected outputs if you add a runnable client.
- Do not duplicate fixture data or introduce real customer information.

## Historical API references

The older language implementations are reference material for the retired control plane. If repairing them, follow [the template](examples/_template/README.md) and keep the original three-step contract explicit. Default URLs must remain non-resolving placeholders. Never execute these examples against a former hosted endpoint or use real credentials; do not recommend the historical Resource Owner Password grant for new designs.

## Before opening a pull request

- Explain what you changed and which interface it targets.
- Run language-appropriate check commands from [.github/workflows/ci.yml](.github/workflows/ci.yml).
- For local API changes, reproduce the loopback smoke test in [README.md](README.md).
- Keep fixtures synthetic and never commit credentials, tokens, private service URLs or environment files.

Report vulnerabilities privately using the [engine security policy](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/main/SECURITY.md). Contributions are subject to the [Apache-2.0 license](LICENSE), unless otherwise explicitly stated under its contribution terms.
