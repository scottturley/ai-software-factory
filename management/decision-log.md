# Decision Log

This log records durable factory decisions and unresolved decisions that need an accountable owner. Product-specific decisions should remain in the relevant product repository and may be referenced here when they affect factory capabilities.

## Record format

Each decision record includes:

- **ID and title**
- **Date and status:** Proposed, Accepted, Superseded, or Rejected
- **Owner / approver**
- **Context and decision**
- **Alternatives considered**
- **Consequences and follow-up**

An accepted decision may be changed only by a later record that explicitly supersedes it.

## Accepted foundational decisions

### D-001 — Separate the factory from product repositories

- **Date / status:** 2026-12-12 / Accepted as an initial constraint
- **Owner / approver:** Factory Director
- **Context:** Factory capabilities should be reusable; Benefits Navigator has an independent product lifecycle.
- **Decision:** Keep factory governance and reusable artifacts in `ai-software-factory`. Keep Benefits Navigator implementation, product specifications, and product evidence in `benefits-navigator`, with references rather than duplication where integration is needed.
- **Alternatives:** monorepo; product implementation inside the factory repository.
- **Consequences:** cross-repository assignments require explicit scope and traceability. The factory repository contains no product application code.

### D-002 — Keep the factory technology-independent

- **Date / status:** 2026-12-12 / Accepted as an operating principle
- **Owner / approver:** Factory Director
- **Context:** The factory should serve products with different languages, platforms, and constraints.
- **Decision:** Define contracts in terms of capabilities, inputs, outputs, controls, and evidence before selecting implementations.
- **Alternatives:** standardize immediately on one application stack or vendor platform.
- **Consequences:** standards and templates avoid tool-specific requirements unless a later scoped decision justifies them.

### D-003 — Require human approval for consequential decisions

- **Date / status:** 2026-12-12 / Accepted as an operating principle
- **Owner / approver:** Factory Director
- **Context:** Agent speed does not transfer accountability for high-impact actions.
- **Decision:** Agents may analyze and prepare proposals, but authorized humans approve consequential governance, risk, production, data, release, and benefits-impacting decisions.
- **Alternatives:** autonomy based only on agent confidence; approval after the action.
- **Consequences:** workflows must expose approval gates and bind approvals to the reviewed evidence.

### D-004 — Defer selection of an agent-orchestration framework

- **Date / status:** 2026-12-12 / Accepted as an initial constraint
- **Owner / approver:** Factory Director
- **Context:** Workflow and control requirements are not yet validated.
- **Decision:** Begin with manual coordination and define framework-neutral role and artifact contracts. Select automation only after requirements, threat modeling, and pilot evidence exist.
- **Alternatives:** select a framework during repository initialization.
- **Consequences:** no tool-specific orchestration code or state belongs in the foundation stage.

### D-005 — Treat version-controlled artifacts as durable evidence

- **Date / status:** 2026-12-12 / Accepted as an operating principle
- **Owner / approver:** Factory Director
- **Context:** Factory work must be reviewable without relying on ephemeral chat context.
- **Decision:** Store approved specifications, decisions, policies, templates, and evidence definitions as version-controlled artifacts. Link rather than copy sensitive or externally governed evidence.
- **Alternatives:** use conversational history as the primary record.
- **Consequences:** every workflow includes an artifact and handoff expectation; sensitive data remains outside the repository.

## Open decisions

### O-001 — Minimum approval matrix

- **Status / owner:** Open / Factory Director
- **Question:** Which named roles may approve each class of architecture, security, privacy, accessibility, domain, release, and exception decision?
- **Needed by:** Before the first product implementation pilot.

### O-002 — Standard artifact metadata

- **Status / owner:** Open / Unassigned
- **Question:** What minimum identifiers, lifecycle states, links, and evidence fields enable traceability without imposing an orchestration technology?
- **Needed by:** Before repeatable role handoffs or automated artifact validation.

### O-003 — Initial agent role set and independence rules

- **Status / owner:** Open / Factory Director
- **Question:** Which specialized roles are needed for the first pilot, and which reviews require a distinct human or agent context?
- **Needed by:** Before approving agent role contracts.

### O-004 — Benefits Navigator pilot scope and domain authority

- **Status / owner:** Open / Factory Director
- **Question:** Which low-risk Utah benefits scenario should be the first dry run, and who is qualified to approve source interpretation and eligibility behavior?
- **Needed by:** Before preparing the first product pilot packet.

### O-005 — Evaluation thresholds and stage-transition criteria

- **Status / owner:** Open / Unassigned
- **Question:** What baselines and thresholds demonstrate that additional automation improves outcomes without weakening oversight?
- **Needed by:** Before transition beyond manual coordination.

### O-006 — Repository licensing and external contribution model

- **Status / owner:** Open / Factory Director
- **Question:** Is the factory private or intended for external distribution, and what license, contribution, and disclosure rules apply?
- **Needed by:** Before accepting external contributions or publishing the repository.

## Assumptions awaiting validation

- The Factory Director is the initial approver for all consequential factory decisions.
- Benefits Navigator can use synthetic scenarios for initial workflow and evaluation design.
- The factory can begin with Markdown artifacts and manual checks without limiting later structured automation.
- Product repositories will adopt compatible local instructions while retaining product-specific governance.

These assumptions are not substitutes for approval where an open decision applies.
