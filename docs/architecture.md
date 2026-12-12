# Architecture & contracts

## Canonical domain

The editable graph describes intent, not engine-specific instructions.

| Concept | Responsibility |
| --- | --- |
| Workflow definition | Identity, version, configuration and graph |
| Agent definition | Role, instructions, model binding and allowed capabilities |
| Capability descriptor | Operation identity, typed inputs and outputs |
| Node | Reference to a capability and its authored configuration |
| Edge | Explicit transition and optional condition |
| Execution manifest | Validated, normalized snapshot of the published graph |
| Session | Execution identity, manifest version, state and outcomes |

```mermaid
flowchart LR
    W[Workflow] --> N[Nodes]
    W --> E[Edges]
    N --> C[Capability descriptors]
    C --> P[Typed ports]
    E --> R[Routing rules]
    W --> M[Published manifest]
    M --> S[Execution sessions]
```

## Publication lifecycle

```mermaid
sequenceDiagram
    participant A as Author
    participant C as Configuration
    participant P as Publisher
    participant R as Runtime
    A->>C: Save versioned workflow
    A->>P: Request publication
    P->>C: Resolve capabilities and bindings
    P->>P: Validate and normalize
    alt Valid definition
        P-->>A: Published manifest version
        R->>P: Load published manifest
        R->>R: Build engine-native workflow
    else Invalid definition
        P-->>A: Structured diagnostics
    end
```

Preview and publication should use the same semantic validation rules. Publication resolves required references, checks topology and types, and records the effective configuration without embedding secrets. Execution consumes the resulting artifact rather than repairing authored semantics.

## Execution boundary

The runtime adapter translates supported node and edge kinds into Microsoft Agent Framework constructs. Framework-native orchestration is preferred; application-specific authorization, business routing and publication semantics remain in the domain layer.

| Concern | Authority |
| --- | --- |
| Business outcomes and capability access | Application domain |
| Versioning and configuration validation | Publication service |
| Executor lifecycle and workflow scheduling | Execution framework |
| Provider credentials and tool authorization | Integration boundary |
| Session identity and diagnostic correlation | Application runtime |

## Example: service request

An intent classifier returns a structured category. A routing rule selects either information retrieval or data collection. When required information is available, an authorized business tool can execute the next operation. Otherwise the workflow returns a question and retains session context for a later turn.

Failures must be explicit: unresolved capabilities, invalid bindings and unsupported transitions are rejected rather than silently bypassed.

See [design decisions](design-decisions.md) for trade-offs.
