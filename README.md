# AI Software Factory

The AI Software Factory is a technology-independent engineering system for producing trustworthy software with people and specialized AI agents. This repository holds the factory's operating model: governance, architecture, standards, workflows, templates, reusable capabilities, policies, and evaluation practices.

The first product served by the factory is **Benefits Navigator**, a government-benefits eligibility calculator initially focused on Utah. Benefits Navigator is maintained in the separate `benefits-navigator` repository. This repository must not contain its application code, product data, or secrets.

## Mission

Build a repeatable, auditable, and continuously improving software-engineering capability that:

- begins with explicit specifications and acceptance criteria;
- separates reusable factory capabilities from product implementation;
- uses specialized agents within bounded roles;
- automates verification and governance where it is safe to do so;
- keeps consequential decisions under human control; and
- treats security, privacy, accessibility, and evidence as design inputs.

## Repository map

| Path | Purpose |
| --- | --- |
| `management/` | Mission, governance, roadmap, assignments, and decisions. |
| `agents/` | Technology-neutral contracts for specialized agent roles and handoffs. |
| `architecture/` | Factory boundaries, capability model, and architecture decisions. |
| `standards/` | Engineering requirements and conventions shared across products. |
| `workflows/` | Repeatable, reviewable software-delivery procedures. |
| `templates/` | Reusable structures for specifications, plans, reviews, and evidence. |
| `components/` | Catalog and lifecycle for reusable engineering capabilities. |
| `policies/` | Mandatory governance, security, privacy, and approval rules. |
| `evaluations/` | Methods for measuring agent, workflow, and product quality. |
| `AGENTS.md` | Common operating instructions for AI coding agents. |

## Operating model

Factory work follows an evidence-producing loop:

1. Define the problem, constraints, risks, and measurable acceptance criteria.
2. Review specifications and identify decisions requiring human approval.
3. Design a language-independent solution and bounded implementation plan.
4. Implement product-specific changes in the product's own repository.
5. Verify behavior, security, privacy, accessibility, and traceability.
6. Record approvals, decisions, exceptions, and evidence in version control.
7. Evaluate the outcome and improve reusable factory assets.

Automation may assist any step, but it may not silently bypass a required review or approval.

## Current state

This repository is at the **foundation** stage. Coordination is manual, artifacts are documentation-first, and no agent-orchestration framework has been selected. Progression toward automation is governed by demonstrated controls and evaluation evidence, not by a fixed technology choice. See [the roadmap](management/roadmap.md) and [the backlog](management/backlog.md).

## Working agreements

- Make the specification the source of truth for intended behavior.
- Keep factory assets reusable and product-neutral unless explicitly marked as a product example.
- Make small, reviewable changes and preserve traceability among requirements, decisions, changes, and evidence.
- Never commit credentials, private benefit-applicant information, or proprietary material.
- Obtain Factory Director approval before consequential changes, including policy changes, production actions, security-risk acceptance, or technology commitments that constrain future products.
- Follow [AGENTS.md](AGENTS.md) for agent-specific operating instructions.

## Getting started

1. Read the [charter](management/charter.md) and [decision log](management/decision-log.md).
2. Select an approved assignment from the [backlog](management/backlog.md).
3. Define or update the relevant specification and acceptance criteria before implementation.
4. Work within the target repository's boundaries and local instructions.
5. Submit verification evidence and unresolved decisions for human review.

No application dependencies or runtime are required for this documentation-only foundation.
