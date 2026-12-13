# AI Software Factory Charter

**Status:** Initial baseline

**Owner:** Factory Director
**Applies to:** Factory governance and factory-enabled product engineering

## Mission

The AI Software Factory exists to create a repeatable, trustworthy, and continuously improving capability for designing, building, testing, securing, deploying, and maintaining software with coordinated human and AI contribution.

Its first product relationship is with Benefits Navigator, beginning with Utah benefits eligibility. The product is a proving ground for the factory, not a reason to embed product-specific implementation in this repository.

## Intended outcomes

- Shorter time from validated need to verified software change.
- Higher consistency in specifications, implementation, review, and evidence.
- Reuse of proven engineering capabilities across products and technology stacks.
- Clear accountability for agent actions and human decisions.
- Measurable improvement in quality, security, privacy, accessibility, and maintainability.
- Auditable traceability from need through decision, change, verification, and release.

## Scope

The factory governs and maintains:

- the common operating model for human and AI contributors;
- agent role contracts, boundaries, and handoff expectations;
- language-independent reference architecture and engineering standards;
- reusable workflows, templates, and engineering capabilities;
- policies and approval gates;
- evaluation methods, evidence requirements, and improvement loops; and
- a portfolio-level record of decisions, risks, and lessons.

## Out of scope

Until separately approved, the factory does not:

- contain product application code or production data;
- make autonomous consequential decisions;
- deploy or operate production products;
- determine legal benefit eligibility policy;
- select a universal programming language, cloud, deployment platform, or agent-orchestration framework; or
- replace accountable product, domain, legal, security, privacy, or accessibility owners.

## Operating principles

1. **Specification-driven development:** intended behavior and acceptance evidence are defined before implementation.
2. **Language-independent architecture:** capabilities and boundaries precede technology selection.
3. **Reusable engineering capabilities:** repeatable value is extracted without forcing false uniformity.
4. **Automated testing and governance:** automation supplies fast, consistent evidence while preserving required review.
5. **Specialized AI engineering agents:** roles are bounded by explicit inputs, outputs, permissions, and escalation rules.
6. **Version-controlled artifacts:** durable specifications, decisions, policies, and evidence are reviewable and historied.
7. **Human approval for consequential decisions:** accountability remains with authorized people.
8. **Security and privacy by design:** risk controls are requirements, not late-stage checks.
9. **Continuous factory improvement:** outcomes and failures update the factory's shared assets.

## Governance roles

### Factory Director

- Owns the charter, priorities, risk tolerance, funding, and final governance decisions.
- Approves consequential decisions and exceptions or delegates approval in writing.
- Accepts or rejects factory stage transitions.

### Factory Engineer

- Maintains factory artifacts and proposes standards, workflows, controls, and improvements.
- Ensures assignments include acceptance criteria and verification evidence.
- Escalates unresolved or consequential decisions to the Factory Director.

### Product Owner or Domain Owner

- Owns product outcomes, domain correctness, stakeholder needs, and product acceptance.
- Provides authoritative interpretations or routes them to qualified authorities.

### Specialized AI Agent

- Operates within an assigned role, scope, and permission boundary.
- Produces traceable artifacts and evidence; identifies uncertainty and escalates decisions.
- Has no independent authority to approve a consequential decision.

### Independent Reviewer

- Evaluates evidence against the specification and applicable policy.
- Must be sufficiently independent for the risk being reviewed; a simulated role change is not automatically independent review.

## Decision model

Work is classified by consequence and reversibility:

- **Routine and reversible:** agents or engineers may act within an approved specification and report the result.
- **Material but reversible:** prepare a proposal and obtain review from the accountable owner before integration.
- **Consequential or difficult to reverse:** obtain explicit approval from the Factory Director or formally delegated authority before action.

Consequential decisions include governance or policy changes, risk acceptance, production changes, access to personal data, public release, durable cross-product technology commitments, and changes that could affect a person's access to public benefits.

Decisions and exceptions must record context, alternatives, rationale, owner, date, status, and consequences in the decision log or an approved linked record.

## Lifecycle and gates

Factory-enabled delivery uses these logical gates:

1. **Intake:** authorized need, owner, scope, and expected outcome are clear.
2. **Specification:** requirements, constraints, risks, and acceptance criteria are reviewable.
3. **Design:** boundaries, alternatives, decisions, and verification approach are explicit.
4. **Implementation:** changes remain within scope and produce traceable evidence.
5. **Verification:** acceptance, quality, security, privacy, and other applicable checks pass.
6. **Release approval:** the accountable human accepts evidence and residual risk.
7. **Learning:** operational outcomes and evaluation findings update shared factory assets.

The detailed workflow may vary by risk and product, but required approvals may not be removed by tailoring.

## Measures of factory health

Measures will be baselined before targets are set. Candidate measures include:

- requirement-to-evidence traceability coverage;
- first-pass acceptance rate and escaped-defect rate;
- review and delivery cycle time;
- security, privacy, and accessibility findings by severity;
- agent escalation quality and unsupported-claim rate;
- reuse rate and reuse-related defect rate; and
- number and age of policy exceptions and unresolved decisions.

Metrics inform judgment; they must not reward hidden risk, shallow tests, or unnecessary output.

## Change control

Changes to this charter require a recorded proposal and explicit Factory Director approval. Other factory artifacts follow their documented review path. Emergency deviations must be time-bounded, recorded, and reviewed after the event.

## Initial assumptions

- A human Factory Director remains the final accountable authority.
- Product repositories retain their own histories, instructions, delivery pipelines, and access controls.
- Early factory work is manually coordinated and documentation-first.
- Real benefit-applicant data is unnecessary for foundational development and evaluation.
- Technology choices may differ by product as long as shared evidence and control contracts are satisfied.

Unresolved governance and implementation questions are tracked in the [decision log](decision-log.md) and prioritized in the [backlog](backlog.md).
