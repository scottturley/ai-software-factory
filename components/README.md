# Components

This directory governs reusable engineering capabilities shared by factory workflows or products. At the foundation stage it is a catalog and contract location, not a home for application code.

## What qualifies as a component

A factory component provides a bounded, repeatable capability with:

- a clear consumer and use case across more than one assignment;
- technology-neutral behavior or an explicit adapter boundary;
- a named owner and support expectations;
- versioned inputs, outputs, and compatibility rules;
- security, privacy, licensing, and supply-chain review;
- automated or repeatable verification evidence; and
- a documented adoption, upgrade, deprecation, and exit path.

Potential future examples include specification validators, evidence collectors, policy checks, test-data generators, traceability adapters, and evaluation harness interfaces. These examples are not implementation commitments.

## What does not belong here

- Benefits Navigator application code or benefit rules;
- copied product utilities without a demonstrated reusable contract;
- credentials, production data, or applicant information;
- vendor-specific orchestration state;
- generated dependencies or binary artifacts; or
- experimental code presented as approved shared capability.

## Component record

Each proposed component must document:

- identifier, owner, maturity, purpose, and consumers;
- supported contract and explicit non-goals;
- trust boundaries, permissions, and data classification;
- compatibility and portability expectations;
- verification and evaluation results;
- operational, maintenance, cost, and licensing implications;
- known limitations and failure behavior; and
- migration, deprecation, and retirement plan.

## Lifecycle

`Proposed` → `Experimental` → `Qualified` → `Supported` → `Deprecated` → `Retired`

Promotion is evidence-based. A component must not become mandatory merely because it exists. Consumers retain the ability to choose another implementation that satisfies the approved contract and policies.

Reusable implementation code may be introduced later only through an approved assignment, architecture decision, security review, and maintenance commitment.
