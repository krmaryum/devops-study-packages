# GitHub Actions Fundamentals — Study Notes

## 1. What is GitHub Actions?

GitHub Actions is GitHub's automation platform. It can react to repository events and run commands for continuous integration (CI), delivery, releases, security checks, issue automation, scheduled maintenance, and many other tasks.

A typical lifecycle is:

`Event → Workflow → Job → Step → Result / Artifact / Deployment`

- **Event:** something happens, such as a push or pull request.
- **Workflow:** a YAML automation definition stored in the repository.
- **Job:** a group of steps executed on one runner.
- **Step:** a shell command or reusable action.
- **Runner:** the machine that performs the job.

## 2. Workflow files and essential syntax

Workflow files use YAML and live in `.github/workflows/`. The file extension can be `.yml` or `.yaml`.

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - name: Check out source
        uses: actions/checkout@<FULL-COMMIT-SHA>
      - name: Run tests
        run: ./scripts/test.sh
```

For a real repository, replace `<FULL-COMMIT-SHA>` with a reviewed commit SHA for the approved action version. Pinning a third-party action to a full SHA protects against a moved or compromised tag.

Important top-level keys:

- `name`: friendly workflow name.
- `on`: events that start the workflow.
- `permissions`: access granted to `GITHUB_TOKEN`.
- `env`: variables shared at workflow, job, or step scope.
- `defaults`: common shell or working-directory defaults.
- `concurrency`: prevents or cancels overlapping runs.
- `jobs`: work performed by the workflow.

## 3. Common triggers

- `push`: branch or tag updates.
- `pull_request`: activity on a pull request; suitable for testing untrusted contributions with restricted permissions.
- `workflow_dispatch`: manual run, optionally with inputs.
- `schedule`: cron-based automation; schedules use UTC and may be delayed during high load.
- `workflow_call`: makes a workflow reusable by another workflow.
- `release`: release-related activity.
- `workflow_run`: runs after another workflow changes state.

Use branch, tag, path, and activity filters so workflows run only when useful.

### `pull_request_target` warning

`pull_request_target` runs in the context of the base repository and can have access to secrets or write permissions. Do not check out and execute untrusted pull-request code in such a privileged job. Use `pull_request` for normal testing, and separate any privileged follow-up work.

## 4. Jobs, steps, actions, and shell commands

Each job normally runs independently on a fresh runner.

- `runs-on`: selects a runner label, such as `ubuntu-latest` or a self-hosted label.
- `steps`: ordered tasks inside the job.
- `run`: executes shell commands.
- `uses`: invokes a reusable action.
- `needs`: creates dependencies between jobs and passes outputs downstream.
- `if`: conditionally runs a job or step.
- `timeout-minutes`: prevents a hung job from consuming resources indefinitely.
- `continue-on-error`: permits a selected failure; use sparingly so important failures remain visible.

Steps in one job share the job workspace, but different jobs do not automatically share files. Use artifacts, outputs, or an external service when another job needs data.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  package:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: ./scripts/build.sh
```

## 5. GitHub-hosted and self-hosted runners

### GitHub-hosted runners

GitHub supplies and maintains the virtual machine. They are convenient, generally clean for each job, and available with common tools preinstalled. The installed software image changes over time, so pin tool versions when reproducibility matters.

### Self-hosted runners

Your organization maintains the machine, operating system, network, updates, tools, isolation, and scaling. They are useful for special hardware, private networks, custom images, or compliance requirements.

Security rules for self-hosted runners:

- Do not run untrusted fork code on a privileged persistent runner.
- Prefer ephemeral, disposable runners for autoscaling and isolation.
- Scope runner groups and labels to approved repositories or organizations.
- Remove credentials and state after every job.
- Restrict network access and monitor runner activity.

## 6. Contexts, variables, secrets, and expressions

Expressions use `${{ ... }}`. Common contexts include:

- `github`: event and repository information.
- `env`: environment variables defined in the workflow.
- `vars`: configuration variables defined for an organization, repository, or environment.
- `secrets`: encrypted secret values available to the job.
- `runner`: information about the runner.
- `job`: current job status and container information.
- `steps`: results and outputs from steps with an `id`.
- `needs`: results and outputs of required jobs.
- `matrix`: current matrix combination.
- `inputs`: manual or reusable-workflow inputs.

Use variables for non-sensitive configuration and secrets for sensitive values. Secrets are masked on a best-effort basis, but you must not print, transform, or place them in artifacts. Treat event fields and user-controlled inputs as untrusted data; pass values through environment variables instead of inserting them directly into generated shell code.

Useful condition functions include `success()`, `failure()`, `always()`, and `cancelled()`.

## 7. `GITHUB_TOKEN` and least privilege

GitHub creates a unique `GITHUB_TOKEN` for each job. It is limited to the repository, expires when the job ends, and is available through `secrets.GITHUB_TOKEN` or `github.token`.

Always declare the minimum required permissions:

```yaml
permissions:
  contents: read

jobs:
  release:
    permissions:
      contents: write
    # only this job receives write access
```

Examples of permission scopes include `contents`, `pull-requests`, `issues`, `packages`, `actions`, `checks`, and `id-token`. An action can access the job token even when you do not explicitly pass it, so only use trusted actions and keep permissions narrow.

## 8. OIDC for cloud authentication

OpenID Connect (OIDC) lets a workflow request a short-lived identity token and exchange it with a cloud provider. This avoids storing long-lived cloud credentials as GitHub secrets.

```yaml
permissions:
  contents: read
  id-token: write
```

`id-token: write` only permits requesting an OIDC token; the cloud provider's trust policy decides what that identity may do. Restrict the trust policy by repository, branch, tag, environment, workflow, or other supported claims, and grant least-privilege cloud roles.

## 9. Matrix jobs and parallelism

A matrix generates job variations from combinations of values:

```yaml
strategy:
  fail-fast: false
  max-parallel: 4
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [20, 22]
runs-on: ${{ matrix.os }}
```

- `include`: adds values or special combinations.
- `exclude`: removes unwanted combinations.
- `fail-fast`: cancels other matrix jobs after a non-experimental failure.
- `max-parallel`: limits simultaneous matrix jobs.

Use matrices for meaningful compatibility coverage, not every possible combination.

## 10. Outputs and environment files

A step writes an output to the path in `$GITHUB_OUTPUT`. A job can expose that value to dependent jobs.

```yaml
- id: version
  run: echo "value=1.4.0" >> "$GITHUB_OUTPUT"

outputs:
  app_version: ${{ steps.version.outputs.value }}
```

Other environment files include `$GITHUB_ENV` for later-step environment variables, `$GITHUB_PATH` for executable search paths, and `$GITHUB_STEP_SUMMARY` for Markdown shown in the run summary. Never place secrets in outputs or summaries.

## 11. Artifacts and caches

### Artifacts

Artifacts store outputs from a run, such as binaries, packages, coverage, screenshots, test reports, and logs. They can transfer files between jobs or preserve evidence after a run. Set an appropriate retention period and do not upload secrets.

### Caches

Caches speed up future runs by reusing rebuildable data such as downloaded dependencies. A cache key determines reuse. Do not treat a cache as an authoritative release artifact, and do not cache credentials.

Easy memory rule:

`Artifact = result or evidence`  
`Cache = performance optimization`

## 12. Containers and services

- A **job container** runs all job steps inside a selected container image.
- A **container action** packages an action with its runtime.
- A **service container** provides a dependency such as PostgreSQL or Redis during a job.

Pin container images by immutable digest for high-assurance builds. Add health checks and use unique test credentials.

## 13. Environments and deployments

GitHub environments represent targets such as `development`, `staging`, and `production`. They can provide:

- deployment history;
- environment-scoped secrets and variables;
- required reviewers;
- wait timers;
- branch or tag deployment rules.

A deployment job declares an environment:

```yaml
environment:
  name: production
  url: https://example.com
```

Approvals should authorize a specific reviewed artifact and target. Verify the deployed version, health checks, logs, metrics, and rollback readiness after deployment.

## 14. Concurrency

Concurrency groups prevent unsafe overlap, such as two production deployments at the same time.

```yaml
concurrency:
  group: production
  cancel-in-progress: false
```

For CI on new commits, cancellation can save time. For deployments or migrations, cancellation may be dangerous; choose the behavior deliberately.

## 15. Reusable workflows and composite actions

### Reusable workflow

A reusable workflow is a complete workflow called at the job level with `uses`. It must declare `on: workflow_call` and can define typed inputs, secrets, and outputs. Use it to standardize multi-job CI or deployment logic across repositories.

### Composite action

A composite action combines multiple steps into one reusable action. Use it for a focused sequence that runs inside a caller's job.

Rule of thumb:

- Reuse **jobs or pipelines** with a reusable workflow.
- Reuse **steps** with a composite action.

Control which workflows and secrets may be called. Pin reusable workflow references when strong immutability is required.

## 16. Security checklist

- Start with `permissions: contents: read` or even `permissions: {}` and add only required scopes.
- Pin third-party actions to reviewed full-length commit SHAs; dependency bots can help propose updates.
- Restrict which actions and reusable workflows are allowed in the organization.
- Protect `.github/workflows/` with reviews, CODEOWNERS, and branch protection/rulesets.
- Prefer OIDC and short-lived credentials over stored cloud keys.
- Scope secrets to the smallest repository or environment; rotate and audit them.
- Never interpolate untrusted input directly into shell scripts.
- Separate untrusted pull-request validation from privileged release jobs.
- Avoid privileged persistent self-hosted runners for public or forked contributions.
- Validate artifacts, pin dependencies, generate provenance where appropriate, and verify what reaches production.

## 17. Troubleshooting workflow failures

1. Find the first failing job and step; later errors may be consequences.
2. Read the command, exit code, timestamps, and nearby log lines.
3. Confirm the trigger, branch/path filters, permissions, and required secrets.
4. Check the selected runner, shell, working directory, file paths, and executable permissions.
5. Verify action versions, tool versions, cache keys, artifact names, and job dependencies.
6. Re-run only failed jobs when the cause may be transient.
7. Add focused diagnostic output without exposing secrets.
8. Reproduce the exact command locally or in the same container when possible.

Helpful GitHub CLI commands:

```bash
gh run list
gh run view RUN_ID --log-failed
gh run rerun RUN_ID --failed
gh workflow run ci.yml
gh run download RUN_ID
```

## 18. Practical lab: a small CI workflow

Create this structure:

```text
demo-actions/
├── .github/workflows/ci.yml
├── app.sh
└── tests/test_app.sh
```

`app.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
printf 'hello actions\n'
```

`tests/test_app.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
actual="$(bash app.sh)"
test "$actual" = "hello actions"
```

`.github/workflows/ci.yml`:

```yaml
name: Shell CI

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - name: Check out repository
        uses: actions/checkout@<FULL-COMMIT-SHA>
      - name: Run tests
        run: bash tests/test_app.sh
```

Replace the placeholder with the reviewed full SHA for the current approved `actions/checkout` release. Push a branch, open a pull request, inspect the run, deliberately break the expected string, and use the first failed step to diagnose the result.

## 19. Interview quick review

- Workflow files live in `.github/workflows/`.
- `on` defines triggers; `jobs` defines units of work.
- Jobs run on runners; steps use `run` or `uses`.
- `needs` creates job dependencies; matrices generate variations.
- Artifacts preserve outputs; caches accelerate rebuildable work.
- `GITHUB_TOKEN` is job-scoped and should receive explicit least privilege.
- OIDC provides short-lived federation to cloud providers.
- Environments protect deployments with scoped secrets and rules.
- Reusable workflows share jobs; composite actions share steps.
- Full commit SHA pinning, protected workflow files, and runner isolation reduce supply-chain risk.

## Official references

- [GitHub Actions reference](https://docs.github.com/en/actions/reference/workflows-and-actions)
- [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
- [Self-hosted runners](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)
- [`GITHUB_TOKEN`](https://docs.github.com/en/actions/concepts/security/github_token)
- [OIDC security reference](https://docs.github.com/en/actions/reference/security/oidc)
- [Workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)
- [Reusable workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations)

