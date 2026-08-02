# AWS Study Packages

A structured collection of eight AWS study packages covering cloud foundations, security, networking, infrastructure services, operations, DevOps, serverless computing, and highly available architecture.

Each package includes English study notes, Roman Urdu companion notes, visual posters, and an interactive 25-question MCQ quiz for learning, revision, hands-on practice, and technical interview preparation.

## Package status

**8 AWS study packages completed**

- English study notes: **Available**
- Roman Urdu study notes: **Available**
- Dark-background visual posters: **Two per package**
- Interactive quizzes: **25 questions per package**
- Package-level README instructions: **Available**

## AWS package index

Select a package name to open its folder. These links work when this `README.md` is stored directly inside the `AWS/` directory.

| No. | Study package | Main coverage | Status |
|---:|---|---|:---:|
| 01 | [AWS Cloud Fundamentals](./AWS-Cloud-Fundamentals-Study-Package/) | Global infrastructure, shared responsibility, core services, pricing, support, and architecture fundamentals | Complete |
| 02 | [AWS IAM and Security](./AWS-IAM-and-Security-Study-Package/) | Users, groups, roles, policies, MFA, federation, KMS, secrets, logging, and security guardrails | Complete |
| 03 | [AWS VPC and Networking](./AWS-VPC-and-Networking-Study-Package/) | VPCs, subnets, routing, internet and NAT gateways, endpoints, security groups, NACLs, DNS, and connectivity | Complete |
| 04 | [AWS Compute, Storage and Databases](./AWS-Compute-Storage-and-Databases-Study-Package/) | EC2, Auto Scaling, Lambda, containers, S3, EBS, EFS, RDS, Aurora, and DynamoDB | Complete |
| 05 | [AWS Monitoring and Operations](./AWS-Monitoring-and-Operations-Study-Package/) | CloudWatch, CloudTrail, Config, EventBridge, Systems Manager, incident response, changes, and recovery | Complete |
| 06 | [AWS DevOps and CI/CD](./AWS-DevOps-and-CICD-Study-Package/) | CodePipeline, CodeBuild, CodeDeploy, CodeConnections, ECR, CodeArtifact, infrastructure as code, deployment gates, and rollback | Complete |
| 07 | [AWS Serverless](./AWS-Serverless-Study-Package/) | Lambda, API Gateway, EventBridge, SQS, SNS, Step Functions, DynamoDB, SAM, scaling, and resilience | Complete |
| 08 | [AWS Architecture and High Availability](./AWS-Architecture-and-High-Availability-Study-Package/) | Multi-AZ design, load balancing, Auto Scaling, database resilience, Route 53, RTO/RPO, backups, and disaster recovery | Complete |

## Repository structure

```text
AWS/
├── AWS-Cloud-Fundamentals-Study-Package/
├── AWS-IAM-and-Security-Study-Package/
├── AWS-VPC-and-Networking-Study-Package/
├── AWS-Compute-Storage-and-Databases-Study-Package/
├── AWS-Monitoring-and-Operations-Study-Package/
├── AWS-DevOps-and-CICD-Study-Package/
├── AWS-Serverless-Study-Package/
├── AWS-Architecture-and-High-Availability-Study-Package/
└── README.md
```

Folder names and capitalization in this structure match the package links exactly. GitHub paths are case-sensitive, so avoid renaming a folder without updating its corresponding link.

## Standard package contents

Every completed package contains six files:

1. detailed English study notes in Markdown;
2. Roman Urdu study notes in Markdown;
3. two topic-specific architecture, workflow, component, or cheat-sheet posters;
4. one interactive 25-question HTML quiz;
5. one package-level `README.md`.

The notes may also include practical examples, architectural decisions, operational guidance, security considerations, troubleshooting steps, interview distinctions, and review checklists.

## Recommended learning path

1. **AWS Cloud Fundamentals** — understand AWS terminology, Regions, Availability Zones, responsibility boundaries, services, pricing, and support.
2. **AWS IAM and Security** — learn authentication, authorization, least privilege, encryption, auditability, and account guardrails.
3. **AWS VPC and Networking** — understand traffic flow, routing, public and private subnets, network security, DNS, and hybrid connectivity.
4. **AWS Compute, Storage and Databases** — choose services based on workload, data, performance, availability, and operational requirements.
5. **AWS Monitoring and Operations** — operate resources through telemetry, automation, incident response, configuration tracking, and recovery.
6. **AWS DevOps and CI/CD** — build secure, repeatable pipelines with testing, artifacts, approvals, deployments, and rollback.
7. **AWS Serverless** — design event-driven systems using managed compute, integration, messaging, workflows, and data services.
8. **AWS Architecture and High Availability** — combine the earlier topics into resilient Multi-AZ and disaster-recovery designs.

## How to study each package

1. Read the English notes to understand the terminology and core concepts.
2. Use the Roman Urdu notes to reinforce difficult ideas in familiar language.
3. Study both posters and explain each component and traffic flow aloud.
4. Reproduce relevant configurations in a personal AWS lab account.
5. Take the 25-question quiz without assistance.
6. Review every explanation, including questions answered correctly.
7. Reattempt the shuffled quiz and aim for a score of at least 80%.
8. Build a small practical project or troubleshooting scenario for the topic.
9. Record mistakes, commands, diagrams, and interview answers in personal revision notes.

## Interactive quiz features

The quizzes are self-contained HTML files that open directly in a modern browser without requiring a web server.

Each quiz includes:

- 25 multiple-choice questions;
- shuffled question order and answer choices;
- a 25-minute timer;
- progress tracking;
- answer validation and highlighting;
- short explanations;
- percentage score and pass guidance;
- an 80% target score;
- a reattempt option with reshuffling;
- a responsive layout for desktop and mobile browsers.

## Learning goals

This AWS collection is designed to help learners:

- build a strong AWS foundation before moving into advanced services;
- understand how AWS services connect in real architectures;
- apply security, reliability, performance, cost, and operational best practices;
- prepare for cloud and DevOps technical interviews;
- connect theory with diagrams, configurations, troubleshooting, and practical labs;
- study in either English or Roman Urdu;
- demonstrate continuous learning through a public GitHub portfolio.

## Suggested practical projects

- Build a secure static website using Amazon S3 and CloudFront.
- Deploy a highly available web application across two Availability Zones.
- Create public and private subnets with controlled outbound internet access.
- Configure IAM roles and least-privilege permissions for an application.
- Build CloudWatch dashboards, alarms, and an incident-notification workflow.
- Create a CI/CD pipeline that builds, tests, and deploys an application.
- Develop a serverless API using API Gateway, Lambda, and DynamoDB.
- Design and document backup, failover, and disaster-recovery procedures.

## AWS lab safety and cost control

Use a personal or authorized AWS lab account and avoid experimenting in production.

Before creating, changing, or deleting resources:

- confirm the correct AWS account and Region;
- use MFA and temporary credentials whenever possible;
- follow least privilege and avoid routine use of the root user;
- never commit access keys, passwords, tokens, certificates, or private keys;
- configure AWS Budgets and billing alerts before beginning labs;
- understand which resources continue generating charges when idle;
- review IAM, firewall, routing, storage, database, and deletion operations carefully;
- create backups and rollback plans when data or availability may be affected;
- remove unused resources after testing and verify that billable dependencies are also deleted.

## Disclaimer

These materials are provided for education, revision, lab practice, portfolio development, and interview preparation. AWS services, interfaces, quotas, prices, feature availability, and recommended practices can change across Regions, accounts, and time.

Always verify current AWS documentation and test changes safely before using them in production. The repository owner is not responsible for data loss, service interruption, unexpected charges, security incidents, or other damage caused by unvalidated use of these materials.

## Contributions and feedback

Corrections and focused improvements are welcome. When suggesting a technical correction, identify the affected package and file and include an official AWS source when possible. Never include credentials, private infrastructure details, personal data, or confidential company information.

## Author

**Muhammad Khalid Khan**

- GitHub: [krmaryum](https://github.com/krmaryum)
- Website: [khalidkhan.me](https://khalidkhan.me)

## Acknowledgment

Alhamdulillah for every opportunity to learn, practise, teach, and share beneficial knowledge.

If this collection helps you, consider starring the repository and sharing it with other learners.
