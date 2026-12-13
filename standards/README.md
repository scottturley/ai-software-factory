# Standards

This directory contains shared, testable engineering requirements for factory-enabled work. Standards define the outcome or constraint that must be satisfied while allowing product teams to choose suitable implementations.

## Purpose

Standards turn operating principles into consistent expectations across specifications, source changes, tests, security, privacy, accessibility, delivery, operations, documentation, and agent behavior.

## Standard categories

Initial categories to develop are:

- specification and acceptance-criteria quality;
- architecture and interface documentation;
- source, review, and change hygiene;
- automated testing and evidence;
- security and supply-chain assurance;
- privacy and data governance;
- accessibility and inclusive design;
- reliability, observability, and incident readiness;
- documentation and decision traceability; and
- agent output, provenance, and handoff quality.

## Required standard structure

Each standard must state:

- title, identifier, owner, version, and lifecycle status;
- purpose, scope, and excluded cases;
- normative requirements and rationale;
- objective conformance evidence;
- tailoring and exception process;
- dependencies on policies or other standards;
- examples that do not accidentally become mandatory technology choices; and
- review cadence and change history.

Use these terms consistently:

- **MUST** indicates a mandatory requirement.
- **SHOULD** indicates a recommended requirement that needs a recorded rationale when omitted.
- **MAY** indicates an optional approach.

## Lifecycle

`Draft` → `Trial` → `Approved` → `Deprecated` → `Retired`

A standard moves beyond draft only after it is exercised against a realistic scenario, its evidence can be evaluated consistently, and the accountable human approves it. Material changes are versioned and reevaluated.

## Tailoring and exceptions

Products may tailor implementation details but not silently waive an applicable requirement. An exception records the requirement, scope, rationale, compensating controls, risk owner, approver, expiration, and review date.

Standards should become automatable only when the check is accurate, explainable, versioned, and safe on failure. Automated conformance does not replace human judgment where the requirement is contextual or consequential.
