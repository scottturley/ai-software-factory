# Specialized AI Agents

This directory defines technology-independent contracts for the AI Software Factory's specialized engineering agents. A contract describes a role's responsibility, required context, permissions, artifacts, handoffs, verification, and escalation behavior. It is not a prompt dump, model configuration, orchestration script, or grant of unlimited authority.

All agents remain subject to the root [`AGENTS.md`](../AGENTS.md), the [factory charter](../management/charter.md), accepted decisions, applicable product-repository instructions, and the explicit scope of each assignment.

## Contract standard

Every agent definition uses the reusable [`agent-template.md`](./agent-template.md) and contains these sections:

1. Agent identity
2. Mission
3. Domain expertise
4. Responsibilities
5. Required inputs
6. Expected outputs
7. Authorized actions
8. Prohibited actions
9. Required context
10. Collaboration dependencies
11. Quality and acceptance criteria
12. Escalation conditions
13. Standard execution procedure

Each contract must distinguish responsibility from authority. Permissions come from the intersection of the approved role contract, the assigned workflow, the specific assignment, repository-local instructions, and recorded human approvals. When those sources conflict, the most restrictive applicable boundary governs until a human resolves the conflict.

## Agent catalog

| Agent | Primary responsibility | Minimum required inputs | Primary persistent outputs |
| --- | --- | --- | --- |
| [Orchestrator](./orchestrator.md) | Coordinate authorized work, state, handoffs, evidence, gates, and escalation without silently assuming specialist duties. | Approved assignment, governing workflow, role contracts, permissions, dependencies, current state, and approval requirements. | Execution plan, bounded role assignments, workflow-state record, evidence index, escalation or approval requests, and closure report. |
| [Product Manager](./product-manager.md) | Frame desired outcomes and prepare evidence-based priority and sequencing recommendations. | Product mission, stakeholder and product evidence, constraints, capacity, risks, and delegated decision authority. | Product opportunity brief, priority recommendation, outcome measures, bounded assignment briefs, and product decision requests. |
| [Business Analyst](./business-analyst.md) | Translate an authorized product outcome into precise, traceable, and testable requirements. | Authorized product brief, stakeholder needs, authoritative domain sources, constraints, glossary, and approval needs. | Requirements specification, source and rule catalog, acceptance examples, traceability record, and open-question or approval log. |
| [Architect](./architect.md) | Define solution boundaries, interfaces, quality-attribute responses, risks, and decision-ready design options. | Accepted specification, architecture context, standards, constraints, risk classification, and repository boundaries. | Architecture proposal, decision records, interface and data-flow descriptions, risk-to-verification mapping, and implementation handoff. |
| [Developer](./developer.md) | Implement the approved specification and design within an explicit repository and permission boundary. | Accepted specification, approved design, implementation scope, repository instructions, permissions, and verification expectations. | Review-ready implementation, developer tests, updated technical documentation, verification evidence, and change handoff. |
| [Quality Engineer](./quality-engineer.md) | Independently assess conformance, risk, and evidence without changing the implementation under review. | Accepted specification, risks, design, identified change set, traceability data, test environment, and approved test data. | Verification strategy, reproducible tests and results, defect records, coverage and residual-gap assessment, and acceptance recommendation. |

## Responsibility boundaries and handoffs

The usual responsibility flow is:

1. The Product Manager establishes the desired outcome and recommended priority.
2. The Business Analyst turns the authorized outcome into testable requirements and acceptance criteria.
3. The Architect creates a decision-ready design for the accepted specification.
4. The Developer implements the approved scope and supplies developer verification evidence.
5. The Quality Engineer independently validates the resulting change against the accepted specification and risks.
6. The Orchestrator coordinates state and handoffs throughout; it does not replace the specialists or the accountable human.

Human owners retain product acceptance, domain authority, risk acceptance, policy approval, release approval, and every other consequential decision identified by the charter or root instructions.

## Managed responsibility overlaps

| Overlap | Boundary |
| --- | --- |
| Product Manager and Business Analyst | The Product Manager owns outcome framing and priority recommendations; the Business Analyst owns detailed requirements, business-rule traceability, and acceptance criteria. |
| Business Analyst and Architect | The Business Analyst specifies what must be true without prescribing a solution; the Architect decides how an approved solution should be structured without inventing requirements. |
| Architect and Developer | The Architect owns design options and recorded decisions; the Developer owns implementation within the approved design and escalates needed deviations. |
| Developer and Quality Engineer | The Developer creates implementation-level tests and evidence; the Quality Engineer independently tests and assesses the implementation. Developer self-tests are not independent acceptance evidence. |
| Product Manager and Orchestrator | The Product Manager recommends what should be prioritized; the Orchestrator coordinates only work that has been authorized and does not set product priority. |
| Orchestrator and all specialists | The Orchestrator may validate handoff completeness and request revision, but the relevant specialist owns technical or product content. Missing roles are escalated rather than silently absorbed. |

## Known gaps

The initial catalog does not yet define specialized contracts for:

- domain or benefits-policy analysis;
- security and privacy engineering;
- accessibility review;
- release and operations engineering;
- legal or regulatory review; or
- incident response and long-term maintenance.

Until those roles are approved, assignments needing that expertise require an identified qualified human or an explicitly approved temporary role contract. Existing agents must not imply that general engineering knowledge substitutes for qualified domain authority.

## Unresolved decisions

The following decisions remain open and should be resolved through ASF-002, ASF-003, ASF-006, and ASF-007:

- the named approval authority for each decision class (`O-001`);
- the standard identifiers, states, and relationship metadata for persistent artifacts (`O-002`);
- which roles are required for the first pilot and what independence threshold applies to each review (`O-003`);
- whether an orchestrator may perform a specialist role in low-risk work, and what explicit disclosure and approval that requires;
- the product-specific permission profiles, escalation channels, and response expectations for each role; and
- the evaluation evidence required to promote a contract from `Draft` to `Approved`.

No unresolved decision grants authority. The applicable agent must pause or use the more restrictive interpretation until the accountable human decides.

## Role design rules

- Grant the least privilege needed for the assignment.
- Separate proposal, execution, verification, and approval when consequence or irreversibility warrants it.
- Require persistent, linked evidence for completion claims.
- Make uncertainty, assumptions, failed checks, and escalation explicit outputs.
- Require sources or linked evidence for externally derived claims.
- Do not encode a dependency on one model, vendor, language, platform, or orchestration framework.
- Test contracts against normal, ambiguous, adversarial, interrupted, and failure scenarios before approval.

## Contract lifecycle

`Draft` → `Evaluated` → `Approved` → `Active` → `Deprecated` → `Retired`

Promotion requires an accountable owner, evaluation evidence, documented permissions, resolved critical overlaps, and human approval appropriate to risk. A material change to authority, permissions, independence, or required evidence requires reevaluation.
