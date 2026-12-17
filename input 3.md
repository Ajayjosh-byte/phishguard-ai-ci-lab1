# PhishGuard AI: CI/CD Security and Release Policy (v0.1, draft)

**Owner:** Engineering lead | **Applies to:** all workflows in `.github/workflows/`
**Context:** multi-tenant AI service handling reported employee emails (GDPR / NDPA).

## 1. Required rules
1. Workflows run with the minimum permissions each job needs.
2. Third-party actions must be immutable references.
3. Secrets never appear in workflow files, logs, or fork-triggered runs.
4. Data from pull requests, issues, or branches is untrusted and must not be run as code or interpolated into shell commands.
5. Cloud deployments must not rely on long-lived stored credentials.
6. Production deploys require tests to pass and approval from a named reviewer.
7. Only one deploy to an environment may run at a time.

## 2. Required checks before merge to `main`
- Unit tests (tenant isolation, prompt-injection guardrails, PII scrubber)
- Static code analysis
- Dependency vulnerability review
- Secret scanning

## 3. Blocking thresholds
**TBD.** Define which findings block a merge and which only warn.

## 4. Approvals
**TBD.** Define who approves production deploys and branch rules.

## 5. Data handling
- Test and demo data must be synthetic.
- Logs must not contain email content or reporter addresses.
- AI-provider calls in CI must not use production keys.

## 6. Incident response
**TBD.** Add a short runbook for a leaked secret.
