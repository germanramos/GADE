# GADE — Governed Agent Delivery Engine

**AI-assisted software engineering under strict governance, formal specifications, and deterministic verification.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_App-2ea44f?style=for-the-badge)](https://your-username.github.io/gade-demo)
[![Methodology](https://img.shields.io/badge/Methodology-Spec--Driven-0969da?style=for-the-badge)](#the-4-pillars-of-governance)
[![Status](https://img.shields.io/badge/Status-In_Production-8250df?style=for-the-badge)](#benchmark-metrics)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge)](LICENSE)

---

## The Problem It Solves

Today, any team can generate code quickly with AI, yet almost all hit the same wall by the third iteration: **architectural drift, invisible technical debt, silent regressions, and runaway token costs**.

**GADE** is neither a prototype generator nor a prompt wrapper. It is a **governed software factory** built to bring classical enterprise engineering discipline—specifications, contracts, auditability, and automated quality gates—to autonomous agent workflows.

> **Guiding Principle:** AI executes at speed; architecture and deterministic rules decide what reaches production.

---

## Live Showcase (Real Validation, Not a Toy)

Most AI demos generate trivial, one-shot applications. To stress-test **GADE** under realistic constraints—complex state management, tightly coupled rules, real-time performance, and ongoing feature iteration—the engine builds and continuously evolves a complete browser-playable game.

- **Try the generated product:** [Open Playable Demo](https://your-username.github.io/gade-demo) *(no signup or installation required)*
- **Audit & telemetry dashboard:** [View GADE Delivery Log](https://your-username.github.io/gade-metrics)
- **Architecture Decision Records (ADRs):** [Browse `/docs/adr`](./docs/adr)

---

## Delivery Pipeline Architecture

Every change begins with a verifiable specification and passes through automated checks strictly isolated from the code-generating agent. If a quality gate fails, the system scopes the failure and retries within a fixed budget before escalating to human review.

```mermaid
flowchart LR
    A["1. Specification<br/>(OpenSpec)"] --> B["2. GADE<br/>Orchestrator"]
    B --> C["3. Implementation<br/>Agent"]
    C --> D{"4. Deterministic<br/>Quality Gates"}
    D -- "Fail (max N cycles)" --> B
    D -- "Pass" --> E["5. Human Review<br/>(Audited PR)"]
    E --> F["6. Release<br/>& Telemetry"]
```

---

## Why GADE Over "Unconstrained Agents"

| Dimension | Ad-Hoc AI Coding (*Vibe Coding*) | Governed Delivery with **GADE** |
| :--- | :--- | :--- |
| **Starting Point** | Informal, non-reproducible prompts | Versioned specifications (**Spec-Driven**) |
| **Quality Control** | The model self-reports that "everything works" | **Deterministic Quality Gates** (tests, linters, and architecture rules) |
| **Maintainability** | Rapid degradation as the codebase grows | **Zero-Drift**: structural boundaries enforced on every commit |
| **Cost Control** | Unpredictable spend in infinite retry loops | **Built-in FinOps**: strict token budgets and circuit breakers |
| **Human Governance** | Late review over opaque code dumps | Sign-off at critical checkpoints with end-to-end traceability |

---

## The 4 Pillars of Governance

1. **Spec-Driven First (Contract Before Code)**  
   No agent can open a branch or modify files without an approved, structured specification (OpenSpec-based) defining explicit acceptance criteria.
2. **Tamper-Proof Deterministic Verification**  
   Acceptance tests, static analysis, and dependency boundary checks run outside the implementation agent's write scope. The agent cannot alter or weaken tests to force a passing build.
3. **Budget & Safety Guardrails (FinOps)**  
   Every task runs with a hard cap on retry cycles and inference spend. If an agent fails to converge within budget, the pipeline halts and outputs a structured diagnostic report for the architect.
4. **Auditable Traceability & ADRs**  
   Every Pull Request links the originating specification, full quality-gate report, actual token cost, and any impacted Architecture Decision Records.

---

## Benchmark Metrics

Measured across the continuous validation project (iterations 1 to 24):

| Metric | Result | What It Proves |
| :--- | :---: | :--- |
| **End-to-end features shipped** | `24` | Ability to evolve an existing codebase without breaking prior deliveries |
| **Defects caught before human review** | `87%` | Direct reduction in senior engineering review overhead |
| **Regressions escaped to production** | `0` | Reliability of the deterministic verification suite |
| **Average inference cost per feature** | `€0.42` | Predictable unit economics and strict spend governance |
| **Median time from spec to review-ready PR** | `14 min` | Industrial delivery speed without compromising engineering standards |

---

## Repository Structure

```text
gade/
├── specs/          # Functional and technical specifications (OpenSpec)
├── engine/         # Task orchestrator, context management, and cost circuit breakers
├── gates/          # Deterministic validators (architecture, test suites, security)
├── showcase/       # Browser-playable demo app and delivery metrics dashboard
└── docs/
    └── adr/        # Architecture Decision Records (trade-offs, failures, and lessons)
```

---

## Roadmap

- [x] Spec-driven pipeline with deterministic validation and bounded retries.
- [x] Per-task token budget enforcement (FinOps circuit breaker).
- [x] Live browser showcase deployed with auditable delivery history.
- [ ] Comparative benchmarks across local and cloud LLM backends.
- [ ] Interactive web dashboard to inspect the full lifecycle of each Pull Request.

---

## About the Author

Designed and built by Germán Ramos, Senior Software Engineer and Solutions Architect with **20+ years of experience** delivering production systems.

This project is built on a practical conviction: the real challenge of AI in enterprise engineering is not generating more lines of code—it is **preserving control, quality, and predictability when the marginal cost of writing code approaches zero**.

- **LinkedIn:** [linkedin.com/in/germanramosgarcia](https://linkedin.com/in/germanramosgarcia)
- **Contact:** german.ramos@gmail.com
