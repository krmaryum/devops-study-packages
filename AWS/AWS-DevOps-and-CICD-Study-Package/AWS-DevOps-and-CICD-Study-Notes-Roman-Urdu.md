# AWS DevOps aur CI/CD Study Notes — Roman Urdu

## 1. DevOps aur CI/CD ka bunyadi khayal

DevOps development aur operations ko shared ownership, automation, tez feedback, monitoring aur continuous improvement ke zariye jorta hai. Yeh sirf kisi aik AWS service ka naam nahin hai.

- **Continuous Integration (CI):** choti code changes frequently merge hoti hain aur automatically build, lint, test aur scan hoti hain.
- **Continuous Delivery:** har successful change release ke liye ready rehti hai, lekin production approval manual ho sakti hai.
- **Continuous Deployment:** automated gates pass karne wali change khud production mein release ho jati hai.

Achi pipeline ka maqsad sirf tez deployment nahin, balkeh reliable aur repeatable release hai. Lead time, deployment frequency, change failure rate aur mean time to restore ko track karein.

## 2. AWS delivery flow

```text
Developer -> Git provider -> CodeConnections -> CodePipeline
   -> CodeBuild: lint, test, scan, package
   -> immutable artifact: S3 / ECR / CodeArtifact
   -> non-production deploy
   -> integration aur security tests
   -> approval ya automated risk gate
   -> progressive production deploy
   -> monitoring aur rollback
```

Sab se important rule: **build aik dafa karein aur wohi artifact har environment mein promote karein**. Staging aur production ke liye alag build na banayein, warna production mein woh cheez ja sakti hai jo test hi nahin hui.

## 3. AWS CodePipeline

CodePipeline release workflow ko orchestrate karta hai. Pipeline mein **stages** hoti hain aur har stage mein aik ya zyada **actions** hoti hain. Common action types Source, Build, Test, Deploy, Approval aur Invoke hain.

Source action ka output artifact aglay action ka input banta hai. Pipeline artifacts S3 artifact store mein rehte hain. Yeh source bucket ya permanent release repository se alag hota hai.

Typical stages:

1. Source
2. Validate
3. Build aur unit test
4. Package aur publish
5. Dev/test deploy
6. Integration aur security tests
7. Production approval
8. Progressive production deploy
9. Post-deployment verification

Har role ko least privilege dein. Artifact bucket ko KMS se encrypt karein, public access block karein aur versioning/retention configure karein. Failure notifications aur CloudTrail audit zaroor rakhein.

## 4. CodeConnections aur source

AWS CodeConnections, CodePipeline ko GitHub, GitLab aur Bitbucket jaisay external repositories se connect karta hai. Purana naam CodeStar Connections aur `codestar-connections` permission namespace abhi bhi nazar aa sakta hai.

GitHub ke liye GitHub App connection use karein aur sirf required repositories ka access dein. CLI ya CloudFormation se banaya gaya connection pehle `PENDING` hota hai; authorization complete hone ke baad `AVAILABLE` banta hai.

Default output ZIP hota hai. **Full clone** downstream CodeBuild ko Git history aur metadata deta hai, lekin build role ko connection use karne ki permission chahiye. Branch, tag ya file-path filters se unnecessary pipeline runs kam karein.

## 5. AWS CodeBuild

CodeBuild managed build service hai. **Build project** source, environment image, compute size, service role, VPC, cache, logs aur output define karta hai. CodeBuild isolated environment banata hai, source download karta hai, **buildspec** follow karta hai aur output upload karta hai.

Buildspec YAML file hoti hai. Common phases:

- `install` — runtime aur tools
- `pre_build` — authentication aur dependencies
- `build` — compile, test, scan aur package/image build
- `post_build` — artifact publish aur metadata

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
```

Secrets ko code, buildspec ya logs mein na rakhein. Secrets Manager, Parameter Store ya CodeArtifact token use karein. Privileged mode sirf tab enable karein jab Docker daemon waqai chahiye. VPC build ko internet ya AWS services ke liye NAT/routes ya VPC endpoints chahiye hote hain.

Dependencies pin karein, deterministic tests rakhein aur test reports publish karein. Cache speed ke liye hai; release correctness cache par depend nahin honi chahiye.

## 6. Artifacts

Artifact immutable, versioned, scanned aur commit se traceable hona chahiye.

- **S3:** ZIP, binary, template, manifest aur pipeline artifacts
- **ECR:** container images; unique tag aur image digest use karein, scanning aur lifecycle policy enable karein
- **CodeArtifact:** npm, Maven, Python, NuGet waghera ke private packages; repositories domain ka hissa hoti hain aur upstream/public connection use kar sakti hain

Sirf `latest` tag par deploy na karein. Commit SHA, build ID, version, digest, test aur scan result release evidence mein record karein.

## 7. AWS CodeDeploy

CodeDeploy EC2/on-premises, Lambda aur ECS par deployment automate karta hai.

- **EC2/on-premises:** in-place ya blue/green
- **Lambda:** function versions ke darmiyan blue/green traffic shifting
- **ECS:** task sets ke darmiyan blue/green traffic shifting

**Application** workload aur compute platform batati hai. **Deployment group** targets, role, load balancer, alarms aur rollback define karta hai. **Application revision** deploy honay wala version hai. **AppSpec** files aur lifecycle hooks define karti hai.

EC2 AppSpec ke common hooks: `BeforeInstall`, `AfterInstall`, `ApplicationStart`, `ValidateService`. Scripts idempotent hon, clear exit code dein aur environment configuration artifact ke andar hard-code na ho.

## 8. Deployment strategies

### All-at-once

Sab capacity aik sath update hoti hai. Fast hai lekin blast radius sab se bara hota hai.

### Rolling / in-place

Instances batches mein update hoti hain. Old aur new versions ko kuch waqt compatible rehna hota hai. Spare capacity ka plan karein.

### Blue/green

Naya environment old ke sath banaya aur test kiya jata hai, phir traffic shift hota hai. Old environment retain ho to rollback tez hota hai, lekin temporary cost zyada hoti hai.

### Canary

Pehle chota traffic percentage new version ko milta hai. Metrics theek hon to traffic barhta hai. Blast radius kam hota hai, lekin reliable alarms aur meaningful traffic zaroori hai.

### Linear

Traffic fixed intervals par equal steps mein shift hota hai. Speed aur safety ka balance deta hai.

Strategy user impact, state/data compatibility, rollback time, traffic, cost aur observability dekh kar choose karein.

## 9. Infrastructure as Code

CloudFormation templates AWS resources ko declarative form mein define karti hain. Templates version control mein rakhein, lint/validate aur security checks chalayein, **change set** banayein aur replacement/deletion review karke execute karein. Rollback helpful hai, lekin data safety ke liye backups, deletion policies aur safe migrations alag se zaroori hain.

AWS CDK programming languages mein constructs aur stacks define karta hai aur CloudFormation templates synthesize karta hai.

- `cdk synth` — cloud assembly/template banata hai
- `cdk diff` — expected differences dikhata hai
- `cdk deploy` — CloudFormation ke through deploy karta hai

Database migration ke liye expand-and-contract pattern:

1. Pehle backward-compatible schema/API add karein.
2. Aisa code deploy karein jo old aur new dono form samjhay.
3. Data migrate/backfill karein.
4. Verification ke baad old form remove karein.

## 10. Security

- Dev, test aur production ke liye separate AWS accounts behtar hain.
- Pipeline ko short-lived role assumption dein; static production keys distribute na karein.
- GitHub Actions se AWS ke liye OIDC federation use karein aur trust ko repo, branch/tag, audience aur environment claims se restrict karein.
- Pipeline, CodeBuild, CloudFormation execution aur application runtime roles alag rakhein.
- Protected branches, peer review, pinned actions aur pinned dependencies use karein.
- Source, dependencies, secrets, IaC aur images scan karein.
- Secrets Manager ya Parameter Store use karein; plaintext secret logs mein na anay dein.
- CloudTrail se API audit aur CloudWatch/EventBridge se delivery monitoring karein.

Least privilege pipeline aur deployed application dono par apply hota hai.

## 11. Cross-account aur multi-Region deployment

Common design mein tooling account pipeline aur artifact store rakhta hai. Pipeline workload accounts ke limited deployment roles assume karti hai. IAM trust policy, role permissions, S3 policy aur KMS key policy ko aik dosray ke sath agree karna chahiye.

```text
dev account -> test -> staging -> production Region A -> Region B
```

Har jagah wohi artifact digest promote karein. Environment-specific config alag inject karein. Cross-Region action ke liye us Region mein artifact store configure hota hai.

## 12. Observability aur rollback

Pipeline/action duration, failures, retries, test reports, artifact digest, deployment events, hook logs aur application health record karein. Release marker ko application metrics ke sath correlate karein.

EventBridge state changes ko notifications ya incident workflow tak route kar sakta hai. Post-deployment gate technical health ke sath key user journey bhi verify kare.

Objective alarm fire ho to deployment stop ya rollback karein. Logs aur evidence preserve karein. Baad mein check karein ke issue code, config, infrastructure, dependency, data migration ya pipeline platform mein tha.

## 13. Production checklist

- code review aur branch policy complete
- unit, integration, contract aur required end-to-end tests pass
- dependency, secret, SAST, IaC aur container scans pass
- artifact immutable, versioned aur traceable
- change set mein replacement/deletion review
- database change backward-compatible
- deployment aur runtime roles least privilege
- alarms, dashboard, health check aur owner ready
- rollback trigger, method aur previous artifact maloom
- post-deployment verification ready

## 14. Interview ke important differences

- CodePipeline orchestrate karta hai; CodeBuild build/test karta hai; CodeDeploy deploy karta hai.
- CodeConnections external Git ko connect karta hai; CodeArtifact packages store karta hai; ECR images store karta hai.
- CI integration validate karta hai; CD release ko ready rakhta ya automatically release karta hai.
- Blue/green mein do environments; canary mein chota traffic slice; rolling mein batches update hoti hain.
- CDK ka synthesized deployment CloudFormation karta hai.
- Manual approval automated testing ka replacement nahin hai.
- Rollback tabhi capability hai jab usay test kiya gaya ho.

## 15. Final mental model

```text
Commit
  -> trusted source
  -> repeatable build aur automated evidence
  -> immutable artifact
  -> controlled promotion
  -> progressive traffic
  -> health verification
  -> rollback ya continue
  -> learning aur improvement
```

Mature AWS pipeline sirf files move nahin karti. Woh har production change ko repeatable, observable, secure aur recoverable banati hai.
