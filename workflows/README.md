# Workflows

This directory defines repeatable, technology-independent procedures for moving authorized work through specification, implementation, verification, approval, release, and learning.

## Purpose

A workflow is an auditable contract among people, agents, repositories, and controls. It defines states and evidence; it is not tied to a workflow engine or agent-orchestration framework.

## Minimum delivery workflow

The initial workflow to formalize is:

1. **Intake** — identify the authorized need, owner, stakeholders, scope, outcome, and product repository.
2. **Triage** — classify risk, data sensitivity, consequence, urgency, and required reviewers.
3. **Specify** — define behavior, non-goals, constraints, acceptance criteria, evidence, and open decisions.
4. **Design** — document boundaries, alternatives, decisions, threats, failure modes, and verification strategy.
5. **Plan** — create small assignments, dependencies, permission boundaries, gates, and rollback options.
6. **Implement** — make traceable changes in the authorized repository and preserve intermediate evidence.
7. **Verify** — test acceptance, regressions, security, privacy, accessibility, and domain correctness as applicable.
8. **Approve** — present evidence and residual risk to the accountable human for consequential decisions.
9. **Release and observe** — use the product's approved delivery and operational process.
10. **Learn** — compare outcomes with expectations and propose improvements to factory assets.

## Required workflow definition

Every workflow must document:

- owner, purpose, scope, trigger, and completion condition;
- roles and responsibility for each state;
- entry criteria, exit criteria, inputs, outputs, and evidence;
- allowed actions and required permissions;
- decision and approval gates;
- timeout, cancellation, retry, duplicate-work, and partial-failure behavior;
- escalation, exception, rollback, and recovery paths;
- audit and traceability requirements; and
- evaluation measures and improvement feedback.

## Handoffs

A handoff includes the accepted specification, relevant decisions, artifact locations, changes made, verification evidence, known limitations, risks, and explicit questions for the receiver. The receiver checks required preconditions rather than assuming the prior role completed them.

## Automation boundary

Manual execution is the baseline until the workflow is validated. Candidate automation must preserve semantics, make state and failures visible, enforce permission and approval boundaries, and fail safe. No workflow definition in this directory selects an orchestration framework.
