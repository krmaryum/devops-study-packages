# AWS DevOps and CI/CD Study Notes

## 1. DevOps and CI/CD

DevOps joins development and operations through shared ownership, automation, fast feedback, observability, and continuous improvement. It is a working model, not one AWS service.

- **Continuous integration (CI):** merge small changes frequently; automatically build, lint, test, and scan them.
- **Continuous delivery:** every accepted change is kept deployable; production release may require approval.
- **Continuous deployment:** every change that passes the automated gates is released automatically.

A healthy pipeline gives fast, trustworthy feedback and produces repeatable releases. Deployment frequency alone is not success. Track lead time for changes, deployment frequency, change failure rate, and mean time to restore, while protecting reliability and security.

## 2. Reference AWS delivery flow

```text
Developer -> Git provider -> CodeConnections -> CodePipeline
   -> CodeBuild: lint, test, scan, package
   -> immutable artifact: S3 / ECR / CodeArtifact
   -> deploy non-production
   -> integration and security tests
   -> approval or automated risk gate
   -> deploy production progressively
   -> CloudWatch/EventBridge notifications and rollback
```

The strongest rule is **build once, promote many**. Do not rebuild separately for staging and production. Promote the identical versioned artifact or image digest so production receives what was tested.

## 3. AWS CodePipeline

CodePipeline orchestrates a release workflow. A pipeline contains **stages**, and each stage contains one or more **actions**.

Common action categories are Source, Build, Test, Deploy, Approval, and Invoke. Actions in a stage may run sequentially or in parallel depending on their run order. Output artifacts from earlier actions become input artifacts to later actions. CodePipeline stores pipeline artifacts in an S3 artifact store; this is different from a source S3 bucket.

Typical stages:

1. Source
2. Validate
3. Build and unit test
4. Package and publish
5. Deploy to development/test
6. Integration and security tests
7. Production approval
8. Progressive production deployment
9. Post-deployment verification

Important design points:

- Give each pipeline and action a dedicated least-privilege role where practical.
- Encrypt the artifact bucket with KMS, block public access, enable versioning, and use retention policies.
- Use execution variables carefully; never store plaintext secrets in pipeline configuration.
- Add manual approval only where human risk judgment is useful.
- Use stage conditions or automated checks to prevent unsafe promotion.
- Enable CloudTrail, EventBridge notifications, and alarms for failures and long-running executions.

## 4. Source providers and AWS CodeConnections

AWS CodeConnections connects CodePipeline and supported AWS services to third-party repositories such as GitHub, GitLab, and Bitbucket. The older AWS CodeStar Connections name and `codestar-connections` permission namespace may still appear.

For GitHub, prefer the GitHub App connection and grant access only to required repositories. A connection created by CLI or CloudFormation starts in `PENDING` state and must be completed before it becomes `AVAILABLE`.

The default source output is a ZIP artifact. **Full clone** provides repository metadata so a downstream CodeBuild action can run Git commands, but the CodeBuild role needs permission to use the connection. Filter triggers by branch, tag, or file path to avoid unnecessary executions.

Do not confuse:

- **Source artifact:** application or IaC files passed through the pipeline.
- **Package artifact:** npm, Maven, Python, or other dependency package in CodeArtifact.
- **Container image:** versioned image in ECR.
- **Deployment artifact:** bundle and AppSpec used by CodeDeploy.

## 5. AWS CodeBuild

CodeBuild is a managed build service. A **build project** defines the source, environment image, compute size, service role, network settings, cache, logs, and output artifacts. CodeBuild creates an isolated build environment, downloads source, follows the **buildspec**, uploads output, and sends status/logs to CloudWatch.

A buildspec is YAML and commonly uses these phases:

- `install` — install runtime or tools
- `pre_build` — authenticate, restore dependencies, run preparation
- `build` — compile, test, scan, build an image or package
- `post_build` — publish artifacts, reports, or metadata

```yaml
version: 0.2
phases:
  install:
    runtime-versions:
      python: 3.12
  pre_build:
    commands:
      - pip install -r requirements.txt
  build:
    commands:
      - pytest --junitxml=reports/tests.xml
      - python -m build
artifacts:
  files:
    - dist/**/*
reports:
  unit-tests:
    files:
      - reports/tests.xml
    file-format: JUNITXML
cache:
  paths:
    - '/root/.cache/pip/**/*'
```

Security and reliability:

- Use a minimal managed image or controlled custom image, pinned by version/digest.
- Prefer CodeArtifact, Secrets Manager, or Systems Manager Parameter Store over hard-coded credentials.
- Masking a value is not the same as safely managing a secret.
- Avoid privileged mode unless a build genuinely needs a Docker daemon.
- VPC builds need routes or VPC endpoints to reach dependencies; a VPC does not automatically provide internet access.
- Make tests deterministic. Pin dependencies and record checksums or an SBOM.
- Cache dependencies, not authoritative output. Never let cache correctness decide a release.
- Use reports for unit tests and coverage; fail the build on required quality gates.

## 6. Artifact management

An artifact should be immutable, versioned, traceable to a commit, scanned, and retained long enough to roll back.

- **Amazon S3:** ZIPs, binaries, templates, manifests, and pipeline artifacts.
- **Amazon ECR:** OCI container images. Use unique tags plus image digests; enable scanning, encryption, lifecycle policies, and replication where needed.
- **AWS CodeArtifact:** private npm, Maven, Gradle, NuGet, Python, and other supported packages. Repositories belong to a domain and may use upstream repositories or external public connections.

Do not deploy a mutable tag such as `latest` as the only identity. Record commit SHA, build ID, version, image digest, tests, scan results, and environment promotion history as release evidence.

## 7. AWS CodeDeploy

CodeDeploy automates deployments to EC2/on-premises instances, Lambda, and ECS.

- **EC2/on-premises:** in-place or blue/green. Instances require the CodeDeploy agent for standard deployments, an IAM instance profile, network access, and correct tags/deployment-group membership.
- **Lambda:** blue/green traffic shifting between function versions.
- **ECS:** blue/green traffic shifting between task sets.

An **application** identifies the workload and compute platform. A **deployment group** defines targets, deployment configuration, service role, load balancers, alarms, and rollback behavior. An **application revision** is the deployable version. The **AppSpec** file maps files and lifecycle hooks.

Minimal EC2 AppSpec example:

```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /opt/myapp
hooks:
  BeforeInstall:
    - location: scripts/stop.sh
      timeout: 60
  AfterInstall:
    - location: scripts/configure.sh
      timeout: 120
  ApplicationStart:
    - location: scripts/start.sh
      timeout: 60
  ValidateService:
    - location: scripts/health.sh
      timeout: 60
```

Hooks must be idempotent and fail clearly. Store environment configuration outside the artifact. Use CloudWatch alarms and automatic rollback, but also test rollback regularly.

## 8. Deployment strategies

### All-at-once

Replaces all capacity together. It is fast and simple but has the largest blast radius. Suitable only when interruption or rapid rollback is acceptable.

### Rolling / in-place

Updates a subset at a time. It needs spare capacity and compatibility between old and new versions. Rollback may require redeploying the previous revision.

### Blue/green

Creates a replacement environment, tests it, then changes traffic. Rollback can be fast while the old environment is retained, but temporary capacity costs more. ECS and Lambda CodeDeploy releases are blue/green.

### Canary

Sends a small percentage of traffic to the new version, observes it, then increases exposure. It limits blast radius but needs reliable alarms and enough traffic for meaningful evaluation.

### Linear

Moves traffic in equal increments at fixed intervals. It balances speed and controlled exposure.

Choose strategy by user impact, state/data compatibility, traffic volume, rollback time, cost, and observability—not by fashion.

## 9. Infrastructure as code in the pipeline

CloudFormation templates declaratively define AWS resources. Store templates in version control, validate and lint them, run security/policy checks, create a **change set**, review replacements/deletions, then execute it. Stack rollback helps after failure, but data protection still requires explicit deletion policies, backups, and safe migration design.

AWS CDK defines constructs and stacks in supported programming languages and synthesizes them into CloudFormation templates and deployment assets. `cdk synth` creates the cloud assembly; `cdk diff` previews differences; `cdk deploy` synthesizes and submits through CloudFormation. Bootstrap each target environment with trusted, least-privilege deployment roles.

Treat application and infrastructure changes as one release when they depend on each other. Use expand-and-contract database migrations:

1. Add backward-compatible schema or API support.
2. Deploy code that works with old and new forms.
3. Migrate/backfill data.
4. Remove the old form only after verification.

## 10. Security controls

- Use separate AWS accounts for development, test, and production.
- Let the pipeline assume narrowly scoped deployment roles; do not distribute long-lived production keys.
- For GitHub Actions, use OIDC federation to obtain short-lived AWS credentials and restrict trust by repository, branch/tag, audience, and environment claims.
- Separate the pipeline orchestration role, build role, CloudFormation execution role, and runtime role.
- Protect branches, require peer review, and pin third-party actions and dependencies.
- Scan source, dependencies, IaC, secrets, containers, and deployed workloads.
- Sign or attest artifacts where supply-chain assurance requires it.
- Encrypt source connections, artifacts, logs, caches, and package repositories.
- Keep secrets in Secrets Manager or Parameter Store and grant only runtime/build access that is required.
- Log API activity with CloudTrail and delivery signals with CloudWatch/EventBridge.

Least privilege has two sides: what the pipeline can do and what the deployed workload can do.

## 11. Cross-account and multi-Region delivery

A common model uses a tooling account that owns the pipeline and artifact store. The pipeline assumes deployment roles in workload accounts. Resource policies, KMS key policies, role trust policies, and permissions must agree. For cross-Region actions, configure an artifact store in every action Region.

Promotion order might be:

```text
dev account -> test account -> staging account -> production account/Region A -> Region B
```

Deploy the same artifact digest in every environment. Environment-specific configuration is injected separately. Test failure isolation and rollback independently per account and Region.

## 12. Observability and incident response

Capture:

- pipeline and action duration, success, failure, retry, and queue time
- build test and coverage reports
- artifact version/digest and provenance
- deployment events and hook logs
- application latency, errors, traffic, saturation, and business KPIs
- change markers that correlate releases with metrics

EventBridge can route pipeline, build, and deployment state changes to SNS, Chatbot/notifications, Lambda, or incident workflows. A post-deployment gate should verify both technical health and a key user journey.

Stop or roll back when an objective alarm fires. Preserve logs and evidence. After recovery, determine whether the problem came from code, configuration, infrastructure, dependency, data migration, or the delivery platform itself.

## 13. Pipeline design checklist

Before production promotion, verify:

- commit reviewed and branch policy satisfied
- unit, integration, contract, and required end-to-end tests passed
- dependency, secret, SAST, IaC, and container checks passed
- artifact immutable, versioned, scanned, and traceable
- infrastructure change set reviewed for replacements/deletions
- database change backward-compatible and recoverable
- deployment role and runtime role are least privilege
- alarms, dashboards, health checks, and ownership exist
- rollback trigger, method, and previous artifact are known
- post-deployment verification and change record are ready

## 14. Interview distinctions

- CodePipeline **orchestrates**; CodeBuild **builds/tests**; CodeDeploy **deploys**.
- CodeConnections connects external repositories; CodeArtifact stores packages; ECR stores container images.
- A pipeline artifact moves between actions; it is not automatically a long-term release repository.
- CI validates change integration. CD makes accepted changes releasable or automatically releases them.
- Blue/green uses two environments; canary uses a small traffic slice; rolling updates instances in batches.
- CloudFormation is the deployment engine for synthesized CDK stacks.
- Manual approval controls promotion; it does not prove quality or security.
- Rollback is a tested capability, not a button you assume will work.

## 15. Practice tasks

1. Draw a pipeline from GitHub to CodePipeline, CodeBuild, ECR, test ECS, approval, and CodeDeploy production.
2. Write a buildspec that runs lint, unit tests, creates a test report, builds an image, and emits an image-definition artifact.
3. Create an AppSpec with validation hooks and an alarm-triggered rollback plan.
4. Explain how a tooling account deploys to production without static access keys.
5. Design an expand-and-contract database migration that remains compatible during a canary release.
6. List the evidence required to prove that production runs the same artifact tested in staging.

## 16. Final mental model

```text
Commit
  -> trusted source identity
  -> repeatable build and automated evidence
  -> immutable artifact
  -> controlled environment promotion
  -> progressive traffic exposure
  -> objective health verification
  -> rollback or continue
  -> learn and improve
```

A mature AWS pipeline is a controlled production-change system. Its job is not merely to move files; it should make every release reproducible, observable, secure, and recoverable.
