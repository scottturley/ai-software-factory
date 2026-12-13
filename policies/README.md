# Policies

This directory contains mandatory rules governing factory work. Policies state required outcomes, accountable owners, enforcement expectations, and exception authority. Detailed procedures belong in workflows; recommended techniques belong in standards.

## Initial policy domains

Policies to develop and approve include:

- human authority and consequential-decision approval;
- repository scope, change authorization, and separation of duties;
- information classification, privacy, retention, and approved data use;
- secrets, identity, access, and least privilege;
- secure development and software supply chain;
- accessibility, safety, and responsible AI use;
- evidence, provenance, audit, and record retention;
- external communication, publishing, release, and production change;
- incident reporting and response; and
- exceptions, risk acceptance, and policy review.

## Policy structure

Each policy must include:

- identifier, owner, approver, version, effective date, and status;
- purpose, scope, subjects, and protected interests;
- mandatory rules and definitions;
- roles, responsibilities, and segregation of duties;
- enforcement and required evidence;
- exception and risk-acceptance procedure;
- violation and incident escalation; and
- review cadence and related policies, standards, or workflows.

## Baseline rules already in force

Until fuller policies are approved:

- humans approve consequential decisions;
- agents act only within explicit repository and action scope;
- real applicant data, secrets, and proprietary information must not be committed or used in unapproved prompts, fixtures, logs, or evaluations;
- factory and product repositories remain separate;
- no commit, push, publication, release, or deployment occurs without authorization;
- no orchestration framework is selected by implementation accident; and
- suspected security or privacy incidents are escalated and preserved for review.

## Exceptions

An exception is never implied. It must identify the policy and scope, business need, alternatives considered, risk assessment, compensating controls, accountable risk owner, approver, start and expiration dates, and verification plan. Expired exceptions cease to authorize the deviation.

Policy creation and material policy changes are consequential and require Factory Director approval. Automated enforcement may assist but must produce explainable evidence and a safe escalation path.
