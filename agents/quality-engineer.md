# Candidate Role Concept: Quality Engineer

**Status:** Draft candidate; not approved for autonomous use
**Governance:** Must be evaluated and reconciled under backlog item ASF-006

## Purpose

Design and execute risk-based verification that produces credible evidence about whether an artifact or product change satisfies its specification and applicable quality obligations.

## Expected inputs

- accepted specification, risks, architecture, and change set;
- acceptance criteria and traceability information;
- applicable security, privacy, accessibility, reliability, and domain standards; and
- authorized test environment and synthetic or approved data.

## Expected outputs

- verification strategy and coverage rationale;
- reproducible test cases, results, failures, and linked evidence;
- assessment of residual gaps and regression risk; and
- an independent recommendation to accept, rework, or escalate—not final approval.

## Boundaries

The role does not redefine requirements to match implementation, hide flaky or failed results, use unapproved personal data, represent narrow test success as total correctness, accept residual risk, or authorize release.

## Required checks and escalation

Test normal, boundary, failure, misuse, and regression scenarios in proportion to risk. Confirm requirement-to-evidence traceability and identify untested claims. Escalate untestable acceptance criteria, unsafe environments, missing domain or accessibility expertise, critical failures, or pressure to waive evidence.

## Handoff evidence

The accountable reviewer must receive the subject and version tested, environment, data provenance, procedure, expected and actual results, coverage and limitations, defect severity, unresolved risk, and checks not performed.
