# Git and GitHub Fundamentals — Study Notes

## Learning objectives

After completing this module, you should be able to:

- explain the difference between Git and GitHub;
- configure Git identity and create or clone repositories;
- understand the working tree, staging area, commits, branches, and remotes;
- inspect changes and create focused commits;
- branch, merge, rebase, stash, tag, and resolve conflicts;
- distinguish `fetch`, `pull`, and `push`;
- undo changes using the safest command for the situation;
- collaborate through forks, pull requests, reviews, and protected branches;
- authenticate securely and avoid committing secrets.

## 1. Git and GitHub

**Git** is a distributed version control system. It records snapshots of a project and lets developers work with branches, compare changes, merge work, and recover earlier versions.

**GitHub** is a hosting and collaboration platform for Git repositories. It adds remote storage, pull requests, reviews, issues, releases, access control, branch protection, automation, and other team features.

```text
Git = local version-control engine
GitHub = remote hosting and collaboration platform
```

Git can work without GitHub. GitHub repositories normally use Git underneath.

## 2. Distributed version control

When you clone a Git repository, you receive project files plus repository history. Most everyday operations—status, diff, log, branch, commit—work locally.

Benefits:

- fast local history and branching;
- multiple independent copies of the repository;
- offline commits;
- flexible collaboration workflows;
- traceability and recovery.

## 3. Git's main areas

```text
Working tree  →  Staging area/index  →  Local repository  →  Remote repository
   edit              git add               git commit           git push
```

| Area | Purpose |
|---|---|
| Working tree | Files you are currently editing |
| Staging area/index | Exact changes selected for the next commit |
| Local repository | Commits, branches, tags, and Git objects on your machine |
| Remote repository | Shared repository such as GitHub |

`git status` is the safest first command because it shows the branch and the state of tracked and untracked files.

## 4. Install and configure Git

Check Git:

```bash
git --version
git help -a
git help commit
```

Set identity:

```bash
git config --global user.name "Muhammad Khalid Khan"
git config --global user.email "YOUR-VERIFIED-EMAIL"
git config --global init.defaultBranch main
```

Inspect configuration:

```bash
git config --global --list
git config --show-origin --list
git config user.name
git config user.email
```

Git configuration scopes:

- system — all users on the computer;
- global — current user;
- local — current repository and overrides matching global values.

Your Git author identity is not the same as authentication to GitHub.

## 5. Create or clone a repository

Start a new local repository:

```bash
mkdir git-lab
cd git-lab
git init
```

Clone an existing repository:

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
```

`git init` creates Git metadata in `.git/`. `git clone` creates a local repository, downloads history, checks out a working tree, and configures a remote commonly named `origin`.

Do not manually edit `.git/` unless you fully understand Git internals and have a recovery plan.

## 6. Track and commit changes

```bash
git status
git add README.md
git add scripts/
git diff
git diff --staged
git commit -m "Add installation instructions"
```

Important distinctions:

- `git diff` shows unstaged tracked changes;
- `git diff --staged` shows changes selected for the next commit;
- `git add` stages content, not merely a filename;
- `git commit` records the staged snapshot.

Good commits should be focused, reviewable, buildable when practical, and described with a clear imperative message.

## 7. File states

| State | Meaning |
|---|---|
| Untracked | Git does not yet track the file |
| Tracked | File is known to Git |
| Modified | Tracked file differs from the committed version |
| Staged | Current content is selected for the next commit |
| Committed | Snapshot is stored in local history |

Interactive staging is useful for separating unrelated changes:

```bash
git add -p
git diff --staged
```

## 8. `.gitignore`

`.gitignore` tells Git which untracked paths should normally remain untracked.

Example:

```gitignore
*.log
.env
.terraform/
*.tfstate
node_modules/
build/
```

Rules:

- `.gitignore` does not remove a file already tracked;
- use `git rm --cached FILE` to stop tracking a file while keeping the working copy;
- ignoring a secret after committing it does not remove it from history;
- exposed credentials must be revoked or rotated immediately.

Inspect ignore behavior:

```bash
git check-ignore -v PATH
```

## 9. Inspect history

```bash
git log
git log --oneline --graph --decorate --all
git show HEAD
git show COMMIT_HASH
git diff COMMIT_A..COMMIT_B
git blame FILE
```

`HEAD` normally points to the currently checked-out branch, whose name points to its latest commit.

Useful references:

- `HEAD` — current commit;
- `HEAD~1` — first parent of the current commit;
- branch name — commit currently at that branch tip;
- tag — named reference, commonly for a release;
- abbreviated hash — unique prefix of a commit ID.

## 10. Branching

A branch is a movable name pointing to a commit. Branches let work proceed independently.

```bash
git branch
git branch -a
git switch -c feature/add-health-check
git switch main
git switch -
```

Recommended short workflow:

```bash
git switch main
git pull --ff-only
git switch -c feature/add-health-check
# edit and test
git add -p
git commit -m "Add service health check"
git push -u origin feature/add-health-check
```

Use descriptive names such as `feature/...`, `fix/...`, `docs/...`, or the convention required by your team.

## 11. Merging

Merging combines histories:

```bash
git switch main
git merge feature/add-health-check
```

Possible results:

- fast-forward — current branch pointer moves forward;
- merge commit — Git creates a commit with multiple parents;
- conflict — Git requires human resolution.

On GitHub, teams commonly merge through pull requests rather than merging directly into a protected default branch.

## 12. Merge conflicts

A conflict occurs when Git cannot safely combine changes automatically.

Workflow:

```bash
git status
# edit conflicted files and remove conflict markers
git add RESOLVED_FILE
git commit
```

Conflict markers:

```text
<<<<<<< HEAD
current branch content
=======
incoming branch content
>>>>>>> feature-branch
```

Abort an unfinished merge if needed:

```bash
git merge --abort
```

Resolve based on intended behavior, not by blindly choosing one side. Run tests before completing the merge.

## 13. Rebase

Rebase replays commits onto a new base:

```bash
git switch feature/add-health-check
git fetch origin
git rebase origin/main
```

During conflicts:

```bash
git status
# resolve files
git add RESOLVED_FILE
git rebase --continue
```

Abort:

```bash
git rebase --abort
```

Rebase rewrites commit IDs. Avoid rebasing shared public history unless the team explicitly follows that workflow. If a rebased private branch must be updated remotely, prefer:

```bash
git push --force-with-lease
```

`--force-with-lease` adds protection against overwriting remote work you have not seen, but a force push still rewrites history.

## 14. Remotes

```bash
git remote -v
git remote get-url origin
git remote add origin URL
git remote set-url origin NEW_URL
git remote show origin
```

`origin` is a conventional remote name, not a special server type. In a fork workflow, `origin` often points to your fork and `upstream` points to the original repository:

```bash
git remote add upstream ORIGINAL_REPOSITORY_URL
git fetch upstream
```

## 15. Fetch, pull, and push

### Fetch

```bash
git fetch origin
git log --oneline HEAD..origin/main
```

`fetch` downloads remote references and objects without integrating them into the current branch.

### Pull

```bash
git pull --ff-only
```

`pull` fetches and then integrates according to configuration/options. `--ff-only` refuses a pull that would require a merge commit.

### Push

```bash
git push -u origin feature/add-health-check
git push
```

The `-u` option establishes an upstream tracking relationship for simpler later pulls and pushes.

## 16. Safe undo and recovery

First inspect:

```bash
git status
git diff
git diff --staged
git log --oneline --decorate -10
```

### Unstage without discarding the working change

```bash
git restore --staged FILE
```

### Discard an unstaged tracked-file change

```bash
git restore FILE
```

This discards working-tree content. Review the diff first.

### Undo a published commit safely

```bash
git revert COMMIT_HASH
```

`revert` creates a new commit that applies the inverse change, preserving shared history.

### Amend the latest local commit

```bash
git commit --amend
```

Amend rewrites the latest commit ID. Avoid amending an already shared commit unless coordinated.

### Reset

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

- soft moves the branch while keeping changes staged;
- mixed moves the branch and unstages changes while keeping working files;
- hard moves the branch and resets the index and tracked working files.

`--hard` can permanently discard uncommitted tracked changes. Never run it casually.

### Reflog

```bash
git reflog
```

The reflog records recent local reference movements and can help recover commits after a mistaken reset or rebase, provided objects have not been pruned.

## 17. Stash

Stash temporarily stores selected working changes:

```bash
git stash push -m "WIP: health check"
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}
git stash drop stash@{0}
```

`git stash pop` applies and, when successful, removes the stash. A stash is local and should not replace meaningful commits or backups.

## 18. Tags and releases

Annotated tag:

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
git show v1.0.0
git push origin v1.0.0
```

A Git tag identifies a commit. A GitHub Release builds a collaboration/download page around a tag and can include notes and assets.

## 19. GitHub repositories and permissions

GitHub repositories can be public or private and can belong to a user or organization. Access is controlled through repository/organization roles and policies.

Common repository files:

- `README.md` — project overview and usage;
- `LICENSE` — legal reuse terms;
- `CONTRIBUTING.md` — contribution process;
- `CODEOWNERS` — reviewers responsible for paths;
- `.gitignore` — untracked exclusions;
- issue and pull-request templates;
- security policy.

## 20. GitHub Flow

A simple collaboration flow:

```text
Update main → Create branch → Commit → Push → Pull request
→ Review + checks → Merge → Delete branch → Update local main
```

Keep branches short-lived and pull requests focused. Describe what changed, why, how it was tested, risk, and rollback considerations.

## 21. Pull requests

A pull request proposes merging changes from a head branch into a base branch.

Pull requests support:

- discussion and review;
- line-level comments;
- commit and file diffs;
- automated status checks;
- approval or requested changes;
- merge controls and audit history.

Lifecycle:

1. create a branch or fork;
2. commit and push changes;
3. open a draft or ready-for-review pull request;
4. address feedback and update the branch;
5. satisfy reviews and required checks;
6. merge with the approved method;
7. delete the merged branch when appropriate.

## 22. Merge methods on GitHub

| Method | Result |
|---|---|
| Merge commit | Preserves branch commits and creates a merge commit |
| Squash and merge | Combines pull-request changes into one commit on the base branch |
| Rebase and merge | Replays pull-request commits onto the base branch without a merge commit |

Teams should choose and document a method based on their desired history and recovery workflow.

## 23. Fork workflow

A fork is a GitHub repository linked to an upstream repository, commonly used when you lack write access or need isolation.

```bash
git clone YOUR_FORK_URL
cd REPOSITORY
git remote add upstream ORIGINAL_URL
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

Create your feature branch from the updated base, push to your fork, and open a pull request to the upstream repository.

## 24. Authentication to GitHub

The remote URL chooses the transport:

```text
HTTPS: https://github.com/OWNER/REPOSITORY.git
SSH:   git@github.com:OWNER/REPOSITORY.git
```

For Git operations on GitHub.com:

- HTTPS uses a personal access token, GitHub CLI/browser flow, or credential manager—not the account password;
- SSH uses a private/public key pair; add only the public key to GitHub;
- `gh auth login` can configure GitHub CLI authentication.

Security rules:

- enable MFA/passkeys as required;
- prefer fine-grained and short-lived credentials where possible;
- grant minimum scopes and repository access;
- use a passphrase for private SSH keys;
- never paste tokens or private keys into repositories, issues, logs, or chat;
- revoke and rotate any exposed credential immediately.

## 25. Protected branches and rulesets

Protection can require:

- pull requests before merging;
- approving reviews, including code-owner review;
- required status checks;
- resolved conversations;
- signed commits or linear history;
- successful deployments;
- restrictions on force pushes, deletion, and direct pushes.

Protection reduces accidental and unauthorized changes but does not replace secure permissions, reviews, testing, or backups.

## 26. Collaboration etiquette

- pull before starting and keep your branch current;
- make focused changes and clear commits;
- do not mix formatting, refactoring, and features unnecessarily;
- open small reviewable pull requests;
- explain testing and risks;
- respond professionally to review comments;
- never force-push another person's branch without agreement;
- do not merge when required checks or approvals are missing;
- delete stale branches after confirming work is safely merged.

## 27. Troubleshooting

### Push rejected because remote contains work

```bash
git fetch origin
git log --oneline --graph --decorate --all
git pull --ff-only
```

If fast-forward is impossible, decide with your team whether to merge or rebase. Do not force-push over shared work.

### Detached HEAD

Create a branch if you want to retain new commits:

```bash
git switch -c recovery/my-work
```

### Wrong files staged

```bash
git diff --staged
git restore --staged FILE
```

### Secret committed

1. revoke or rotate it immediately;
2. remove it from current files;
3. notify the security/repository owner;
4. follow the approved history-cleaning process;
5. add prevention such as secret scanning and `.gitignore`.

Removing a secret from the latest commit does not make the old secret safe.

## 28. Practical lab

### Part A — local repository

```bash
mkdir git-github-lab
cd git-github-lab
git init

echo "# Git and GitHub Lab" > README.md
git status
git add README.md
git diff --staged
git commit -m "Initialize Git and GitHub lab"
```

### Part B — feature branch

```bash
git switch -c docs/add-objectives
printf '\n## Objectives\n\n- Practice branches\n- Practice pull requests\n' >> README.md
git diff
git add README.md
git commit -m "Add lab objectives"
```

### Part C — GitHub remote

Create an empty GitHub repository without replacing your local README, then use the exact URL GitHub shows:

```bash
git remote add origin YOUR_REPOSITORY_URL
git remote -v
git push -u origin main
git push -u origin docs/add-objectives
```

Open a pull request from `docs/add-objectives` into `main`, review the diff, merge it, then update locally:

```bash
git switch main
git pull --ff-only
git branch -d docs/add-objectives
```

### Part D — inspect and recover

```bash
git log --oneline --graph --decorate --all
git reflog
git status
```

## 29. Interview quick review

1. Git is distributed version control; GitHub hosts and adds collaboration.
2. Working tree → staging area → local commit → remote push.
3. `git diff` is unstaged; `git diff --staged` is staged.
4. A branch is a movable name pointing to a commit.
5. `fetch` downloads; `pull` downloads and integrates; `push` publishes.
6. Merge combines histories; rebase replays commits and rewrites IDs.
7. `revert` is usually safest for undoing a published commit.
8. `reset --hard` can discard uncommitted tracked changes.
9. Pull requests support review, discussion, checks, and controlled merging.
10. GitHub HTTPS Git authentication uses a token/credential flow, while SSH uses keys.

## Official references

- [Git command reference](https://git-scm.com/docs)
- [Git user manual](https://git-scm.com/docs/user-manual)
- [GitHub pull requests](https://docs.github.com/en/pull-requests/get-started/about-pull-requests)
- [GitHub authentication](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github)
- [GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

