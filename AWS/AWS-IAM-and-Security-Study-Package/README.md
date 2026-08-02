# AWS IAM and Security Study Package

Package 14 in the DevOps study series. This package explains AWS identity, authentication, authorization, policy evaluation, federation, cross-account access, encryption, secrets, detective controls, and incident response.

## Included files

- `AWS-IAM-and-Security-Study-Notes.md` — detailed English notes
- `AWS-IAM-and-Security-Study-Notes-Roman-Urdu.md` — Roman Urdu notes
- `AWS-IAM-Policy-Evaluation-Poster.png` — identities, policies, guardrails, and access decisions
- `AWS-Security-Defense-in-Depth-Poster.png` — preventive, detective, and responsive controls
- `AWS-IAM-and-Security-Interview-MCQ-model-25-Questions.html` — interactive quiz with timer, shuffled questions and choices, scoring, and explanations

## Recommended study sequence

1. Read the English or Roman Urdu notes.
2. Trace the IAM decision flow on the first poster.
3. Review defence in depth and incident response on the second poster.
4. Complete the safe read-only lab with a learner account.
5. Take the 25-question quiz and target at least 80%.

## Safety rules

- Never use the root user for routine work.
- Prefer IAM Identity Center, federation, roles, and temporary credentials.
- Require MFA; use passkeys or security keys where practical.
- Never store access keys or secrets in Git, scripts, AMIs, or user data.
- Test permission changes with a non-production identity first.
- Preserve CloudTrail evidence during an incident.

Prepared for Muhammad Khalid Khan.
