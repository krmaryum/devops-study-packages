# CI/CD Fundamentals — Roman Urdu Study Notes

## Learning objectives

Is module ke baad aap:

- Continuous Integration, Delivery aur Deployment ka farq samajh saken ge;
- pipeline, stage, job, step, runner, trigger, artifact aur environment identify kar saken ge;
- build-test-package-deploy workflow design kar saken ge;
- artifact aur cache ka farq bata saken ge;
- approvals, deployment strategies aur rollback explain kar saken ge;
- CI/CD security aur troubleshooting practices apply kar saken ge.

## 1. CI/CD kya hai?

CI/CD practices aur automated workflows ka set hai jo code changes ko integrate, test, package aur safely deliver karta hai.

```text
Commit → Repository → Pipeline → Build → Test → Security
→ Package → Deploy → Verify → Observe
```

CI/CD sirf ek tool nahi. Is mein version control, automated validation, repeatable builds, artifacts, environment controls, monitoring aur feedback shamil hain.

## 2. Continuous Integration

Continuous Integration (CI) mein developers chhoti changes frequently shared repository mein integrate karte hain aur automated checks har change ko validate karte hain.

Typical CI:

- source checkout;
- dependencies restore/install;
- formatting aur linting;
- compile/build;
- unit aur integration tests;
- security scans;
- reports aur artifact generate.

Goals:

- defect jaldi detect;
- fast feedback;
- large merge conflicts kam;
- main branch releasable;
- repeatable build.

## 3. Delivery aur Deployment

| Practice | Meaning |
|---|---|
| Continuous Integration | Har change automatically build/test hoti hai |
| Continuous Delivery | Software deployable rehta hai; production release ke liye approval/decision hota hai |
| Continuous Deployment | Required pipeline pass karne wali har change automatically production jati hai |

Automatic deployment tabhi safe hai jab tests, observability, rollback aur controls strong hon.

## 4. Pipeline components

| Component | Kaam |
|---|---|
| Pipeline/workflow | Complete automated process |
| Trigger | Pipeline start karne wala event |
| Stage | Build, test, deploy jaisa logical phase |
| Job | Runner par execute hone wali work unit |
| Step/task | Job ke andar command/action |
| Runner/agent | Job chalane wala compute environment |
| Workspace | Job ki temporary working files |
| Artifact | Versioned build/report output |
| Cache | Speed ke liye reusable dependencies/build data |
| Environment | Dev, staging ya production target |
| Gate | Aage jane se pehle required condition |
| Secret | Protected credential |

## 5. Pipeline as Code

```text
.github/workflows/ci.yml   GitHub Actions
.gitlab-ci.yml             GitLab CI/CD
Jenkinsfile                Jenkins
azure-pipelines.yml        Azure Pipelines
```

Benefits:

- application code ke saath versioning;
- pull-request review;
- repeatability;
- audit history;
- reusable templates.

Pipeline file privileged code hai kyun ke source, tokens, artifacts aur deployment targets access kar sakti hai.

## 6. Triggers

Pipeline start ho sakti hai:

- branch push;
- pull/merge request;
- tag/release;
- schedule;
- manual dispatch;
- API/webhook;
- upstream pipeline completion.

Example:

```text
Pull request → lint + tests + security
Main push    → build + publish immutable artifact
Release tag  → approved artifact deploy
Manual gate  → production promotion
```

Untrusted branch ko production secrets na milen.

## 7. Stages, jobs aur steps

```text
VALIDATE: format, lint, static analysis
TEST: unit, integration
PACKAGE: immutable artifact
DEPLOY: staging, approval, production
```

Jobs:

- small aur troubleshootable hon;
- possible ho to independent aur parallel hon;
- clear inputs/outputs rakhein;
- permissions aur timeouts explicit hon;
- essential failure par pipeline stop karein.

## 8. Runners aur agents

Runner CPU, memory, OS, tools, network aur workspace provide karta hai.

Types:

- hosted runner;
- self-hosted runner;
- one-job ephemeral runner;
- containerized executor.

Self-hosted runner private systems access kar sakta hai lekin security responsibility barh jati hai. Untrusted PR code ko privileged persistent runner par production secrets ke saath na chalayein.

## 9. Build once, promote same artifact

```text
Commit SHA → Build once → Artifact + digest
→ Test → Staging → Production
```

Production ke liye dobara build karne se output different ho sakta hai. Same immutable artifact promote karein.

Artifact metadata:

- commit SHA;
- version/build number;
- digest;
- build time;
- SBOM/dependencies;
- test/scan results;
- provenance.

## 10. Artifact aur cache ka farq

| Artifact | Cache |
|---|---|
| Build/job output | Performance optimization |
| Later jobs/deployment use | Matching key par reuse |
| Binary, package, image, report | Downloaded dependencies/compiler cache |
| Versioned aur retention policy | Delete aur rebuild ho sakta hai |
| Release input ho sakta hai | Release source nahi hona chahiye |

Cache key mein dependency lock file, tool version, OS aur architecture include karein. Untrusted cache ko privileged release job mein use na karein.

## 11. Tests aur quality gates

Checks:

- format/lint;
- unit tests;
- integration/contract/end-to-end tests;
- performance/accessibility tests;
- infrastructure validation;
- security scans.

Fast checks pehle aur independent checks parallel chalayein.

Quality gate examples:

- tests pass;
- accepted coverage;
- unacceptable vulnerability na ho;
- artifact signature valid;
- approval recorded;
- staging verification successful.

## 12. Security scanning

| Control | Kaam |
|---|---|
| SAST | Source/code weakness analyze |
| SCA/dependency scan | Vulnerable dependency detect |
| Secret scan | Exposed credentials detect |
| Image scan | Container packages check |
| IaC scan | Infrastructure configuration evaluate |
| DAST | Running application test |
| SBOM | Software components inventory |
| Signing/attestation | Artifact identity/provenance verify |

Scanner perfect nahi. Severity policy, owner, exception expiry aur remediation process define karein.

## 13. Environments

```text
Development → Test/QA → Staging → Production
```

Environment define kar sakta hai:

- target;
- scoped variables/secrets;
- approvals;
- concurrency control;
- audit history;
- URL/monitoring;
- retention/cleanup.

Production credential sirf protected production job ko required approval ke baad mile.

## 14. Secrets

- CI secret store ya approved vault use karein;
- secrets workflow file mein commit na karein;
- minimum scope aur duration dein;
- static cloud keys ki jagah short-lived OIDC/workload identity prefer karein;
- logs mein secret print na karein;
- artifact/cache/command line mein secret pass na karein;
- fork/untrusted code ko privileged secrets na dein;
- exposure par rotate/revoke karein.

Debug logs sensitive ho sakte hain.

## 15. Supply-chain security

- pipeline changes par PR review;
- least-privilege tokens;
- third-party actions/plugins ko reviewed immutable version/SHA par pin;
- allowed sources restrict;
- checksums/signatures verify;
- dependency versions lock;
- untrusted builds isolate;
- SBOM aur provenance generate;
- release artifacts sign;
- runners aur build images patch;
- default branch aur release tags protect.

## 16. Gates aur approvals

Gates:

- required checks;
- security-policy decision;
- change ticket;
- staging health;
- maintenance window;
- human production approval;
- separation of duties;
- deployment concurrency lock.

Approval ek specific versioned artifact ke liye ho, future ke unknown build ke liye blank permission nahi.

## 17. Deployment strategies

### Recreate

Old version stop, new start. Simple lekin downtime ho sakta hai.

### Rolling

Instances gradually replace. Downtime kam, lekin old/new temporary saath chal sakte hain.

### Blue-green

Old aur new environments ready; validation ke baad traffic switch. Fast rollback lekin cost zyada.

### Canary

Small traffic percentage new version ko. Telemetry achhi honi chahiye; blast radius limited rehta hai.

### Feature flags

Code deploy lekin feature selected users ke liye enable. Deployment aur release separate hote hain. Old flags remove karein.

## 18. Database changes

Backward-compatible expand-and-contract:

1. compatible schema add;
2. old/new support wala code deploy;
3. data migrate/backfill;
4. reads/writes switch;
5. later change mein old structure remove.

Backup, realistic migration test, timeout aur database monitoring zaroori hain.

## 19. Deployment verification

Command success ka matlab application success nahi.

Verify:

- rollout status;
- readiness/health;
- errors aur latency;
- resource saturation;
- critical user journey;
- logs, metrics, traces;
- running version/digest;
- dependencies/database;
- alerts/SLO impact.

## 20. Rollback aur roll forward

Rollback previous good version restore karta hai. Roll forward corrected new version deploy karta hai.

Plan mein:

- trigger threshold;
- decision owner;
- previous artifact;
- traffic/redeploy steps;
- database compatibility;
- config/feature flag rollback;
- verification aur communication.

Rollback ko incident se pehle test karein.

## 21. Observability aur metrics

Pipeline signals:

- result;
- duration/queue time;
- flaky tests;
- artifact metadata;
- deployment history.

Production signals:

- logs, metrics, traces;
- availability, latency, errors;
- business transactions;
- SLO/error budget;
- deployment-correlated alerts.

DORA-style metrics:

- deployment frequency;
- lead time for changes;
- change failure rate;
- failed deployment recovery time.

Metrics improvement ke liye hon, punishment ke liye nahi.

## 22. Pipeline speed

- independent jobs parallel;
- correct dependency graph;
- precise cache keys;
- trusted prebuilt images;
- fast lint first;
- superseded runs cancel;
- timeout set;
- retry sirf transient issue;
- minimum artifacts retain;
- queue aur duration measure.

Speed ke liye correctness ya isolation compromise na karein.

## 23. Anti-patterns

- ek bohat bara job;
- mutable `latest` release;
- har environment ke liye rebuild;
- repository/logs mein secrets;
- untrusted code privileged self-hosted runner par;
- pipeline ke bahar manual production changes;
- flaky tests ignore;
- cache ko artifact samajhna;
- no timeout, approval, rollback ya verification.

## 24. Troubleshooting

1. First failing job/step identify karein.
2. Trigger, branch, commit SHA, input aur environment confirm karein.
3. Command, exit code aur nearby log context read karein.
4. Code issue ko runner/network/registry/credential/platform issue se separate karein.
5. Clean equivalent environment mein reproduce karein.
6. Artifact/cache path aur dependency check karein.
7. Permission, secret scope aur token expiry check karein.
8. Root cause fix karein; blind retry/continue-on-error na add karein.
9. Minimum safe scope rerun aur downstream verify karein.
10. Recurring issue document aur prevent karein.

## 25. Local mini lab

Structure:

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
```

`pipeline.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
bash scripts/lint.sh
bash tests/test_app.sh
bash scripts/build.sh
(cd dist && sha256sum -c app.sh.sha256)
printf 'Pipeline succeeded\n'
```

Run:

```bash
chmod +x app.sh pipeline.sh scripts/*.sh tests/*.sh
./pipeline.sh
```

Test expected output intentionally break karein aur dekhein pipeline later stages se pehle fail hoti hai. Phir code restore karke rerun karein.

## Interview quick review

1. CI frequent integration aur automatic validation hai.
2. Delivery mein production decision; Deployment mein automatic production release.
3. Job runner/agent par steps execute karta hai.
4. Artifact output hai; cache speed optimization.
5. Build once, same immutable artifact promote karein.
6. Production ko scoped credentials, gates, approvals aur observability se protect karein.
7. Rolling, blue-green aur canary different risk-control strategies hain.
8. Rollback mein app, config, traffic aur data compatibility shamil hai.
9. Third-party pipeline dependencies pin/review aur untrusted code isolate karein.
10. Deployment ke baad health aur production signals verify karna zaroori hai.

