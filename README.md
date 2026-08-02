# DevOps Study Packages

A structured collection of DevOps study notes, visual posters, interactive MCQ quizzes, and hands-on learning resources for Ansible, Docker, Linux, AWS, Kubernetes, Terraform, and other technologies.

The purpose of this repository is to make technical concepts easier to **learn, visualize, practise, revise, and test** through complete topic-based study packages.

## Repository contents

Every completed technology package may contain:

- detailed beginner-friendly study notes in Markdown;
- command examples and practical Linux administration scenarios;
- architecture, components, workflow, and revision posters;
- an interactive 25-question HTML quiz;
- answer checking, scoring, timer, and short explanations;
- shuffled questions and answer choices on every reattempt;
- hands-on labs and troubleshooting guidance;
- a topic-specific README and downloadable ZIP package.

## Available study packages

| Technology | Study notes | Posters | Interactive MCQs | Status |
|---|:---:|:---:|:---:|---|
| Ansible | Yes | Yes | 25 questions | Available |
| Docker | Yes | Yes | 25 questions | Available |

More packages will be added as the learning journey continues.

## Suggested repository structure

```text
devops-study-packages/
├── ansible/
│   ├── study-notes/
│   ├── posters/
│   ├── mcqs/
│   └── README.md
├── docker/
│   ├── study-notes/
│   ├── posters/
│   ├── mcqs/
│   └── README.md
├── kubernetes/
├── terraform/
├── jenkins/
├── linux/
├── aws/
└── README.md
```

Create future technology directories only when their first study package is ready. This keeps the repository clean and prevents empty folders.

## Recommended learning workflow

Use each package in the following order:

1. **Read the study notes** to understand the terminology and concepts.
2. **Practise the commands** in a personal lab or approved test environment.
3. **Study the posters** to understand components, architecture, and workflow.
4. **Complete the interactive quiz** without checking the notes.
5. **Review the explanations** for both correct and incorrect answers.
6. **Reattempt the quiz** after the questions and choices are reshuffled.
7. **Build a small project** to apply the topic in a realistic scenario.

## How to use the interactive quizzes

The MCQ quizzes are self-contained HTML files and do not require a web server.

1. Open the relevant technology directory.
2. Enter its `mcqs` directory.
3. Download the `.html` quiz file.
4. Open the file in a modern web browser.
5. Answer all 25 questions and select **Submit Quiz**.
6. Review your score, highlighted answers, and explanations.
7. Select **Reattempt** to receive a newly shuffled attempt.

Each quiz includes:

- 25 multiple-choice questions;
- a 25-minute timer;
- an 80% passing score;
- a progress indicator;
- correct and incorrect answer highlighting;
- short explanations after submission;
- shuffled questions and choices on reattempt;
- a mobile-friendly layout.

## Current learning roadmap

### Completed

- [x] Ansible Fundamentals
- [x] Docker Fundamentals

### Planned

- [ ] Kubernetes
- [ ] Terraform
- [ ] Jenkins and CI/CD
- [ ] Linux System Administration
- [ ] AWS Cloud Fundamentals
- [ ] Git and GitHub
- [ ] Bash Scripting
- [ ] Monitoring and Observability
- [ ] DevOps Security Fundamentals

The order may change according to learning and project requirements.

## Repository goals

This repository is intended to:

- build strong DevOps and Linux administration fundamentals;
- provide reusable notes for interviews and practical work;
- explain complicated systems through simple visual material;
- connect theoretical concepts with real commands and labs;
- track continuous learning in a public GitHub portfolio;
- help other beginners follow a structured learning path.

## Lab safety

Use personal lab systems, virtual machines, containers, WSL, or approved cloud test environments.

Before running administrative or cleanup commands:

- understand what the command will change;
- verify the correct host, directory, resource, and environment;
- avoid experimenting directly on production systems;
- protect passwords, keys, tokens, and other secrets;
- review deletion, pruning, firewall, privilege, and storage operations carefully;
- create backups and rollback plans when data or availability may be affected.

## Disclaimer

These materials are provided for education, revision, lab practice, and interview preparation. Commands and configurations may behave differently across operating systems, software versions, and environments.

Always review the official documentation and test changes in a safe environment before using them in production. The repository owner is not responsible for data loss, service interruption, security incidents, or other damage caused by using these materials without proper validation.

## Contributions and feedback

Suggestions, corrections, and improvements are welcome.

You can contribute by:

1. opening an issue with a clear description;
2. proposing a correction or additional example;
3. creating a focused pull request;
4. explaining why the change improves accuracy or learning value.

Please do not include passwords, API keys, access tokens, private IP addresses, confidential company information, or copyrighted training material without permission.

## Author

**Muhammad Khalid Khan**

- GitHub: [krmaryum](https://github.com/krmaryum)
- Website: [khalidkhan.me](https://khalidkhan.me)

## Acknowledgment

Alhamdulillah for every opportunity to learn, practise, teach, and share beneficial knowledge.

If this repository helps you, consider starring it and sharing it with other learners.

