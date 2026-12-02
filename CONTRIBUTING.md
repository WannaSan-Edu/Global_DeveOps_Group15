# Contributing Guidelines

## Population Reporting System – Group 15

Thank you for your interest in contributing to the Group 15 Population Reporting System.

This document explains the development workflow, coding standards, testing requirements, and contribution procedures that all team members should follow.

Our goal is to maintain readable, reliable, testable, and maintainable software through effective collaboration and DevOps practices.

---

## 1. Development Prerequisites

Before contributing, ensure that the following tools are installed:

- Java Development Kit (JDK 25)
- Apache Maven
- Git
- Docker
- Docker Compose
- IntelliJ IDEA or another compatible Java IDE

Ensure that the project dependencies and database configuration are available before running the application.

---

## 2. Branching Strategy

The project uses Git feature branches to support collaborative development.

- Use `develop` as the integration branch.
- Create a separate feature branch for new features or improvements.
- Use descriptive branch names.
- Do not commit directly to the `master` branch.
- Keep feature branches focused on specific tasks.
- Synchronise branches with the latest relevant changes before integration.

### Branch Naming Convention

Use the following naming patterns:

| Branch Type | Naming Example |
|---|---|
| Feature | `feature/add-city-report` |
| Bug Fix | `bugfix/database-connection` |
| Documentation | `feature/documentation/readme` |
| Testing | `feature/integration-tests` |

---

## 3. Commit Guidelines

All commits should clearly describe the changes made.

### Commit Standards

- Write clear and meaningful commit messages.
- Keep commits focused on specific changes.
- Avoid committing unnecessary generated files.
- Never commit passwords, database credentials, API keys, or access tokens.
- Review staged changes before committing.

### Recommended Commit Message Format

Use conventional commit prefixes where appropriate:

```text
feat: add population reporting functionality
fix: resolve database connection issue
docs: update project documentation
test: add integration tests
refactor: improve database connection handling
```

---

## 4. Coding Standards

All contributors should follow the existing Java coding conventions.

- Use meaningful class, method, and variable names.
- Follow consistent Java naming conventions.
- Keep methods focused on specific responsibilities.
- Avoid unnecessary code duplication.
- Include comments where necessary.
- Handle expected exceptions appropriately.
- Keep code readable, reusable, and maintainable.
- Avoid introducing unnecessary changes to existing application architecture.

---

## 5. Testing Requirements

Testing is essential for maintaining application quality.

Contributors should perform appropriate tests before submitting changes.

### 5.1 Unit Testing

- Write JUnit unit tests for application methods.
- Test normal and invalid input values.
- Verify expected return values.
- Test relevant error-handling behaviour.

Run unit tests using:

```bash
mvn -Dtest=com.napier.sem.UnitTest test
```

### 5.2 Integration Testing

- Verify interactions between application components and the MySQL database.
- Test relevant database-dependent functionality.
- Check database connectivity and configuration.
- Investigate failed integration tests before submitting changes.

Run integration tests using:

```bash
mvn -Dtest=com.napier.sem.AppIntegrationTest test
```

### 5.3 Code Coverage

- Review the JaCoCo code coverage report where configured.
- Identify important untested application methods.
- Improve test coverage where appropriate.
- Do not report unverified coverage results.

### 5.4 Build Verification

Before submitting changes, run:

```bash
mvn clean package
```

Check that the application builds successfully.

---

## 6. Pull Request Process

All contributions should follow the team's agreed Pull Request workflow.

1. Create a feature branch from `develop`.
2. Implement the assigned changes.
3. Run relevant unit and integration tests.
4. Review your changes before committing.
5. Commit and push your changes.
6. Create a Pull Request targeting `develop`.
7. Provide a clear description of the changes.
8. Link related GitHub Issues where appropriate.
9. Ensure required GitHub Actions checks pass.
10. Request a review from another team member.
11. Address review comments and resolve merge conflicts.
12. Merge only after the required approvals and checks are completed.

### Pull Request Review Checklist

- Changes meet the relevant requirements.
- Code follows the agreed coding standards.
- Relevant tests have been performed.
- No sensitive credentials are included.
- Documentation has been updated where necessary.
- No unrelated changes are included.

---

## 7. Bug Reporting

All software defects should be reported using the repository's Bug Report issue template.

A useful bug report should include:

- A clear bug title.
- A detailed description of the problem.
- The affected component or user story.
- Steps to reproduce the issue.
- Expected behaviour.
- Actual behaviour.
- Relevant screenshots or error logs.
- The current bug status.

### Bug Fixing Process

1. Create or identify the relevant bug issue.
2. Investigate the reported problem.
3. Create an appropriate bug-fix branch.
4. Implement the correction.
5. Perform relevant tests.
6. Submit a Pull Request.
7. Review and verify the correction.
8. Close the issue when the fix has been successfully integrated and verified.

---

## 8. Code Review Standards

Code reviews help maintain software quality and consistency.

Reviewers should check:

- Correctness of the implementation.
- Code readability and maintainability.
- Appropriate error handling.
- Database interaction and security.
- Test quality and relevant coverage.
- Compliance with project requirements.

Review feedback should be constructive, respectful, and focused on improving the implementation.

---

## 9. Definition of Done

A contribution should be considered complete when the applicable conditions below are satisfied:

- [ ] Required functionality has been implemented.
- [ ] Relevant acceptance criteria have been met.
- [ ] Code follows the agreed coding standards.
- [ ] Relevant unit tests have passed.
- [ ] Relevant integration tests have been completed.
- [ ] Known defects have been reported.
- [ ] Documentation has been updated where necessary.
- [ ] Pull Request review requirements have been satisfied.
- [ ] Required GitHub Actions checks have passed.
- [ ] Changes have been integrated into the agreed branch.

---

## 10. Team Collaboration

All contributors are expected to:

- Communicate project progress regularly.
- Participate in agreed team meetings.
- Inform teammates about blockers and technical issues.
- Review Pull Requests constructively.
- Share technical knowledge and relevant information.
- Keep documentation up to date.
- Respect the responsibilities and contributions of other members.
- Follow the project's Code of Conduct.

---

## 11. Security and Academic Integrity

Contributors must:

- Never commit passwords, database credentials, or access tokens.
- Use GitHub Secrets for sensitive CI/CD information.
- Avoid exposing sensitive information in logs and bug reports.
- Follow the repository's Security Policy.
- Verify AI-assisted code and documentation before submission.
- Follow university academic integrity and assessment requirements.
- Never fabricate testing results or project evidence.

---

## 12. Documentation and Evidence

Contributors should maintain accurate project documentation.

Where applicable:

- Update README documentation.
- Maintain relevant user story documentation.
- Provide genuine application screenshots.
- Keep testing evidence accurate.
- Update configuration instructions when necessary.
- Ensure repository links and references work correctly.

---

## 13. Continuous Improvement

Group 15 encourages continuous improvement through regular team discussions and Sprint Retrospectives.

Contributors should identify:

- Development problems.
- Testing improvements.
- Documentation improvements.
- Collaboration challenges.
- Opportunities to improve software quality.

Agreed improvements should be communicated and followed up by the team.

---

## Final Note

By contributing to the Group 15 Population Reporting System, all members are expected to follow these guidelines and support the team's shared objectives.

Thank you for contributing to Group 15!
