
# Contributing to DevSpec AI

## 1. Purpose

This document defines the shared development standards and
contribution workflow for the DevSpecs-AI organization.

All contributions must prioritize maintainability, security,
quality, traceability and human oversight.

## 2. Development Methodology

DevSpec AI follows Spec-Driven Development (SDD).

Every implementation task must be based on an approved
specification, a defined scope and verifiable acceptance criteria.

The development workflow is:

1. Select an approved task.
2. Verify its Definition of Ready.
3. Review requirements and dependencies.
4. Define the implementation plan.
5. Implement the approved changes.
6. Execute applicable tests.
7. Review code and verification evidence.
8. Open a pull request.
9. Integrate approved changes.
10. Update the project status and documentation.

## 3. Repository Organization

- devspec-ai-backend: Backend services and AI integration.
- devspec-ai-frontend: Web interface and user experience.
- devspec-ai-docs: Specifications and project documentation.
- .github: Shared contribution standards and templates.

Each repository has a clearly defined responsibility.

Shared API contracts must remain consistent across repositories.

## 4. Branching Strategy

The main branch represents the stable integration branch.

Development branches must use descriptive names.

### Branch naming conventions

- feature/dai-t-nnn-short-description
- fix/short-description
- refactor/short-description
- docs/short-description
- test/short-description
- chore/short-description
- spike/short-description

Changes should be implemented in dedicated branches and
integrated through reviewed pull requests.

Direct changes to main should be limited to explicitly approved
repository initialization or administrative operations.

## 5. Commit Conventions

Commit messages follow Conventional Commits.

Format:

    type(scope): short description

Supported types:

- feat: New functionality.
- fix: Bug correction.
- docs: Documentation changes.
- test: Test changes.
- refactor: Code restructuring.
- chore: Maintenance.
- build: Build configuration.
- ci: Continuous integration.
- perf: Performance improvements.
- style: Formatting changes without behavioral impact.
- revert: Reversion of previous changes.

Examples:

    feat(backend): add specification generation
    test(domain): verify requirement identifiers
    docs(api): update REST contract
    fix(frontend): preserve edited specification on failure

Commits should be focused, meaningful and traceable to their
associated issue.

## 6. Code Quality

All code must prioritize:

- Readability and maintainability.
- Clear separation of responsibilities.
- Appropriate abstraction.
- Consistent naming.
- Explicit error handling.
- Minimal unnecessary complexity.
- Avoidance of duplicated logic.

Do not introduce dependencies, design patterns or architectural
changes without a clear justification.

## 7. Testing

Changes must include appropriate verification.

Depending on the affected components, this may include:

- Unit tests.
- Integration tests.
- API contract tests.
- Frontend component tests.
- End-to-end verification.
- Security and regression tests.

Test results must be recorded accurately.

Never mark a test as passed unless it has actually been executed
and its expected result has been verified.

## 8. AI-Assisted Development

AI tools and agents may assist with research, planning,
implementation, testing and documentation.

Their use is subject to the following rules:

- Work within explicitly authorized scope.
- Review applicable specifications before implementation.
- Do not expose credentials or sensitive information.
- Do not introduce unapproved dependencies or features.
- Do not fabricate test results or implementation evidence.
- Review all generated changes.
- Record relevant AI assistance.
- Do not merge or publish changes autonomously.

Human maintainers remain responsible for technical decisions,
validation and approval.

## 9. Security

Contributors must:

- Keep credentials and secrets outside source control.
- Treat external input and AI-generated output as untrusted.
- Avoid exposing sensitive information in logs and issues.
- Apply appropriate validation and error handling.
- Assess security implications before publishing changes.

Security vulnerabilities must be handled according to the
organization's security policy.

## 10. Pull Requests

Pull requests must:

- Reference the corresponding issue.
- Describe the implementation and its impact.
- Document applicable verification results.
- Identify risks and limitations.
- Disclose relevant AI assistance.
- Satisfy the applicable Definition of Done.

Changes must receive human review before integration.

For single-maintainer contributions, the maintainer must perform
and document a self-review where independent review is unavailable.

## 11. Project Management

All project work must remain traceable through GitHub Projects.

Work items should include:

- Applicable requirements.
- Acceptance criteria.
- Dependencies.
- Priority.
- Estimated effort.
- Actual effort when known.
- Implementation evidence.

Work item status must reflect actual progress.

Blocked tasks must include the reason for the blockage
and the next action required.

## 12. Documentation

Relevant documentation must be updated when implementation,
contracts or approved technical decisions change.

Architecture Decision Records should be used for significant
architectural decisions.

Approved specifications must not be modified without recording
and approving the corresponding change.

## 13. Definition of Done

A contribution is considered complete when:

- Acceptance criteria are satisfied.
- Implementation remains within the approved scope.
- Applicable tests have been executed.
- Verification evidence is available.
- Security implications have been assessed.
- Relevant documentation is consistent.
- Human review has been completed.
- The corresponding project status is updated.
