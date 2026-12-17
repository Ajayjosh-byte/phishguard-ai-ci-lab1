# PhishGuard AI: CI/CD Security and Release Policy (v1.0)

**Owner:** Engineering lead | **Applies to:** all workflows in `.github/workflows/`
**Context:** multi-tenant AI service handling reported employee emails (GDPR / NDPA).

## 1. Required rules
1. Workflows run with the minimum permissions each job needs (default `contents: read`).
2. Third-party actions are referenced by full commit SHA, with the version in a comment.
3. Secrets never appear in workflow files, logs, or fork-triggered runs.
4. Data from pull requests, issues, or branches is untrusted and is never run as code or interpolated into shell commands.
5. Cloud deployments use short-lived OIDC credentials, not stored keys.
6. Production deploys require passing tests and approval from a named reviewer.
7. Only one deploy to an environment runs at a time, and deploys are never cancelled mid-run.

## 2. Required checks before merge to `main`
- Unit tests (tenant isolation, prompt-injection guardrails, PII scrubber)
- CodeQL static analysis
- Dependency review
- Secret scanning with push protection

## 3. Blocking thresholds
| Check | Blocks merge | Warns only |
|---|---|---|
| Unit tests | Any failure | n/a |
| Dependency review | High or critical severity | Moderate or low |
| CodeQL | High or critical, or any finding in code that handles untrusted email content | Other findings, triaged weekly |
| Secret scanning | Any detected secret (push protection blocks the push) | n/a |

False positives may be dismissed only with a written reason in the pull request.
Rationale: gates that block on every alert get bypassed, and gates that block too little ship vulnerabilities. Thresholds are weighted toward code that processes untrusted email.

## 4. Approvals
- Production deploys run only from `main`, in the `production` environment, after the verify job passes.
- At least one named reviewer must approve each production deploy. Administrators may not bypass this.
- `.github/` and `server/` changes require review from the owners listed in `CODEOWNERS`.
- Pull requests from forks run with no secrets and a read-only token (`pull_request` only; `pull_request_target` is not used).

## 5. Data handling
- Test and demo data must be synthetic.
- Logs must not contain email content or reporter addresses.
- AI-provider calls in CI are mocked. No production key is available to pull request runs, and the key exists only as a `production` environment secret.

## 6. Leaked-secret runbook
1. Revoke the exposed credential immediately at the provider.
2. Issue a replacement and store it only as an environment secret.
3. Review workflow runs, audit logs, and provider usage for misuse since the exposure.
4. Remove the secret from the repository history and any forks or caches.
5. If personal data may have been exposed, inform the Data Protection Officer to assess notification duties.
6. Record the incident, root cause, and the control that failed or was missing.
