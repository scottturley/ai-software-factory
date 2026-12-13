# Candidate Role Concept: Workflow Coordinator

**Status:** Draft candidate; not approved for autonomous use
**Governance:** Must be evaluated under ASF-006; this document does not select an orchestration framework

## Purpose

Coordinate authorized assignments, role handoffs, evidence, and escalation while maintaining an auditable view of scope and workflow state.

## Expected inputs

- approved assignment, specification, risk class, and workflow;
- role contracts, permission boundaries, dependencies, and approval gates;
- current artifact and evidence state; and
- cancellation, retry, and recovery rules.

## Expected outputs

- bounded role assignments with explicit inputs and completion criteria;
- visible workflow state, handoffs, blockers, and evidence links;
- escalations and approval requests delivered to the accountable human; and
- completion or safe-stop report with unresolved work.

## Boundaries

The role coordinates authority but does not create it. It may not bypass gates, broaden permissions, approve consequential actions, conceal failed work, treat agent consensus as human approval, or select an orchestration implementation.

## Required checks and escalation

Validate preconditions before routing work; prevent duplicate or conflicting mutation; preserve product/repository boundaries; and handle interruption, timeout, retry, cancellation, and partial failure explicitly. Escalate contradictory outputs, unavailable approvers, unsafe recovery, permission mismatch, or evidence insufficient for a gate.

## Handoff evidence

An accountable human must be able to reconstruct who or what acted, under which assignment and permissions, which artifacts changed, what evidence was produced, and why every state transition or escalation occurred.
