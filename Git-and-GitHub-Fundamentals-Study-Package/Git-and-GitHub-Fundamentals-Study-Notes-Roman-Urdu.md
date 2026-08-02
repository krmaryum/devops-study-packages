# Git and GitHub Fundamentals — Roman Urdu Study Notes

## Learning objectives

Is module ke baad aap:

- Git aur GitHub ka farq samajh saken ge;
- repository create ya clone kar saken ge;
- working tree, staging area, commit, branch aur remote explain kar saken ge;
- changes inspect, stage aur commit kar saken ge;
- branch, merge, rebase, stash aur tag use kar saken ge;
- `fetch`, `pull` aur `push` ka farq bata saken ge;
- safe undo aur recovery commands select kar saken ge;
- fork, pull request, review aur protected branch workflow use kar saken ge.

## 1. Git aur GitHub

**Git** distributed version control system hai. Yeh project ke snapshots record karta hai aur branches, merge, comparison aur recovery provide karta hai.

**GitHub** Git repositories ki hosting aur collaboration platform hai. Yeh pull requests, reviews, issues, releases, permissions, branch protection aur automation add karta hai.

```text
Git = local version-control engine
GitHub = remote hosting aur collaboration platform
```

Git GitHub ke baghair bhi kaam karta hai.

## 2. Git ke four areas

```text
Working tree → Staging area → Local repository → Remote repository
    edit          git add         git commit          git push
```

| Area | Kaam |
|---|---|
| Working tree | Files jo aap edit kar rahe hain |
| Staging area | Next commit ke liye selected changes |
| Local repository | Local commits, branches aur tags |
| Remote repository | GitHub jaisi shared repository |

`git status` pehla safe command hai. Yeh branch aur files ki current state dikhata hai.

## 3. Git configuration

```bash
git --version
git config --global user.name "Muhammad Khalid Khan"
git config --global user.email "YOUR-VERIFIED-EMAIL"
git config --global init.defaultBranch main
```

Check:

```bash
git config --global --list
git config --show-origin --list
git config user.name
git config user.email
```

Scopes:

- system — computer ke tamam users;
- global — current user;
- local — sirf current repository; matching global setting ko override karta hai.

Git author name/email GitHub authentication se alag hai.

## 4. Repository create ya clone

Nayi repository:

```bash
mkdir git-lab
cd git-lab
git init
```

Existing repository clone:

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
```

`git init` `.git/` metadata banata hai. `git clone` history aur files download karta aur aam tor par `origin` remote set karta hai.

## 5. Track aur commit

```bash
git status
git add README.md
git diff
git diff --staged
git commit -m "Add installation instructions"
```

- `git diff` unstaged tracked changes dikhata hai;
- `git diff --staged` next commit ke selected changes dikhata hai;
- `git add` current content stage karta hai;
- `git commit` staged snapshot local history mein save karta hai.

Focused changes ke liye:

```bash
git add -p
git diff --staged
```

## 6. File states

| State | Meaning |
|---|---|
| Untracked | Git file ko track nahi kar raha |
| Tracked | File Git ko known hai |
| Modified | File committed version se different hai |
| Staged | Change next commit ke liye selected hai |
| Committed | Snapshot local history mein stored hai |

## 7. `.gitignore`

```gitignore
*.log
.env
.terraform/
*.tfstate
node_modules/
build/
```

Important:

- `.gitignore` already tracked file ko untrack nahi karta;
- `git rm --cached FILE` tracking stop karta lekin local file rakhta hai;
- committed secret ko ignore karne se woh history se remove nahi hota;
- exposed credential ko foran revoke/rotate karein.

```bash
git check-ignore -v PATH
```

## 8. History inspect karna

```bash
git log
git log --oneline --graph --decorate --all
git show HEAD
git show COMMIT_HASH
git diff COMMIT_A..COMMIT_B
git blame FILE
```

`HEAD` aam tor par current checked-out branch ke latest commit ko represent karta hai.

## 9. Branching

Branch ek movable naam hai jo commit ko point karta hai.

```bash
git branch
git branch -a
git switch -c feature/add-health-check
git switch main
git switch -
```

Workflow:

```bash
git switch main
git pull --ff-only
git switch -c feature/add-health-check
# edit aur test
git add -p
git commit -m "Add service health check"
git push -u origin feature/add-health-check
```

## 10. Merge

```bash
git switch main
git merge feature/add-health-check
```

Results:

- fast-forward — branch pointer aage move hota hai;
- merge commit — multiple parents wala commit banta hai;
- conflict — human resolution chahiye.

GitHub team workflow mein main ko aam tor par pull request ke through merge kiya jata hai.

## 11. Merge conflict

```bash
git status
# conflicted file edit aur markers remove karein
git add RESOLVED_FILE
git commit
```

Markers:

```text
<<<<<<< HEAD
current content
=======
incoming content
>>>>>>> feature-branch
```

Abort:

```bash
git merge --abort
```

Blindly one side select na karein. Intended behavior samjhein aur tests run karein.

## 12. Rebase

Rebase commits ko naye base par replay karta hai:

```bash
git switch feature/add-health-check
git fetch origin
git rebase origin/main
```

Conflict resolution:

```bash
git add RESOLVED_FILE
git rebase --continue
git rebase --abort
```

Rebase commit IDs rewrite karta hai. Shared public history ko team agreement ke baghair rebase na karein.

```bash
git push --force-with-lease
```

`--force-with-lease` unseen remote work overwrite hone se kuch protection deta hai, lekin history phir bhi rewrite hoti hai.

## 13. Remotes

```bash
git remote -v
git remote get-url origin
git remote add origin URL
git remote set-url origin NEW_URL
git remote show origin
```

`origin` sirf conventional naam hai. Fork workflow mein:

```text
origin   → aap ka fork
upstream → original repository
```

```bash
git remote add upstream ORIGINAL_URL
git fetch upstream
```

## 14. Fetch, pull aur push

```bash
git fetch origin
```

`fetch` remote objects/references download karta lekin current branch mein integrate nahi karta.

```bash
git pull --ff-only
```

`pull` fetch ke baad integrate karta hai. `--ff-only` unexpected merge commit refuse karta hai.

```bash
git push -u origin feature/add-health-check
git push
```

`push` local commits remote par publish karta hai. `-u` tracking relationship set karta hai.

## 15. Safe undo

Pehle inspect:

```bash
git status
git diff
git diff --staged
git log --oneline -10
```

Unstage, working change ko rakhein:

```bash
git restore --staged FILE
```

Unstaged tracked change discard:

```bash
git restore FILE
```

Published commit ko safe history ke saath undo:

```bash
git revert COMMIT_HASH
```

Latest local commit amend:

```bash
git commit --amend
```

Reset modes:

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

- soft changes staged rakhta hai;
- mixed changes working files mein rakhta lekin unstage karta hai;
- hard tracked working changes discard kar sakta hai.

`reset --hard` casually use na karein.

Recovery:

```bash
git reflog
```

Reflog recent local reference movements dikhata hai aur mistaken reset/rebase ke baad commit recover karne mein help kar sakta hai.

## 16. Stash

```bash
git stash push -m "WIP: health check"
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}
git stash drop stash@{0}
```

Stash local temporary storage hai; meaningful commits ya backup ka replacement nahi.

## 17. Tags aur releases

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
git show v1.0.0
git push origin v1.0.0
```

Git tag commit ko identify karta hai. GitHub Release tag ke around notes aur downloadable assets provide kar sakti hai.

## 18. GitHub Flow

```text
Main update → Branch → Commit → Push → Pull request
→ Review + checks → Merge → Branch delete → Local main update
```

Branch short-lived aur pull request focused rakhein. PR description mein what, why, testing, risk aur rollback mention karein.

## 19. Pull request

Pull request head branch ke changes ko base branch mein merge karne ki proposal hai.

PR provide karta hai:

- discussion aur line comments;
- commits aur changed files;
- automated checks;
- approvals ya requested changes;
- controlled merge history.

Lifecycle:

1. branch ya fork banayen;
2. commit aur push karein;
3. draft ya ready PR open karein;
4. feedback address karein;
5. checks aur approvals complete karein;
6. approved method se merge karein;
7. merged branch delete karein.

## 20. GitHub merge methods

| Method | Result |
|---|---|
| Merge commit | Branch commits preserve aur merge commit create |
| Squash and merge | PR changes base par ek commit |
| Rebase and merge | PR commits base par replay, merge commit nahi |

Team ko method document karna chahiye.

## 21. Fork workflow

```bash
git clone YOUR_FORK_URL
cd REPOSITORY
git remote add upstream ORIGINAL_URL
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

Updated main se feature branch banayen, apne fork par push karein aur upstream repository ke liye PR open karein.

## 22. GitHub authentication

```text
HTTPS: https://github.com/OWNER/REPOSITORY.git
SSH:   git@github.com:OWNER/REPOSITORY.git
```

- HTTPS Git operations ke liye PAT, GitHub CLI/browser login ya credential manager use hota hai; account password nahi;
- SSH public/private key pair use karta hai; GitHub par sirf public key add karein;
- `gh auth login` GitHub CLI authentication configure karta hai.

Security:

- MFA/passkey enable karein;
- minimum scopes aur repository access dein;
- private SSH key ko passphrase se protect karein;
- token/private key kabhi repository, issue, log ya chat mein paste na karein;
- exposure par credential foran revoke aur rotate karein.

## 23. Protected branches

Branch protection/rulesets require kar sakte hain:

- PR before merge;
- approvals aur code-owner review;
- required status checks;
- resolved conversations;
- signed commits ya linear history;
- successful deployment;
- force push, deletion aur direct push restrictions.

Protection review, tests, secure permissions aur backups ka replacement nahi.

## 24. Troubleshooting

Remote contains work:

```bash
git fetch origin
git log --oneline --graph --decorate --all
git pull --ff-only
```

Fast-forward possible na ho to team workflow ke mutabiq merge ya rebase decide karein. Shared work par force push na karein.

Detached HEAD mein work save karna ho:

```bash
git switch -c recovery/my-work
```

Wrong file staged:

```bash
git diff --staged
git restore --staged FILE
```

Secret commit ho jaye to:

1. foran revoke/rotate;
2. current files se remove;
3. security/repository owner ko inform;
4. approved history-cleaning process follow;
5. secret scanning aur ignore prevention add.

## 25. Practical lab

```bash
mkdir git-github-lab
cd git-github-lab
git init

echo "# Git and GitHub Lab" > README.md
git status
git add README.md
git diff --staged
git commit -m "Initialize Git and GitHub lab"

git switch -c docs/add-objectives
printf '\n## Objectives\n\n- Practice branches\n- Practice pull requests\n' >> README.md
git diff
git add README.md
git commit -m "Add lab objectives"
```

GitHub par empty repository banayen aur shown URL use karein:

```bash
git remote add origin YOUR_REPOSITORY_URL
git remote -v
git push -u origin main
git push -u origin docs/add-objectives
```

PR open, review aur merge karne ke baad:

```bash
git switch main
git pull --ff-only
git branch -d docs/add-objectives
git log --oneline --graph --decorate --all
```

## Interview quick review

1. Git version control hai; GitHub hosting aur collaboration hai.
2. Working tree → staging → commit → push.
3. `diff` unstaged; `diff --staged` staged changes.
4. Branch movable commit pointer hai.
5. `fetch` download; `pull` download+integrate; `push` publish.
6. Merge histories combine; rebase commits replay aur IDs rewrite karta hai.
7. Published commit ke liye `revert` aam tor par safest hai.
8. `reset --hard` uncommitted tracked changes discard kar sakta hai.
9. PR review, discussion, checks aur controlled merge deta hai.
10. GitHub HTTPS token/credential flow aur SSH keys use karta hai.

