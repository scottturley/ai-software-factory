# Factory Backlog

**Status:** Initial prioritized assignments

**Owner:** Factory Director
**Workflow:** `Proposed` → `Approved` → `In progress` → `Review` → `Done` or `Deferred`

## Prioritization rules

- `P0` establishes a prerequisite for safe pilot work.
- `P1` enables repeatability or stronger assurance after prerequisites exist.
- `P2` prepares future automation or portfolio scale.
- An assignment may begin only after its owner, scope, acceptance criteria, and approval needs are clear.
- Completion requires linked evidence; document creation alone is not sufficient when validation is part of the criteria.

## Assignments

### ASF-001 — Define the product-intake and specification package

- **Priority / status:** P0 / Proposed
- **Outcome:** A technology-independent template set that turns a product need into bounded, testable work.
- **Deliverables:** problem brief, stakeholder and domain-owner fields, assumptions, non-goals, risk classification, functional and quality requirements, acceptance criteria, evidence plan, and approval record.
- **Acceptance:** a reviewer can use the package to determine what is authorized, what remains unknown, and how completion will be proven; the package is dry-run against a small synthetic Benefits Navigator scenario without changing that repository.
- **Dependencies / approval:** Factory Director identifies the pilot owner and approves use of Benefits Navigator as the dry-run context.

### ASF-002 — Define decision and human-approval controls

- **Priority / status:** P0 / Proposed
- **Outcome:** A consistent way to classify decisions and bind approvals to reviewed evidence.
- **Deliverables:** decision classes, approver roles, approval record template, expiration and revocation rules, exception process, and examples.
- **Acceptance:** consequential scenarios—including benefit-rule changes, personal-data access, policy exceptions, and release—have unambiguous approval requirements.
- **Dependencies / approval:** validates and may refine the charter; charter changes require Factory Director approval.

### ASF-003 — Specify the minimum delivery workflow

- **Priority / status:** P0 / Proposed
- **Outcome:** A manual end-to-end workflow from intake through learning.
- **Deliverables:** entry and exit criteria, role handoffs, required artifacts, failure and rework paths, approval gates, and evidence checklist.
- **Acceptance:** a tabletop exercise completes every path, identifies the accountable human at each gate, and produces no dependency on an orchestration framework.
- **Dependencies:** ASF-001 and ASF-002.

### ASF-004 — Establish the security and privacy baseline

- **Priority / status:** P0 / Proposed
- **Outcome:** Minimum controls suitable for a benefits-related pilot.
- **Deliverables:** threat-model template, data classification, synthetic-data rules, secrets handling, least-privilege requirements, incident escalation, retention expectations, and security verification checklist.
- **Acceptance:** controls address prompt and tool misuse, supply-chain risk, personal-data exposure, authorization boundaries, and misleading eligibility output; qualified human review needs are explicit.
- **Dependencies / approval:** legal or regulatory claims require qualified review; residual-risk acceptance requires Factory Director approval.

### ASF-005 — Define evaluation strategy and baselines

- **Priority / status:** P0 / Proposed
- **Outcome:** Evidence that workflows and agent outputs are correct, safe, useful, and improving.
- **Deliverables:** evaluation taxonomy, dataset rules, scoring guidance, regression policy, reviewer protocol, and baseline-report template.
- **Acceptance:** includes deterministic checks and human judgment, separates product correctness from agent-process quality, and prevents real applicant data from entering evaluation fixtures.
- **Dependencies:** ASF-001 and ASF-004.

### ASF-006 — Define specialized agent role contracts

- **Priority / status:** P1 / Proposed
- **Outcome:** Approved, bounded responsibilities for analysis, product, architecture, implementation, quality, security, and coordination roles.
- **Deliverables:** for each role, purpose, inputs, outputs, permissions, prohibited actions, required checks, handoffs, escalation triggers, and independence constraints.
- **Acceptance:** overlapping authority and self-approval risks are resolved; the candidate definitions under `agents/` are evaluated, completed, and explicitly approved or rejected.
- **Dependencies:** ASF-002 and ASF-003.

### ASF-007 — Define traceability and artifact metadata

- **Priority / status:** P1 / Proposed
- **Outcome:** A tool-neutral method to connect needs, requirements, decisions, changes, tests, evidence, and approvals.
- **Deliverables:** identifier convention, relationship vocabulary, lifecycle states, minimum metadata, and validation examples.
- **Acceptance:** a pilot change can be reconstructed without relying on chat history or a particular vendor's system.
- **Dependencies:** ASF-001 and ASF-003.

### ASF-008 — Catalog reusable engineering capabilities

- **Priority / status:** P1 / Proposed
- **Outcome:** A governed catalog distinguishing reusable factory capabilities from product-specific code.
- **Deliverables:** catalog template, ownership and maturity fields, compatibility contract, adoption criteria, and retirement process.
- **Acceptance:** candidate reuse is evaluated for security, maintenance cost, evidence quality, and inappropriate product coupling.
- **Dependencies:** ASF-003 and ASF-007.

### ASF-009 — Prepare the first Benefits Navigator pilot packet

- **Priority / status:** P1 / Proposed
- **Outcome:** A director-approved, low-risk assignment ready for execution in the separate product repository.
- **Deliverables:** completed intake/specification, repository-boundary statement, domain-review plan, synthetic test cases, risk assessment, implementation authorization request, and evidence plan.
- **Acceptance:** no application change begins until the packet is approved; eligibility claims have an identified authoritative source and human domain reviewer.
- **Dependencies / approval:** ASF-001 through ASF-005; explicit Factory Director authorization to work in `benefits-navigator`.

### ASF-010 — Define orchestration selection criteria and threat model

- **Priority / status:** P2 / Proposed
- **Outcome:** Framework-neutral criteria for a future orchestration decision.
- **Deliverables:** functional needs, permission model, observability, portability, failure semantics, human-gate support, data handling, cost model, exit strategy, and threat model.
- **Acceptance:** criteria can compare options without preselecting one and cover safe shutdown, replay, auditability, and vendor or model portability.
- **Dependencies:** evidence from Stages 1 and 2 of the roadmap.

### ASF-011 — Define the factory measurement and improvement loop

- **Priority / status:** P2 / Proposed
- **Outcome:** A method for turning delivery and evaluation outcomes into governed improvements.
- **Deliverables:** metric definitions, collection boundaries, review cadence, change experiment template, regression thresholds, and rollback criteria.
- **Acceptance:** metrics discourage gaming, protect sensitive data, and connect an observed problem to an approved factory change and post-change evaluation.
- **Dependencies:** ASF-005 and ASF-007.

## Backlog decisions needed

- Name owners and reviewers for P0 assignments.
- Approve or reorder the proposed priorities.
- Choose the first low-risk Benefits Navigator scenario for a specification dry run.
- Decide what qualified domain, legal, privacy, security, and accessibility review is required for the pilot.

No assignment in this initial backlog authorizes changes to the `benefits-navigator` repository, external communication, dependency installation, commit, push, release, or deployment.
