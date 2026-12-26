# Shared synthetic decision models

These JSON fixtures illustrate typed inputs and outputs, decision tables, embedded cases, result merging, and workflow compilation. They are examples of model structure, not actual underwriting, health-insurance pricing, regulatory or compliance policies. Do not use them for real decisions about people. The historical filenames and model field identifiers are preserved to avoid breaking consumers.

| File | Demonstration |
| --- | --- |
| [loan_eligibility.json](loan_eligibility.json) | Synthetic credit eligibility, risk classification and outputs. |
| [reajuste_coletivo.json](reajuste_coletivo.json) | Illustrative group-contract adjustment and manual approval routing. |
| [reajuste_faixa_etaria.json](reajuste_faixa_etaria.json) | Illustrative age-band classification and adjustment calculation. |
| [reajuste_beneficiario.json](reajuste_beneficiario.json) | Project chaining the two adjustment decisions and review workflow. |

The public engine smoke test uses `loan_eligibility.json`; the remaining fixtures are retained as historical model references. This does not establish their correctness as business rules or current legal/regulatory compliance.

Use the [local engine HTTP guide](../../docs/local-engine.md) to run the verified synthetic credit example. See [RuleFlow Examples](https://github.com/ruleflow-br/ruleflow-examples-oss) for two additional projects with locally verified validation, embedded decision tests and ASL compilation.

The historical language examples read the shared credit model and submit it to the former authenticated control-plane interface. That interface is not active; see [historical API contract](../../docs/integration.md).
