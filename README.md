# DevOps Study Packages

A structured collection of complete DevOps, Linux, automation, cloud, and AWS study packages prepared for learning, revision, hands-on practice, and technical interview preparation.

Each topic is presented through clear study notes, Roman Urdu companion notes, visual posters, and an interactive 25-question MCQ quiz.

## Project status

**20 study packages completed**

- Core DevOps and Linux packages: **12**
- AWS specialization packages: **8**
- English study notes: **Available**
- Roman Urdu study notes: **Available**
- Dark visual posters: **Available**
- Interactive quizzes: **25 questions per package**

## Standard package contents

Each completed package normally contains:

- detailed beginner-friendly English study notes in Markdown;
- Roman Urdu study notes for easier understanding and revision;
- two dark-background architecture, workflow, component, or cheat-sheet posters;
- an interactive 25-question HTML quiz;
- shuffled questions and answer choices on every attempt;
- a 25-minute timer and 80% passing score;
- answer checking, score calculation, and short explanations;
- topic-specific README instructions;
- a downloadable ZIP containing the complete learning package.

Some packages also include practical commands, configuration examples, architecture decisions, troubleshooting guidance, labs, security considerations, and interview distinctions.

## Complete package index

### Core DevOps and Linux track

| No. | Study package | Main coverage | Status |
|---:|---|---|:---:|
| 01 | Ansible Fundamentals | Inventory, configuration, playbooks, modules, roles, variables, handlers, and automation | Complete |
| 02 | Docker Fundamentals | Images, containers, Dockerfiles, volumes, networking, Compose, registries, and security | Complete |
| 03 | Kubernetes Fundamentals | Architecture, Pods, Deployments, Services, configuration, storage, networking, and troubleshooting | Complete |
| 04 | Networking Fundamentals | OSI/TCP-IP, addressing, subnetting, DNS, routing, ports, protocols, firewalls, and troubleshooting | Complete |
| 05 | Terraform Fundamentals | Providers, resources, variables, state, modules, planning, lifecycle, and remote backends | Complete |
| 06 | CI/CD Fundamentals | Continuous integration, delivery, deployment, pipeline stages, artifacts, gates, and rollback | Complete |
| 07 | Git and GitHub | Repositories, commits, branches, merges, remotes, pull requests, collaboration, and recovery | Complete |
| 08 | GitHub Actions | Workflows, events, jobs, runners, actions, secrets, environments, artifacts, and deployments | Complete |
| 09 | Observability | Metrics, logs, traces, events, dashboards, alerts, SLI/SLO, incidents, and troubleshooting | Complete |
| 10 | Python for DevOps | Python foundations, files, APIs, automation, JSON, subprocesses, logging, testing, and scripting | Complete |
| 11 | Linux Administration | Users, permissions, processes, services, storage, networking, logs, security, and operations | Complete |
| 12 | Shell Scripting | Variables, arguments, conditions, loops, functions, parsing, error handling, and automation | Complete |

### AWS specialization track

| No. | Study package | Main coverage | Status |
|---:|---|---|:---:|
| 13 | AWS Cloud Fundamentals | Global infrastructure, shared responsibility, core services, pricing, support, and architecture basics | Complete |
| 14 | AWS IAM and Security | Identities, policies, roles, federation, MFA, Organizations, KMS, secrets, logging, and guardrails | Complete |
| 15 | AWS VPC and Networking | VPCs, subnets, routing, IGW, NAT, endpoints, security groups, NACLs, DNS, and connectivity | Complete |
| 16 | AWS Compute, Storage and Databases | EC2, Auto Scaling, Lambda, containers, S3, EBS, EFS, RDS, Aurora, and DynamoDB | Complete |
| 17 | AWS Monitoring and Operations | CloudWatch, CloudTrail, Config, EventBridge, Systems Manager, incidents, changes, and recovery | Complete |
| 18 | AWS DevOps and CI/CD | CodePipeline, CodeBuild, CodeDeploy, CodeConnections, ECR, CodeArtifact, IaC, gates, and rollback | Complete |
| 19 | AWS Serverless | Lambda, API Gateway, EventBridge, SQS, SNS, Step Functions, DynamoDB, SAM, and resilience | Complete |
| 20 | AWS Architecture and High Availability | Multi-AZ design, ELB, Auto Scaling, databases, Route 53, RTO/RPO, backups, and disaster recovery | Complete |

## Suggested repository structure

```text
devops-study-packages/
├── 01-ansible-fundamentals/
├── 02-docker-fundamentals/
├── 03-kubernetes-fundamentals/
├── 04-networking-fundamentals/
├── 05-terraform-fundamentals/
├── 06-cicd-fundamentals/
├── 07-git-and-github/
├── 08-github-actions/
├── 09-observability/
├── 10-python-for-devops/
├── 11-linux-administration/
├── 12-shell-scripting/
├── aws/
│   ├── 13-aws-cloud-fundamentals/
│   ├── 14-aws-iam-and-security/
│   ├── 15-aws-vpc-and-networking/
│   ├── 16-aws-compute-storage-databases/
│   ├── 17-aws-monitoring-and-operations/
│   ├── 18-aws-devops-and-cicd/
│   ├── 19-aws-serverless/
│   └── 20-aws-architecture-and-high-availability/
├── LICENSE
└── README.md
```

Numbered directories keep the intended learning order clear. If the current folders already use different names, they can remain unchanged; update the package index or links to match the actual repository names.

## Recommended learning path

### Phase 1 — Linux and networking foundation

1. Networking Fundamentals
2. Linux Administration
3. Shell Scripting
4. Git and GitHub

### Phase 2 — Automation and infrastructure

5. Python for DevOps
6. Ansible Fundamentals
7. Terraform Fundamentals
8. Docker Fundamentals
9. Kubernetes Fundamentals

### Phase 3 — Delivery and operations

10. CI/CD Fundamentals
11. GitHub Actions
12. Observability

### Phase 4 — AWS specialization

13. AWS Cloud Fundamentals
14. AWS IAM and Security
15. AWS VPC and Networking
16. AWS Compute, Storage and Databases
17. AWS Monitoring and Operations
18. AWS DevOps and CI/CD
19. AWS Serverless
20. AWS Architecture and High Availability

The package numbering represents the creation sequence. The recommended path above may be used when studying the collection from the beginning.

## How to study each package

1. Read the English or Roman Urdu notes.
2. Reproduce important commands and configurations in a safe lab.
3. Study the posters to understand components and architecture visually.
4. Explain the topic aloud without reading the notes.
5. Take the 25-question quiz without assistance.
6. Review every explanation, including correctly answered questions.
7. Reattempt the shuffled quiz and aim for at least 80%.
8. Build a small project or troubleshooting scenario using the topic.
9. Record mistakes, commands, and interview answers in personal revision notes.

## Interactive quiz features

The quizzes are self-contained HTML files and can be opened directly in a modern browser. No web server is required.

Each quiz includes:

- 25 multiple-choice questions;
- shuffled question order;
- shuffled answer choices;
- a 25-minute timer;
- progress tracking;
- answer validation after submission;
- correct and incorrect answer highlighting;
- short explanations;
- percentage score and pass guidance;
- an 80% target score;
- a reattempt option with reshuffling;
- a responsive layout for desktop and mobile browsers.

## Repository goals

This repository is intended to:

- build strong Linux, DevOps, automation, cloud, and AWS foundations;
- create reusable material for interviews and practical work;
- explain complicated systems through simple notes and visual diagrams;
- connect theoretical concepts with commands, configurations, and architecture;
- provide English and Roman Urdu learning options;
- track continuous technical development through a public GitHub portfolio;
- help other learners follow a structured, practical roadmap.

## Suggested next packages

The original 20-package roadmap is complete. Useful future extensions include:

- AWS Cost Management and FinOps;
- AWS Backup and Disaster-Recovery Labs;
- AWS Containers with ECS, ECR, and Fargate;
- Amazon EKS Operations;
- AWS Organizations and Multi-Account Governance;
- AWS Migration and Hybrid Cloud;
- DevSecOps and Software Supply-Chain Security;
- SRE, SLI/SLO, Error Budgets, and Incident Management;
- Prometheus and Grafana;
- Jenkins Administration and Pipeline Projects;
- Linux and AWS production troubleshooting scenarios;
- end-to-end DevOps capstone projects.

New packages should be added only when their complete notes, Roman Urdu notes, posters, quiz, README, and ZIP are ready.

## Lab safety

Use personal lab systems, WSL, virtual machines, containers, or approved AWS test accounts.

Before running administrative, security, networking, deployment, or cleanup commands:

- confirm the correct account, Region, host, directory, resource, and environment;
- understand what the command will create, modify, restart, expose, or delete;
- avoid testing directly in production;
- use temporary credentials, MFA, and least-privilege roles;
- never commit passwords, access keys, tokens, certificates, private keys, or secrets;
- review deletion, pruning, firewall, IAM, storage, and database operations carefully;
- configure budgets and cost alerts for cloud labs;
- create backups and rollback plans when data or availability may be affected;
- remove unused billable resources after verification.

## Disclaimer

These materials are provided for education, revision, lab practice, portfolio development, and interview preparation. Commands, interfaces, limits, prices, service behaviour, and recommended practices can change across software versions, AWS Regions, accounts, and environments.

Always verify current official documentation and test changes in a safe environment before using them in production. The repository owner is not responsible for data loss, service interruption, cost, security incidents, or other damage caused by unvalidated use of these materials.

## Contributions and feedback

Corrections, suggestions, and focused improvements are welcome.

When contributing:

1. open an issue with a clear description;
2. identify the affected topic and file;
3. provide an official source for technical corrections when possible;
4. create a focused pull request;
5. explain how the change improves accuracy or learning value;
6. do not include credentials, personal data, private addresses, confidential company information, or copyrighted training material without permission.

## Author

**Muhammad Khalid Khan**

- GitHub: [krmaryum](https://github.com/krmaryum)
- Website: [khalidkhan.me](https://khalidkhan.me)

## Acknowledgment

Alhamdulillah for every opportunity to learn, practise, teach, and share beneficial knowledge.

If this repository helps you, consider starring it and sharing it with other learners.
