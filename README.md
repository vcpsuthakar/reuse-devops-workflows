# reuse-devops-workflows

Shared reusable CI workflows for Node.js applications (test setup: `npm` and `react`).

| Workflow | Purpose |
| --- | --- |
| `.github/workflows/ci-build.yml` | Pull request check: validate inputs, install, lint, test, build, SonarQube (when `SONAR_TOKEN` and `SONAR_HOST_URL` are set) |
| `.github/workflows/c-release.yml` | Release: validate inputs, build, package, publish a release (a GitHub release stands in for Nexus). `dry-run: true` packages only. The caller must grant `permissions: contents: write` |

Callers reference them with the tag `@v1`. Bad inputs fail with `Invalid input: …` and a failed publish fails with `Publish failed: …`, so an agent can read the log and fix the caller.

`catalog.yml` maps each technology to its reusable workflows: how to detect it and where each parameter value comes from. The `ci-onboarding` agent reads it at the same tag. To support a new technology, add its workflows and one catalog entry; the agent needs no change.

This repository must allow access from other repositories: **Settings → Actions → General → Access**.
