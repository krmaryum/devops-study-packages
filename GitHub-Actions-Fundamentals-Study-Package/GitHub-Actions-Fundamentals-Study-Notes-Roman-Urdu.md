# GitHub Actions Fundamentals — Roman Urdu Notes

## 1. GitHub Actions kya hai?

GitHub Actions, GitHub ka automation platform hai. Repository mein push, pull request, release, schedule ya manual request aaye to yeh automatically commands chala sakta hai. Is se CI, testing, security scan, build, deployment aur routine automation hoti hai.

Asaan flow:

`Event → Workflow → Job → Step → Result / Artifact / Deployment`

- **Event:** koi activity, jaise push ya pull request.
- **Workflow:** YAML file jo automation define karti hai.
- **Job:** steps ka group jo aik runner par chalta hai.
- **Step:** shell command ya reusable action.
- **Runner:** machine/VM jo job execute karti hai.

## 2. Workflow kahan hota hai?

Workflow files repository ke `.github/workflows/` folder mein `.yml` ya `.yaml` extension ke saath hoti hain.

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - name: Source hasil karein
        uses: actions/checkout@<FULL-COMMIT-SHA>
      - name: Tests chalayein
        run: ./scripts/test.sh
```

Real repository mein `<FULL-COMMIT-SHA>` ko approved action version ke reviewed full commit SHA se replace karein. Full SHA pinning tag badalne ya compromise hone ka risk kam karti hai.

## 3. Important YAML keys

- `name`: workflow ka readable naam.
- `on`: workflow kis event se start hoga.
- `permissions`: `GITHUB_TOKEN` ko kitna access milega.
- `env`: environment variables.
- `concurrency`: overlapping runs ko control karta hai.
- `jobs`: workflow ka asal kaam.
- `runs-on`: runner select karta hai.
- `steps`: job ke andar ordered tasks.
- `run`: shell command chalata hai.
- `uses`: reusable action call karta hai.
- `needs`: jobs ke darmiyan dependency banata hai.
- `if`: condition ke mutabiq job ya step chalata hai.

## 4. Common triggers

- `push`: branch ya tag update.
- `pull_request`: PR par testing.
- `workflow_dispatch`: manual run aur optional inputs.
- `schedule`: UTC cron schedule.
- `workflow_call`: reusable workflow banane ke liye.
- `release`: release activity.

Branch, tag aur path filters lagayein taake fazool runs na hon.

### `pull_request_target` se ehtiyat

`pull_request_target` base repository ke privileged context mein chal sakta hai. Is job mein untrusted PR ka code checkout karke execute na karein. Normal contributor testing ke liye restricted `pull_request` event use karein, aur privileged release work ko alag rakhein.

## 5. Jobs aur steps

Har job aam tor par fresh runner par independently chalta hai. Aik job ke steps workspace share karte hain, magar different jobs files automatically share nahi karte. Files transfer karne ke liye artifact, values ke liye job outputs, ya external storage use hoti hai.

`needs: test` ka matlab hai ke current job, `test` job ke successful hone ke baad chalega. `timeout-minutes` hung job ko rokti hai. `continue-on-error` sirf deliberate optional checks par lagayein; important failure ko hide na karein.

## 6. GitHub-hosted aur self-hosted runners

### GitHub-hosted

GitHub VM maintain karta hai. Har job ke liye clean environment milta hai aur common tools pehle se installed hote hain. Tool versions time ke saath change ho sakte hain, is liye reproducibility ke liye versions pin karein.

### Self-hosted

Machine, OS, patching, network, tools, scaling aur isolation aap ki zimmedari hoti hai. Private network, special hardware ya custom environment ke liye useful hai.

Security:

- Public fork ka untrusted code privileged persistent runner par na chalayein.
- Ephemeral/disposable runners prefer karein.
- Runner groups aur labels ko approved repositories tak limit karein.
- Har job ke baad credentials aur state clean karein.
- Network access restrict aur activity monitor karein.

## 7. Contexts, variables aur secrets

Expressions `${{ ... }}` format use karti hain.

- `github`: event aur repository data.
- `env`: workflow environment variables.
- `vars`: non-sensitive configuration variables.
- `secrets`: encrypted sensitive values.
- `runner`: runner ki information.
- `steps`: step results aur outputs.
- `needs`: required jobs ke results/outputs.
- `matrix`: current matrix combination.
- `inputs`: manual ya reusable-workflow inputs.

Non-sensitive value ke liye `vars`, sensitive value ke liye `secrets` use karein. Secret ko log, output, summary ya artifact mein kabhi na likhein. User input ko untrusted samjhein aur usay direct generated shell code mein interpolate na karein.

Useful functions: `success()`, `failure()`, `always()`, `cancelled()`.

## 8. `GITHUB_TOKEN` aur least privilege

GitHub har job ke liye unique `GITHUB_TOKEN` banata hai. Yeh repository tak limited hota hai aur job ke end par expire ho jata hai.

```yaml
permissions:
  contents: read
```

Default se zyada access assume na karein. Har workflow/job ko sirf required permission dein. Agar release job ko `contents: write` chahiye to write access sirf us job par dein. Trusted actions hi use karein, kyun ke action job token tak access hasil kar sakta hai.

## 9. OIDC cloud login

OIDC workflow ko short-lived identity token deta hai jo cloud provider ke saath exchange hota hai. Is se long-lived AWS/Azure/GCP keys GitHub secrets mein save karne ki zarurat kam hoti hai.

```yaml
permissions:
  contents: read
  id-token: write
```

`id-token: write` cloud mein unlimited access nahi deta. Cloud trust policy decide karti hai ke kaunsi repository, branch, environment ya workflow ka token accept hoga aur role kya kar sakta hai. Trust aur role dono least privilege rakhein.

## 10. Matrix strategy

Matrix aik job ko multiple OS ya runtime versions par chalati hai.

```yaml
strategy:
  fail-fast: false
  max-parallel: 4
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [20, 22]
runs-on: ${{ matrix.os }}
```

`include` special combinations add karta hai, `exclude` unwanted combination hata deta hai, aur `max-parallel` simultaneous jobs limit karta hai.

## 11. Outputs aur environment files

Step output `$GITHUB_OUTPUT` mein likha jata hai:

```yaml
- id: version
  run: echo "value=1.4.0" >> "$GITHUB_OUTPUT"
```

`$GITHUB_ENV` later steps ke environment variables, `$GITHUB_PATH` executable paths, aur `$GITHUB_STEP_SUMMARY` run summary ke liye hai. In mein secrets na likhein.

## 12. Artifact aur cache ka farq

- **Artifact:** run ka result ya evidence, jaise binary, package, report, screenshot ya log. Jobs ke darmiyan transfer aur baad mein download ho sakta hai.
- **Cache:** rebuildable dependencies ko reuse karke run fast karta hai.

Memory rule:

`Artifact = result/evidence`  
`Cache = speed optimization`

Cache ko production release ka source of truth na banayein aur secrets cache/artifact mein upload na karein.

## 13. Containers aur services

- **Job container:** poora job container image ke andar chalta hai.
- **Container action:** action apne packaged runtime mein chalta hai.
- **Service container:** test ke waqt PostgreSQL ya Redis jaisi dependency deta hai.

High-assurance build mein image digest pin karein aur service health check lagayein.

## 14. Environments aur deployments

GitHub environments `development`, `staging`, aur `production` jaise targets represent karte hain. In par scoped secrets, reviewers, wait timer, branch/tag rules aur deployment history mil sakti hai.

```yaml
environment:
  name: production
  url: https://example.com
```

Approval exact reviewed artifact aur target ke liye honi chahiye. Deploy ke baad running version, health, logs, metrics aur rollback verify karein.

## 15. Concurrency

Concurrency unsafe overlap rokti hai. Misal ke taur par aik waqt mein sirf aik production deployment:

```yaml
concurrency:
  group: production
  cancel-in-progress: false
```

New CI commit par purana run cancel karna useful ho sakta hai. Deployment ya migration ko beech mein cancel karna dangerous ho sakta hai, is liye deliberate decision lein.

## 16. Reusable workflow vs composite action

- **Reusable workflow:** `on: workflow_call` use karta hai aur jobs/pipeline share karta hai. Caller job level par `uses` karta hai.
- **Composite action:** multiple steps ko aik reusable step-like action banata hai.

Rule: jobs reuse karne hon to reusable workflow; steps reuse karne hon to composite action.

## 17. Security checklist

- `permissions: contents: read` ya `{}` se start karke sirf required scopes add karein.
- Third-party actions ko reviewed full commit SHA par pin karein.
- Allowed actions aur reusable workflows restrict karein.
- `.github/workflows/` ko review, CODEOWNERS aur branch rules se protect karein.
- Long-lived cloud keys ki jagah OIDC prefer karein.
- Secrets ko smallest repository/environment scope dein aur rotate karein.
- Untrusted input ko direct shell code mein insert na karein.
- Untrusted PR checks aur privileged releases alag rakhein.
- Public/fork code ko privileged persistent self-hosted runner par na chalayein.

## 18. Troubleshooting

1. Sab se pehle fail hone wali job aur step dekhein.
2. Command, exit code, timestamp aur nearby logs parhein.
3. Trigger, filters, permissions aur secrets verify karein.
4. Runner OS, shell, working directory, paths aur executable permission check karein.
5. Action/tool versions, cache keys, artifacts aur `needs` dependency check karein.
6. Transient issue ho to failed jobs rerun karein.
7. Focused debug output add karein, magar secrets expose na karein.

```bash
gh run list
gh run view RUN_ID --log-failed
gh run rerun RUN_ID --failed
gh workflow run ci.yml
gh run download RUN_ID
```

## 19. Quick interview revision

- Workflow `.github/workflows/` mein hota hai.
- `on` trigger aur `jobs` work define karta hai.
- Job runner par aur steps `run`/`uses` se chalte hain.
- `needs` dependency aur matrix variations banati hai.
- Artifact output preserve karta hai; cache speed deta hai.
- `GITHUB_TOKEN` ko explicit least privilege dein.
- OIDC short-lived cloud federation deta hai.
- Environments deployment ko approvals aur scoped secrets se protect karte hain.
- Reusable workflow jobs share karta hai; composite action steps share karta hai.
- Full SHA pinning, workflow review aur runner isolation supply-chain risk kam karte hain.

## Official references

- [GitHub Actions reference](https://docs.github.com/en/actions/reference/workflows-and-actions)
- [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Self-hosted runners](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)
- [`GITHUB_TOKEN`](https://docs.github.com/en/actions/concepts/security/github_token)
- [OIDC security reference](https://docs.github.com/en/actions/reference/security/oidc)
- [Reusable workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations)

