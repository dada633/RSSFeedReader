<!--
Sync Impact Report
- Version change: 0.0.0 -> 1.0.0
- Modified principles:
  - Principle 1 -> I. Secure-by-Default Implementation
  - Principle 2 -> II. Maintainable Separation of Concerns
  - Principle 3 -> III. Testable and Verified Behavior
  - Principle 4 -> IV. Code Quality and Explicit Contracts
  - Principle 5 -> V. MVP-First Incremental Delivery
- Added sections:
  - Security and Reliability Constraints
  - Development Workflow and Quality Gates
- Removed sections: None
- Deferred items:
  - RATIFICATION_DATE remains TODO because the original adoption date is unknown.
-->

# RSS Feed Reader Constitution

## Core Principles

### I. Secure-by-Default Implementation

The application MUST NOT expose secrets, credentials, or sensitive user data in source
code, logs, configuration samples, or client-side bundles. Configuration MUST be sourced
from environment-specific settings, and secrets MUST be supplied through the hosting
environment or a secret manager.

The backend MUST validate and constrain inputs at API boundaries. When feed fetching is
introduced, outbound HTTP requests MUST apply timeouts, reject unsafe redirect or scheme
behavior, and prevent server-side request forgery by enforcing an allowlist or equivalent
network controls. Feed content rendered in the UI MUST be encoded or sanitized before
display. Security controls MUST be added with the feature that introduces the relevant
risk; they MUST NOT be deferred solely because the MVP is minimal.

### II. Maintainable Separation of Concerns

The backend MUST own subscription data operations and API contracts, while the frontend
MUST own user interaction and presentation. Shared models and service abstractions MUST
be introduced only when they remove duplication or clarify a boundary; unnecessary
abstraction MUST NOT be added.

Production code MUST be organized by responsibility, use clear C# naming, and keep
classes and methods focused on one job. Public API behavior and configuration contracts
MUST be documented in code or project documentation. Changes MUST preserve the
ASP.NET Core and Blazor WebAssembly architecture and avoid rewrites when incremental
enhancements can be made safely.

### III. Testable and Verified Behavior

Every behavior change MUST include focused automated tests where the behavior can be
automatically verified. The MVP subscription flow MUST be covered by tests for adding a
subscription and returning the updated list. API contracts, configuration, and
cross-service communication MUST be verified through integration tests when they are
introduced.

The project MUST run relevant tests and builds before completion. A change MUST NOT be
considered complete when tests are skipped without a documented reason, or when a build,
test, or routing verification fails. Known-good feed tests MUST be used only for the
Extended-MVP feed-fetching feature.

### IV. Code Quality and Explicit Contracts

Code MUST be readable, formatted consistently, and free of compiler warnings introduced
by the change. Error handling MUST be explicit: failures MUST be surfaced to the caller
or user with actionable context, and broad exception catches or silent fallbacks MUST
NOT be used.

API endpoints, configuration keys, and UI state transitions MUST have explicit contracts.
Dependencies MUST be injected through established .NET patterns, and configuration MUST
come from `appsettings.json` or environment-specific providers rather than hard-coded
environment values. Logging MUST exclude secrets and personal data and MUST provide enough
context to diagnose failures without exposing sensitive content.

### V. MVP-First Incremental Delivery

The MVP MUST remain limited to adding and displaying subscriptions in memory. Feed
fetching, parsing, persistence, removal, background polling, and other post-MVP features
MUST NOT be added unless the scope is explicitly amended.

Each extension MUST be delivered as a small, independently testable increment that
preserves existing behavior. Complexity MUST be justified by a concrete user need,
and the simplest design that satisfies the accepted scope MUST be preferred. The
architecture MUST support future persistence, feed operations, and background processing
without requiring a complete rewrite.

## Security and Reliability Constraints

- The application MUST use HTTPS for deployed endpoints and MUST keep local development
  HTTP configuration limited to localhost.
- CORS MUST allow only the configured frontend origin(s). Wildcard origins MUST NOT be
  used with credentialed requests.
- API inputs MUST be bounded and validated at the boundary. URL validation MUST become
  mandatory when feed fetching is added; the MVP's in-memory URL acceptance is an explicit
  temporary scope decision, not a permanent exemption.
- Dependencies MUST be pinned to supported versions, and known vulnerable dependencies
  MUST be upgraded or replaced before release.
- Operational errors MUST be handled without exposing stack traces, secrets, or internal
  infrastructure details to users.
- Backend and frontend configuration MUST remain synchronized, including API base URLs,
  frontend origins, and local ports.

## Development Workflow and Quality Gates

- Feature work MUST begin from an approved scope and MUST identify the MVP or Extended-MVP
  phase it belongs to.
- Changes MUST be reviewed for security, maintainability, test coverage, configuration
  correctness, and compatibility with the stated scope.
- A pull request or change MUST pass formatting, build, and relevant test checks before
  merge. Any skipped check MUST state the reason and the remaining risk.
- The Blazor template demo pages MUST be removed and routing MUST be verified before MVP
  UI feature work begins.
- Backend startup, frontend startup, API configuration, CORS, and browser console behavior
  MUST be verified together during local integration checks.
- Refactors MUST preserve behavior and MUST be accompanied by tests or an equivalent
  verification when test coverage is not feasible.

## Governance

This constitution defines the non-negotiable project principles and supersedes conflicting
development practices. Amendments MUST be documented with a rationale, a version bump,
and any required migration or rollout plan. A MAJOR version change is required for
backward-incompatible governance or principle redefinitions; a MINOR change is required
for new principles or materially expanded guidance; and a PATCH change is required for
clarifications or non-semantic refinements.

All pull requests and reviews MUST verify compliance with the applicable principles and
quality gates. Violations MUST be resolved or explicitly justified with the accepted risk
and a follow-up action. The constitution MUST be reviewed whenever project scope,
technology, security requirements, or delivery phases materially change.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): original adoption date unknown | **Last Amended**: 2026-12-21
