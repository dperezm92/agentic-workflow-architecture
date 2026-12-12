# Agentic Workflow Architecture

**Designing declarative, extensible and governed AI workflow systems.**

![Architecture](https://img.shields.io/badge/Architecture-Reference%20Design-334155?style=flat-square)
![Agentic AI](https://img.shields.io/badge/AI-Agentic%20Systems-0F766E?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Microsoft Agent Framework](https://img.shields.io/badge/Microsoft-Agent%20Framework-2563EB?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=flat-square&logo=n8n&logoColor=white)

## Overview

A reference architecture for building configurable AI agents and business workflows without coupling their domain model to a particular execution engine.

The design combines visual workflow authoring, structured agent configuration, reusable capabilities, deterministic publication and framework-native execution. It captures engineering patterns for moving beyond isolated LLM calls toward governed, stateful systems.

> Documentation-only engineering case study. The diagrams describe a generalized architecture, not a deployable application or a claim of production certification.

## Architecture

```mermaid
flowchart TD
    A["Visual authoring & configuration"] --> B["Canonical workflow model"]
    C["Agent & capability catalog"] --> B
    B --> D["Domain validation & governance"]
    D --> E["Publication & normalization"]
    E --> F["Versioned execution manifest"]
    F --> G["Runtime adapter"]
    G --> H["Microsoft Agent Framework"]
    H --> I["Agents & model providers"]
    H --> J["Tools & business services"]
    H --> K["Workflow state & execution events"]
    K --> L["Diagnostics & monitoring"]
```

| Layer | Responsibility |
| --- | --- |
| Authoring | Configure agents, nodes, edges, inputs and business rules. |
| Domain | Own workflow semantics, capability contracts and compatibility. |
| Publication | Validate and seal a versioned execution definition. |
| Runtime adapter | Translate the published definition into engine-native constructs. |
| Execution | Coordinate agents, functions, routing and state. |
| Integration | Connect model providers, tools and enterprise services. |

## Engineering focus

- **Declarative configuration:** separate capability definitions and workflow intent from execution mechanics.
- **Typed contracts:** describe inputs, outputs, bindings and supported routing operations explicitly.
- **Governed publication:** reject invalid configurations before execution and preserve version provenance.
- **Hybrid orchestration:** use LLMs for reasoning and structured decisions; use explicit workflow rules for business-critical transitions.
- **Framework-native execution:** prefer existing lifecycle and orchestration primitives over custom engine implementations.
- **Operational visibility:** correlate session state, step outcomes and execution diagnostics.

## Technology positioning

| Technology | Role in the architecture |
| --- | --- |
| Microsoft Agent Framework (MAF) | Preferred engine for agents, executors, edges, lifecycle and supported state management primitives. |
| n8n | Reference for declarative workflow modeling, node configuration, integration catalogs and automation patterns. |
| C# / .NET | Backend domain modeling, validation, integration and runtime adapters. |
| TypeScript / React / Vue / xyflow | Visual authoring and schema-driven configuration interfaces. |
| REST APIs / MCP | Integration boundaries for external tools and services. |

MAF and n8n serve different purposes here: the former provides execution capabilities; the latter informs workflow product and automation design. The reference architecture does not require both engines to run together.

## Example use case

A service request arrives through a business channel. An agent classifies its intent, a workflow validates its structured output, and an explicit routing rule selects the appropriate business operation. Missing information triggers another conversational turn; permitted operations run through registered tools. The session retains its published workflow version for traceability.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture & contracts](docs/architecture.md) | Domain model, publication, execution and responsibilities. |
| [Patterns & design decisions](docs/design-decisions.md) | Key trade-offs, failure handling and adoption principles. |

## References

- [Microsoft Agent Framework — workflow concepts](https://learn.microsoft.com/en-us/agent-framework/concepts/workflows/)
- [n8n — documentation](https://docs.n8n.io/)

## Related portfolio studies

[Browse the engineering knowledge base and related architecture studies](https://github.com/dperezm92/agentic-engineering-knowledge-base).

---

*Software Engineering · Applied AI · Workflow Orchestration · Intelligent Automation*
