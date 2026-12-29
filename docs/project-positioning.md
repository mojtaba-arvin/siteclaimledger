# SiteClaimLedger — Product Positioning and Readiness

## Product identity

- **Proposed name:** SiteClaimLedger
- **Repository:** `mojtaba-arvin/siteclaimledger`
- **Name status:** Provisional; trademark and commercial clearance have not been established.
- **Product status:** Candidate; product implementation is deferred.
- **Repository status:** Public engineering foundation and product documentation; no customer project or production integration is connected.

## Product concept

SiteClaimLedger is a proposed construction decision-record workspace for preserving project decisions as traceable evidence. The candidate scope includes meetings, approvals, rationale, drawing revisions, scope changes, accountable owners, and schedule/cost impacts.

The intended value is better completeness, provenance, and traceability of project records. The product does not guarantee fewer disputes, determine legal liability, or establish that a record is legally admissible.

## Intended users and workflow

Potential users include construction owners, contractors, designers, and project managers who need to preserve the rationale and authorization history behind project decisions and changes. These are candidate user groups, not validated customers or confirmed workflows.

The first buyer, accountable product owner, project type, jurisdiction, and validated end-to-end workflow remain undecided. Do not present these as established facts.

## Current implementation state

This repository is a prepared engineering foundation and documentation record only. It has no connected customer project, contract corpus, document rights, validated workflow, or production integration.

It currently does not:
- manage construction contracts or project execution;
- approve scope changes, variations, payments, or claims;
- certify, notarize, or determine the legal admissibility of evidence;
- interpret contracts, determine liability, or provide legal advice;
- adjudicate disputes or guarantee dispute reduction;
- establish trusted timestamps, tamper-proof records, or evidentiary sufficiency unless a separately specified and validated implementation is delivered.

## Product boundary

The proposed system records and links decision evidence; it does not take authority away from the parties responsible for construction decisions. Approval authority, contract interpretation, legal conclusions, claims decisions, and execution remain with the relevant human parties and their authorized processes.

Any future workflow must distinguish an immutable historical record from a later correction or superseding decision. It must preserve provenance and revision relationships rather than silently rewriting prior evidence.

## Readiness gates

Product implementation remains **DEFER** until all material prerequisites are evidenced:

1. **Ownership and workflow validation:** name an accountable owner and validate distinct workflows for construction owners, contractors, designers, and project managers using direct evidence.
2. **Domain model and authority:** define the project/contract model, record ownership, approval authority, and lifecycle for meetings, decisions, drawings, scope changes, and claims evidence.
3. **Legal and jurisdictional boundaries:** assess applicable requirements for electronic records and signatures, retention, admissibility, contract interpretation, and jurisdiction-specific obligations. Do not infer legal sufficiency from technical controls.
4. **Data rights and privacy:** establish rights to contracts, drawings, correspondence, site photos, and personal information; define privacy, access controls, tenant isolation, retention/deletion, export, and audit.
5. **Provenance and integrity:** specify trusted timestamp requirements, source attribution, revision links, correction history, integrity controls, and tamper-evidence expectations.
6. **Human accountability:** require explicit human approval and responsibility. Automated legal conclusions, claims adjudication, and autonomous approval are out of scope.
7. **Verification:** obtain permissioned representative project fixtures; define traceability, access/security, failure-case, reproducibility, and acceptance tests; and obtain independent user validation.
8. **Portfolio boundary and distribution:** demonstrate non-overlap with document, knowledge, workflow, and governance capabilities, and approve a distinct distribution, support, and maintenance strategy.
9. **Naming:** complete trademark, domain, package, and commercial clearance before presenting the provisional name as a final brand.

## Deferred decisions

The following must not be silently decided by scaffolding or documentation:

- accountable owner, primary buyer, and validated first workflow;
- target project types, jurisdictions, contract structures, and user roles;
- canonical project, decision, approval, drawing-revision, change, and claim-evidence entities;
- record ownership, approval authority, correction, supersession, and retention rules;
- legal assessment, electronic-signature requirements, admissibility, and jurisdictional obligations;
- document rights, privacy classification, tenant isolation, access, export, and deletion;
- provenance, timestamp trust, integrity and tamper-evidence requirements;
- integration boundaries, deployment model, support commitments, and final product name.

## GitHub About metadata proposal

**Description:** Construction decision ledger that records meetings, approvals, rationale, drawing revisions, scope changes, accountable owners, and schedule/cost impacts as traceable evidence to reduce project disputes.

**Suggested topics:** `construction-management`, `construction-documentation`, `decision-records`, `change-management`, `project-governance`, `evidence-management`, `construction-projects`.

These are discovery suggestions, not evidence of implemented functionality, customer adoption, or measurable dispute reduction.

## Decision boundary

The 2026-12-25 authorization covers creation and documentation of this repository. It does not authorize product implementation, customer-data processing, legal conclusions, contract interpretation, claims adjudication, deployment, or release. A separate evidence-backed readiness decision is required before those activities begin.
