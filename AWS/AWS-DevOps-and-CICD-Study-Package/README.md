# AWS DevOps and CI/CD Study Package

Package 18 in the DevOps study series. This package explains AWS-native continuous integration and continuous delivery: source connections, pipeline orchestration, managed builds, immutable artifacts, safe deployments, infrastructure as code, approvals, security, observability, rollback, and cross-account promotion.

## Included files

- `AWS-DevOps-and-CICD-Study-Notes.md` — detailed English notes with examples and interview guidance
- `AWS-DevOps-and-CICD-Study-Notes-Roman-Urdu.md` — Roman Urdu companion notes
- `AWS-CICD-Pipeline-Architecture-Poster.png` — source-to-production pipeline and AWS service map
- `AWS-Safe-Deployment-Strategies-Poster.png` — rolling, blue/green, canary, gates, and rollback
- `AWS-DevOps-and-CICD-Interview-MCQ-model-25-Questions.html` — interactive quiz with timer, shuffled questions and choices, scoring, and explanations

## Study order

1. Read the English or Roman Urdu notes.
2. Trace one commit through the pipeline architecture poster.
3. Compare release strategies on the safe-deployment poster.
4. Practise the buildspec, AppSpec, and pipeline design exercises.
5. Take the 25-question quiz and aim for at least 80%.

## Operational safety

- Use short-lived credentials, service roles, and least privilege.
- Build once and promote the same immutable artifact through environments.
- Never place secrets in source, buildspec files, images, logs, or pipeline variables.
- Require tests, security checks, observability, and a tested rollback path.
- Use approvals for risk—not as a substitute for automated evidence.
- Limit production blast radius with progressive delivery.

Prepared for Muhammad Khalid Khan.
