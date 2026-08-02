# CI/CD Fundamentals — Study Notes

## Learning objectives

After completing this module, you should be able to:

- explain Continuous Integration, Continuous Delivery, and Continuous Deployment;
- identify pipelines, stages, jobs, steps, runners/agents, triggers, artifacts, and environments;
- design a basic build-test-package-deploy workflow;
- distinguish artifacts from dependency caches;
- explain approvals, gates, rollback, and deployment strategies;
- apply secure credential and software-supply-chain practices;
- troubleshoot pipeline failures systematically;
- interpret common delivery and reliability metrics.

## 1. What is CI/CD?

CI/CD is a set of practices and automated workflows used to integrate code changes, validate them, package software, and deliver it safely to environments.

```text
Developer commit → Version control → Pipeline → Build → Test
→ Security checks → Package → Deploy → Verify → Observe
```

CI/CD is not merely a tool. It combines:

- version-control practices;
- automated validation;
- reproducible builds;
- artifact management;
- environment and deployment controls;
- feedback, monitoring, and continuous improvement.

## 2. Continuous Integration

Continuous Integration (CI) means developers integrate small changes frequently into a shared repository and automated checks validate each change.

Typical CI activities:

- checkout source code;
- install or restore dependencies;
- format and lint;
- compile or build;
- run unit and integration tests;
- perform static analysis and security scans;
- produce reports and a versioned artifact.

Goals:

- detect defects early;
- shorten feedback time;
- reduce large, difficult merges;
- keep the main branch releasable;
- make builds repeatable.

## 3. Continuous Delivery and Continuous Deployment

| Practice | Meaning |
|---|---|
| Continuous Integration | Every change is integrated and automatically validated |
| Continuous Delivery | Validated software is kept deployable; production release requires a deliberate decision or approval |
| Continuous Deployment | Every change that passes the required pipeline automatically goes to production |

Both delivery models require strong testing, observability, rollback, access controls, and operational readiness. Continuous Deployment is not appropriate merely because a platform can automate it.

## 4. Pipeline building blocks

| Component | Purpose |
|---|---|
| Pipeline/workflow | Complete automated delivery process |
| Trigger | Event or schedule that starts a pipeline |
| Stage | Logical phase such as build, test, or deploy |
| Job | Unit of work executed by a runner/agent |
| Step/task | Individual command or reusable action inside a job |
| Runner/agent/executor | Compute environment that executes a job |
| Workspace | Job's checked-out files and temporary working data |
| Artifact | Versioned output passed or published for later use |
| Cache | Reusable dependency/build data used to speed later jobs |
| Environment | Deployment target such as development, staging, or production |
| Gate | Condition that must pass before progression |
| Secret/credential | Protected authentication material needed by selected jobs |

Different platforms use slightly different names, but the concepts are similar.

## 5. Pipeline as Code

Pipeline as Code stores workflow configuration in the repository.

Common examples:

```text
.github/workflows/ci.yml   GitHub Actions
.gitlab-ci.yml             GitLab CI/CD
Jenkinsfile                Jenkins Pipeline
azure-pipelines.yml        Azure Pipelines
```

Benefits:

- versioning and review with application code;
- reproducibility;
- audit history;
- easier branch testing;
- reusable templates;
- controlled change through pull requests.

Pipeline code is privileged code. Review it carefully because it can access source, tokens, artifacts, networks, and deployment targets.

## 6. Triggers

Pipelines can start from:

- push to a branch;
- pull/merge request;
- tag or release;
- schedule;
- manual dispatch;
- API or webhook;
- completion of another pipeline;
- environment or deployment event.

Good trigger design avoids duplicate work and prevents untrusted changes from receiving privileged credentials.

Example policy:

```text
Pull request → lint + unit test + security checks
Main push    → build + test + publish immutable artifact
Release tag  → deploy approved artifact
Manual gate  → production promotion
```

## 7. Stages, jobs, steps, and dependencies

A stage groups related work. Jobs in a stage can often run in parallel. Dependencies determine when jobs can start and which outputs they need.

```text
VALIDATE
├── format
├── lint
└── static analysis

TEST
├── unit tests
└── integration tests

PACKAGE
└── build immutable artifact

DEPLOY
├── staging
└── production after gate
```

Design jobs to be:

- small enough to troubleshoot;
- independent where possible;
- deterministic and idempotent when practical;
- explicit about inputs, outputs, permissions, and timeouts;
- fail-fast for essential checks.

## 8. Runners and agents

A runner/agent provides CPU, memory, operating system, tools, network access, and a workspace for a job.

Types:

- hosted/managed runner — created and maintained by the platform;
- self-hosted runner — installed and operated by your organization;
- ephemeral runner — created for one job and then destroyed;
- containerized executor — job runs inside an image.

Self-hosted runners can reach private systems but increase security and maintenance responsibility. Untrusted pull-request code must not run on a privileged persistent runner with production network access or secrets.

Prefer isolated, patched, ephemeral execution when possible.

## 9. Build once, promote the same artifact

A reliable pipeline builds one immutable artifact and promotes that same artifact through environments.

```text
Source commit SHA
      ↓
Build once
      ↓
Artifact: app:1.4.2 + digest
      ↓
Test → staging → production
```

Avoid rebuilding separately for production because a second build may contain different dependencies, timestamps, or inputs.

Useful artifact metadata:

- source commit SHA;
- semantic version or build number;
- cryptographic digest;
- build timestamp;
- dependency/SBOM information;
- test and scan results;
- provenance or attestation.

## 10. Artifacts versus caches

| Artifact | Cache |
|---|---|
| Output of a job/build | Performance optimization |
| Passed to later jobs or published | Reused across jobs/pipelines when key matches |
| Examples: binaries, packages, images, reports | Examples: downloaded dependencies, compiler cache |
| Should be versioned and retained by policy | Can usually be deleted and rebuilt |
| May be a deployment input | Must not be treated as authoritative release output |

Use scoped cache keys based on dependency lock files, tool versions, operating system, and architecture. Prevent untrusted branches from poisoning caches used by privileged release jobs.

## 11. Testing pyramid and quality gates

Pipeline checks may include:

- formatting and linting;
- unit tests;
- component/service tests;
- integration tests;
- contract/API tests;
- end-to-end tests;
- performance tests;
- accessibility tests;
- infrastructure validation;
- security scans.

Fast checks should run early. Expensive tests can run after fast failures are eliminated, while independent checks can run in parallel.

A quality gate is an enforced condition such as:

- required tests pass;
- coverage meets an agreed threshold;
- no unacceptable vulnerabilities;
- artifact signature is valid;
- approval is recorded;
- staging verification succeeds.

## 12. Security checks in CI/CD

Common controls:

| Control | Purpose |
|---|---|
| SAST | Analyze source or compiled code for weaknesses |
| Dependency/SCA scan | Identify vulnerable third-party components |
| Secret scan | Detect exposed credentials |
| Container image scan | Check OS/application packages in images |
| IaC scan | Evaluate infrastructure configuration |
| DAST | Test a running application from the outside |
| SBOM | Inventory software components |
| Signing/attestation | Verify artifact identity and provenance |

Scanning produces signals, not perfect truth. Define severity policy, ownership, exception process, expiration, and remediation expectations.

## 13. Environments

Typical environments:

```text
Development → Test/QA → Staging → Production
```

Each environment may define:

- deployment target;
- scoped variables and secrets;
- approvals or protection rules;
- concurrency control;
- audit history;
- URL and monitoring links;
- retention and cleanup rules.

Keep production credentials available only to production deployment jobs after required gates. Environment separation should include identity and network boundaries, not just different variable names.

## 14. Secrets and credentials

- store secrets in the CI/CD platform's secret store or an approved external vault;
- never commit secrets to workflow files;
- scope credentials to the minimum repository, environment, action, and duration;
- prefer short-lived OIDC/workload-identity tokens over long-lived static cloud keys;
- mask secrets in logs, while understanding masking is not perfect protection;
- avoid passing secrets through artifacts, caches, command lines, or untrusted scripts;
- rotate credentials and review access regularly;
- prevent fork/untrusted code from receiving privileged secrets.

Pipeline logs and debug tracing may reveal secrets. Treat logs as sensitive operational data.

## 15. Source and dependency security

CI/CD is part of the software supply chain. Protect it by:

- requiring pull-request review for pipeline changes;
- using least-privilege workflow tokens;
- pinning third-party actions/plugins to reviewed immutable versions or commit digests where supported;
- restricting allowed actions/plugins and registries;
- verifying checksums and signatures;
- locking dependency versions;
- isolating untrusted builds;
- generating SBOMs and provenance;
- signing release artifacts;
- patching runners and build images;
- protecting default branches and release tags.

## 16. Deployment gates and approvals

Gates can be automated or manual:

- required CI checks;
- change-ticket validation;
- security-policy decision;
- staging health checks;
- maintenance-window check;
- human production approval;
- separation of duties;
- deployment concurrency lock.

An approval should review a specific versioned artifact and plan, not grant indefinite permission to deploy whatever is built later.

## 17. Deployment strategies

### Recreate / all-at-once

Stop the old version and start the new version.

- simple;
- may cause downtime;
- rollback may require another deployment.

### Rolling deployment

Replace instances gradually.

- reduces downtime;
- old and new versions coexist temporarily;
- requires compatibility and health checks.

### Blue-green deployment

Maintain old and new environments, validate the new one, then switch traffic.

- fast traffic rollback;
- higher infrastructure cost;
- database changes still require care.

### Canary deployment

Send a small percentage of traffic to the new version, observe it, then increase exposure.

- limits initial blast radius;
- requires traffic control and reliable telemetry;
- rollback means routing traffic away and addressing data compatibility.

### Feature flags

Deploy code with a feature disabled, then enable it for selected users.

- separates deployment from release;
- supports gradual exposure;
- stale flags create complexity and must be removed.

## 18. Database changes

Database schema changes can make application rollback difficult. Prefer backward-compatible expand-and-contract patterns:

1. add compatible schema structures;
2. deploy code that supports old and new forms;
3. migrate/backfill data safely;
4. switch reads/writes;
5. remove old structures in a later controlled change.

Back up data, test migrations at realistic scale, define timeouts, and monitor replication/locking impact.

## 19. Deployment verification

Deployment success is not merely a successful command exit.

Verify:

- rollout status;
- health/readiness checks;
- error rate and latency;
- saturation and resource use;
- critical user journeys;
- logs, metrics, and traces;
- version/digest actually running;
- dependencies and database connectivity;
- alerts and SLO impact.

Use automated smoke tests and a defined observation window.

## 20. Rollback and roll forward

Rollback restores the previous known-good version. Roll forward deploys a corrective version.

A recovery plan should specify:

- trigger thresholds;
- decision owner;
- previous artifact identity;
- traffic reversal or redeployment steps;
- database compatibility;
- configuration and feature-flag rollback;
- verification and communication.

Test rollback before an incident. If data migration is irreversible, application rollback alone may be unsafe.

## 21. Observability and feedback

CI/CD requires feedback from both pipeline and production.

Pipeline signals:

- pass/fail status;
- duration and queue time;
- flaky-test rate;
- artifact and dependency metadata;
- deployment and rollback history.

Production signals:

- logs, metrics, traces;
- availability and latency;
- errors and business transactions;
- SLO/error-budget status;
- alerts correlated with deployments.

Link deployments to commits and artifacts so incidents can be traced to changes.

## 22. Key delivery metrics

Common DORA-style measures:

- deployment frequency — how often successful production deployments occur;
- lead time for changes — time from change to production;
- change failure rate — percentage of changes causing degraded service or remediation;
- failed deployment recovery time — time to recover from a failed deployment.

Also monitor pipeline duration, queue time, test flakiness, rework, and security-remediation time. Metrics should guide improvement, not punish teams or encourage gaming.

## 23. Pipeline performance

Improve feedback safely by:

- running independent jobs in parallel;
- using precise dependency graphs;
- caching dependencies with correct keys;
- using prebuilt trusted runner images;
- failing fast on formatting and linting;
- testing only affected components where reliable;
- canceling superseded branch runs;
- setting timeouts and retrying only transient failures;
- retaining only required artifacts;
- measuring queue and execution time.

Do not trade correctness or isolation for speed.

## 24. Common anti-patterns

- one enormous job with no clear stages;
- mutable `latest` artifacts with no digest/version;
- rebuilding separately for each environment;
- secrets in repository or logs;
- privileged long-lived self-hosted runners for untrusted code;
- manual production changes outside the pipeline;
- ignoring flaky tests;
- using cache as a release artifact;
- no timeouts, approvals, rollback, or verification;
- automatic production deployment without adequate tests and observability.

## 25. Troubleshooting workflow

1. Identify the first failing job and step, not only the last error.
2. Confirm trigger, branch, commit SHA, inputs, variables, and environment.
3. Read the command, exit code, and nearby log context.
4. Separate code failure from runner, network, registry, credential, or platform failure.
5. Reproduce in an equivalent clean environment when possible.
6. Inspect artifact and cache paths, retention, and dependency graph.
7. Check permissions, secret scope, environment protection, and token expiry.
8. Fix root cause; do not blindly add retries or `continue-on-error`.
9. Rerun the minimum safe scope and verify downstream behavior.
10. Document recurring failures and add prevention.

### Common symptoms

| Symptom | Investigate |
|---|---|
| Job waiting in queue | Runner availability, labels/tags, capacity, concurrency |
| Dependency install fails | Registry/network, lock file, credentials, cache corruption |
| Artifact missing | Build path, working directory, upload condition, retention, dependency link |
| Deploy denied | Environment approval, permissions, branch/tag policy, credential scope |
| Works locally only | Tool/runtime version, clean workspace, environment variables, hidden dependencies |
| Flaky test | Timing, shared state, ordering, resources, unreliable dependency |

## 26. Example platform-neutral pipeline

```yaml
name: ci

on:
  pull_request:
  push:
    branches: [main]

jobs:
  validate:
    runs-on: linux-runner
    steps:
      - checkout
      - run: ./scripts/lint.sh
      - run: ./scripts/test.sh

  package:
    needs: validate
    runs-on: linux-runner
    steps:
      - checkout
      - run: ./scripts/build.sh
      - upload-artifact: dist/
```

This is conceptual YAML, not a directly portable file. Each platform has its own exact syntax.

## 27. Practical mini lab — local pipeline simulation

Project:

```text
cicd-lab/
├── app.sh
├── tests/test_app.sh
├── scripts/lint.sh
├── scripts/build.sh
└── pipeline.sh
```

`app.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
name="${1:-World}"
printf 'Hello, %s!\n' "$name"
```

`tests/test_app.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
actual="$(bash app.sh CI)"
[[ "$actual" == "Hello, CI!" ]]
printf 'Unit test passed\n'
```

`scripts/lint.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
bash -n app.sh tests/test_app.sh scripts/build.sh
printf 'Syntax validation passed\n'
```

`scripts/build.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
mkdir -p dist
cp app.sh dist/app.sh
sha256sum dist/app.sh > dist/app.sh.sha256
printf 'Artifact created in dist/\n'
```

`pipeline.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

printf 'Stage 1: Validate\n'
bash scripts/lint.sh

printf 'Stage 2: Test\n'
bash tests/test_app.sh

printf 'Stage 3: Package\n'
bash scripts/build.sh

printf 'Stage 4: Verify artifact\n'
(cd dist && sha256sum -c app.sh.sha256)

printf 'Pipeline succeeded\n'
```

Run:

```bash
chmod +x app.sh pipeline.sh scripts/*.sh tests/*.sh
./pipeline.sh
```

Then intentionally break the expected test output and observe that `set -e` stops later stages. Restore the correct code and rerun.

## 28. Interview quick review

1. CI integrates and validates changes frequently.
2. Continuous Delivery keeps software deployable with a release decision; Continuous Deployment automatically releases passing changes.
3. A job runs on a runner/agent and contains steps.
4. Artifacts are authoritative outputs; caches are performance optimizations.
5. Build once and promote the same immutable artifact.
6. Protect production with scoped credentials, gates, approvals, and observability.
7. Rolling, blue-green, and canary strategies control rollout risk differently.
8. Rollback must include application, configuration, traffic, and data compatibility.
9. Pin and review third-party pipeline dependencies and isolate untrusted code.
10. A successful deployment must be verified through health and production signals.

## Official references

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [GitHub Actions security](https://docs.github.com/en/actions/concepts/security)
- [GitHub deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)
- [Jenkins Pipeline](https://www.jenkins.io/doc/book/pipeline/)
- [GitLab CI/CD jobs](https://docs.gitlab.com/ci/jobs/)
- [GitLab job artifacts](https://docs.gitlab.com/ci/jobs/job_artifacts/)
- [GitLab CI/CD caching](https://docs.gitlab.com/ci/caching/)

