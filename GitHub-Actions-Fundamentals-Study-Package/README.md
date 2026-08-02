# GitHub Actions Fundamentals Study Package

This beginner-friendly package explains how to build, secure, troubleshoot, and reuse GitHub Actions workflows.

## Files

- `GitHub-Actions-Fundamentals-Study-Notes.md` — English notes with syntax, security, examples, troubleshooting, and a practical lab
- `GitHub-Actions-Fundamentals-Study-Notes-Roman-Urdu.md` — the same core ideas in easy Roman Urdu
- `GitHub-Actions-Fundamentals-Poster.png` — dark-theme workflow, jobs, runners, contexts, and YAML revision sheet
- `GitHub-Actions-Architecture-and-Security-Poster.png` — architecture, reuse, artifacts, cache, permissions, OIDC, and runner security
- `GitHub-Actions-Interview-MCQ-model-25-Questions.html` — interactive 25-question quiz with timer, scoring, explanations, and shuffled choices

## Recommended order

1. Read the English or Roman Urdu notes.
2. Build the small CI workflow from the practical lab.
3. Review both posters.
4. Open the HTML quiz and attempt all 25 questions.

> Security: Give `GITHUB_TOKEN` the minimum permissions, pin third-party actions to reviewed full commit SHAs, prefer OIDC over stored cloud keys, and isolate untrusted pull-request code from privileged self-hosted runners.

