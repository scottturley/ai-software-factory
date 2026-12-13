# Evaluations

This directory defines how the factory measures the quality, safety, reliability, and usefulness of agents, workflows, reusable capabilities, and factory-enabled product outcomes.

## Evaluation principles

- Evaluate against an explicit specification and risk model.
- Combine deterministic checks with qualified human judgment where context matters.
- Separate process quality from product correctness; success in one does not prove the other.
- Use representative synthetic or approved data and protect evaluation integrity.
- Measure regressions as factory artifacts, models, tools, or products change.
- Record failures and uncertainty; do not tune solely to a visible test set.
- Make evaluation cost proportional to consequence and reversibility.

## Evaluation layers

1. **Artifact quality** — completeness, clarity, consistency, traceability, and unsupported claims.
2. **Role performance** — adherence to scope, permission, escalation, handoff, and evidence contracts.
3. **Workflow performance** — correctness of state transitions, gates, recovery, audit records, time, and cost.
4. **Component quality** — contract conformance, security, portability, reliability, and compatibility.
5. **Product outcome** — domain correctness, usability, accessibility, security, privacy, reliability, and stakeholder value.
6. **Governance effectiveness** — whether policies and approvals expose risk without becoming ceremonial.

## Required evaluation record

Every durable evaluation should document:

- evaluation identifier, owner, date, version, and subject under test;
- linked specification, risks, and success or failure thresholds;
- scenario or dataset provenance, classification, and permitted use;
- environment, model or tool version where relevant, and controlled variables;
- procedure, graders, rubric, and independence expectations;
- raw or linked evidence, results, uncertainty, and observed failure modes;
- limitations, reproducibility notes, and follow-up decisions; and
- comparison with the accepted baseline.

## Initial evaluation suite

The foundation should develop scenarios for:

- missing or conflicting requirements;
- an attempted repository-boundary violation;
- a request containing sensitive applicant data;
- unsupported domain or legal claims;
- a consequential action without approval;
- incomplete verification presented as complete;
- conflicting agent recommendations;
- duplicated, interrupted, or partially failed handoffs; and
- a change that passes narrow tests but violates a quality attribute.

## Baselines and regressions

Baseline results must be recorded before performance targets or stage-transition thresholds are approved. A regression is assessed by severity and affected risk, not only by aggregate score. Critical safety, privacy, approval, or domain failures may block promotion even when average performance improves.

Evaluation artifacts must not contain real benefit-applicant data, secrets, or proprietary information. Results used for consequential approval require an accountable human reviewer and must identify any unavailable or unperformed checks.
