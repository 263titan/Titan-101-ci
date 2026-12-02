# Titan-101 CI Infrastructure

This repository is the public CI policy and documentation home for the Titan ecosystem. It must not receive, check out, build, or publish artifacts from the private `263titan/Titan-101` monorepo.

## Security boundary

- **Private hub — `263titan/Titan-101`:** proprietary source builds, integration tests, hardware tests, security scans, signing, and releases run in workflows owned by the private repository on trusted self-hosted runners labelled `self-hosted` and `titan-hub`.
- **Public spokes — installer, SDK, plugins, docs:** each public repository validates only its own source on GitHub-hosted runners. Public workflows must not receive private-repository tokens, production secrets, signing keys, or private build artifacts.
- **This repository:** contains CI policy and documentation. It is not a runner that checks out private source. No workflow in this repository should accept a private-source checkout request.

## Required controls

1. Use least-privilege workflow permissions. Start with `contents: read`; grant additional permissions only to the job that needs them.
2. Do not use `pull_request_target` to check out or execute untrusted pull-request code with write-capable tokens.
3. Pin third-party GitHub Actions to reviewed full commit SHAs and document the corresponding release tag.
4. Do not interpolate untrusted event fields directly into shell commands. Pass values through environment variables and validate them.
5. Keep deployment, package-signing, and production credentials out of public repositories and public runner environments.
6. Protect private runner groups so only trusted private-repository workflows can schedule jobs on them. Do not expose privileged self-hosted runners to public pull requests.
7. Use concurrency cancellation, bounded timeouts, and artifact retention limits.
8. Upload only intentionally public artifacts. Never upload source archives, debug logs, caches, or intermediate outputs containing proprietary code or credentials.
9. Require review and passing checks before merge; keep dependency and secret scanning enabled on repositories that contain executable code.
10. Rotate any credential suspected of appearing in logs, commits, workflow artifacts, or public repository settings.

## Repository responsibilities

| Repository | CI responsibility |
|---|---|
| `Titan-101` | Private builds, proprietary tests, hardware integration, security gates, releases |
| `titan-installer` | Installer source lint, tests, packaging validation; no production signing secrets on untrusted PRs |
| `titan-sdk` | TypeScript/Python/Rust package builds, tests, API contract checks |
| `titan-plugins` | Manifest/schema validation, plugin contract tests, package integrity checks |
| `titan-docs-portal` | Documentation build, link checking, spelling and accessibility checks |
| `Titan-101-ci` | Shared policy and architecture documentation only |

## Operational status

The workflow directory currently contains no executable workflow YAML. This README is an architecture and security contract, not evidence that CI jobs, runner protections, branch rules, or security scanners are configured. Those controls must be implemented and verified in the owning repositories.

## Incident response

If private source or a secret is exposed to a public runner or artifact:
1. Disable the affected workflow and revoke/rotate exposed credentials immediately.
2. Restrict or remove exposed artifacts and logs where possible.
3. Determine the affected commit, run, runner, and artifact scope.
4. Review audit logs and downstream access.
5. Restore CI only after the trust boundary and permissions have been verified.
