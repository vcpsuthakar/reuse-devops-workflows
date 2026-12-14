# reuse-devops-workflows

Shared reusable CI workflows for Node.js applications (test setup: `npm` and `react`).

| Workflow | Purpose |
| --- | --- |
| `.github/workflows/ci-build.yml` | Pull request check: validate inputs, install, lint, test, build, SonarQube (when `SONAR_TOKEN` and `SONAR_HOST_URL` are set) |
| `.github/workflows/c-release.yml` | Release: validate inputs, build, package, publish a release (a GitHub release stands in for Nexus). `dry-run: true` packages only. The caller must grant `permissions: contents: write` |

Callers reference them with the tag `@v1`. Bad inputs fail with `Invalid input: …` and a failed publish fails with `Publish failed: …`, so an agent can read the log and fix the caller.

This repository must allow access from other repositories: **Settings → Actions → General → Access**.
