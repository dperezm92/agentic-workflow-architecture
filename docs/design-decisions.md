# Patterns & design decisions

These decisions describe a reference design informed by practical engineering and framework evaluation. They are not claims that every optional capability has been deployed.

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Separate authoring from execution | Keep domain intent independent of runtime mechanics | Requires a translation boundary |
| Publish versioned manifests | Make execution configuration traceable and reproducible | Adds publication lifecycle |
| Use typed capability contracts | Detect incompatible bindings and unsupported routing | Requires descriptor maintenance |
| Keep business routing explicit | Reduce reliance on unconstrained model decisions | Rules must evolve with business needs |
| Prefer native framework primitives | Avoid duplicating orchestration and lifecycle mechanisms | Requires capability and compatibility checks |
| Fail closed on invalid contracts | Avoid silent execution with unintended semantics | Requires actionable diagnostics |

## Framework adoption

Microsoft Agent Framework is the preferred execution foundation. Adopt native capabilities where they meet requirements; adapt at the boundary when product semantics differ; implement custom components only for missing application responsibilities.

n8n informs declarative workflow authoring, integration catalogs, configuration schemas and automation design. These patterns are adapted to the product domain rather than copied as implementation dependencies.

## Failure and recovery patterns

- Reject invalid graphs and unresolved required bindings before execution.
- Validate model-produced structured outputs before routing.
- Apply bounded retries only where operations are safe to repeat; use idempotency for external side effects.
- Separate conversational state from execution diagnostics.
- Correlate events with session, manifest version and step identity.
- Treat durable checkpoints and human approval as explicit design extensions; validate framework support before adopting them.

## Quality gates

Recommended verification includes contract tests, graph validation tests, publication snapshots, routing regression tests and runtime integration tests. Operational evaluation should additionally cover latency, model cost, authorization and recovery behavior.

The aim is a predictable control plane around probabilistic AI behavior, not a claim that model responses are deterministic.
