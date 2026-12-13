# Agents

This directory defines technology-neutral contracts for specialized AI engineering roles. A role definition describes responsibility and boundaries; it is not a prompt dump, model configuration, orchestration script, or grant of authority.

## Purpose

Agent contracts make work assignable, reviewable, and safe across products and tools. They should enable a human coordinator—or a future approved orchestrator—to determine:

- what a role is expected to accomplish;
- what context and artifacts it requires;
- what it may read, change, or invoke;
- what evidence it must return;
- when it must stop or escalate; and
- which other role or human accepts the handoff.

## Required role-contract fields

Every approved role definition must include:

1. **Purpose and outcomes** — the role's bounded contribution.
2. **Inputs and preconditions** — required specification, context, approvals, and evidence.
3. **Outputs** — durable artifacts and handoff content.
4. **Permissions** — allowed repositories, tools, data classes, and actions.
5. **Prohibited actions** — decisions or mutations outside the role's authority.
6. **Operating procedure** — expected checks and reasoning checkpoints.
7. **Escalation triggers** — ambiguity, conflict, risk, or failure conditions requiring a human.
8. **Verification** — how output correctness and completeness are assessed.
9. **Handoff contract** — recipient, acceptance conditions, and unresolved-item format.
10. **Independence requirements** — reviews the producing role may not self-approve.
11. **Version and owner** — accountable maintainer and change history.

## Initial role families to evaluate

- product and business analysis;
- domain analysis;
- solution architecture;
- implementation;
- quality engineering;
- security and privacy review;
- accessibility review;
- release and operations; and
- workflow coordination.

These are candidates, not approved autonomous actors. One agent may perform multiple low-risk roles during early manual pilots, but it must identify the active role and may not claim independent review merely by changing labels.

## Current candidate definitions

- [Architect](./architect.md)
- [Business Analyst](./business-analyst.md)
- [Developer](./developer.md)
- [Workflow Coordinator](./orchestrator.md)
- [Product Manager](./product-manager.md)
- [Quality Engineer](./quality-engineer.md)

These definitions are colocated here so future orchestration can discover and evaluate them as a coherent role catalog. They remain drafts until approved through ASF-006; file placement does not grant authority or activate autonomous behavior.

## Role design rules

- Grant the least privilege needed for the assignment.
- Separate proposal, execution, and approval when consequence or irreversibility warrants it.
- Make uncertainty and escalation explicit outputs.
- Require citations or linked evidence for externally sourced claims.
- Do not encode a dependency on one model, vendor, programming language, or orchestration framework.
- Test role contracts against normal, ambiguous, adversarial, and failure scenarios before broad use.

## Lifecycle

`Draft` → `Evaluated` → `Approved` → `Active` → `Deprecated` → `Retired`

Promotion requires an owner, evaluation evidence, documented permissions, and approval appropriate to risk. Material permission or authority changes require reevaluation.
