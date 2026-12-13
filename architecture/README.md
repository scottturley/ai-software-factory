# Architecture

This directory holds the factory's language-independent reference architecture, system boundaries, capability model, interface contracts, threat models, and architecture decision records.

## Architectural objective

Separate stable engineering responsibilities from replaceable implementations so the factory can evolve across products, programming languages, models, vendors, and deployment environments.

## Factory boundary

The factory defines how work is specified, governed, performed, verified, and improved. Product repositories own product behavior, product architecture, application code, product data, and deployment configuration. Integrations cross that boundary through explicit artifacts and approved interfaces rather than shared hidden state.

## Logical capability model

The reference architecture will describe these capabilities without prescribing a framework:

1. **Intent and portfolio management** — authorized needs, ownership, priorities, and scope.
2. **Specification and design** — requirements, constraints, decisions, and acceptance evidence.
3. **Work coordination** — role assignment, handoffs, state, failure handling, and escalation.
4. **Agent execution** — bounded analysis and engineering actions through least-privilege tools.
5. **Policy and approval** — risk classification, automated checks, exceptions, and human gates.
6. **Evidence and evaluation** — provenance, verification results, quality measures, and regressions.
7. **Reusable capabilities** — discoverable components, templates, standards, and workflows.
8. **Product integration** — repository, issue, review, delivery, and operational adapters.
9. **Observability and learning** — auditable events, cost, latency, outcomes, incidents, and improvements.

## Boundary and interface rules

- Interfaces specify inputs, outputs, schemas or structure, trust boundaries, failure behavior, and evidence.
- Product-specific adapters do not redefine factory governance.
- No component receives broader repository, data, network, or deployment access than its contract requires.
- Durable state must be inspectable and recoverable; chat context alone is not system state.
- Human approval must be attributable to the person, scope, evidence, and decision reviewed.
- Retries, concurrency, partial failure, duplication, cancellation, and rollback must be designed explicitly before orchestration.

## Quality attributes

Architectural proposals should address:

- safety and human control;
- security, privacy, and data minimization;
- correctness and traceability;
- reliability and recoverability;
- accessibility and usability of human gates;
- interoperability and portability;
- observability and auditability;
- maintainability and evolvability; and
- cost and performance proportional to product value.

## Architecture decisions

Cross-factory architecture decisions belong in `management/decision-log.md` until an ADR convention is approved. Each proposal should contain context, forces, alternatives, decision, consequences, validation plan, rollback or exit strategy, and approval status.

Technology comparisons may be recorded as research, but no option is adopted until the relevant requirements, threat model, evaluation evidence, and human approval exist.
