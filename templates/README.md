# Templates

This directory contains reusable, technology-independent structures for factory artifacts. Templates improve completeness and traceability without replacing professional judgment.

## Planned template catalog

The initial catalog should include:

- product or assignment intake;
- problem statement and product brief;
- specification and acceptance criteria;
- architecture or design proposal;
- threat model and privacy assessment;
- implementation and verification plan;
- decision and approval record;
- test and evaluation plan;
- review, exception, and risk-acceptance record;
- agent handoff and completion report;
- incident and learning review; and
- reusable capability proposal.

## Common metadata

Where applicable, templates should capture:

- stable identifier, title, owner, reviewers, and status;
- creation date, revision, and superseded artifact;
- purpose, scope, non-goals, stakeholders, and affected repositories;
- source requirements and linked decisions;
- assumptions, dependencies, constraints, and open questions;
- security, privacy, accessibility, safety, and domain considerations;
- acceptance criteria and required evidence;
- approval requirements and recorded outcome; and
- follow-up work and retention location.

## Template design rules

- Explain why each field exists and when it may be omitted.
- Prefer observable statements over broad claims such as “secure” or “complete.”
- Separate facts, assumptions, decisions, proposals, and approvals.
- Avoid fields tied to a particular programming language, vendor, model, or orchestration tool.
- Include concise examples using synthetic, non-sensitive information.
- Make important risks and unresolved decisions visible rather than burying them in prose.
- Support later structured validation without making a file format decision prematurely.

## Lifecycle and use

Templates use `Draft`, `Trial`, `Approved`, `Deprecated`, and `Retired` states. Trial templates must be tested in a real or representative workflow and revised from user feedback before approval.

A completed template is an artifact, not proof of quality. Reviewers evaluate the content and evidence. Product-specific completed artifacts belong in the product repository unless a factory-level decision specifies otherwise.
