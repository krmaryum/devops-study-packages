# Terraform Fundamentals — Roman Urdu Study Notes

## Learning objectives

Is module ke baad aap:

- Infrastructure as Code aur Terraform ka purpose samajh saken ge;
- provider, resource, data source, variable, local aur output identify kar saken ge;
- `init`, `fmt`, `validate`, `plan`, `apply` aur `destroy` workflow chala saken ge;
- state, backend, locking aur drift explain kar saken ge;
- modules, dependencies, `count`, `for_each` aur lifecycle rules use kar saken ge;
- Terraform ko safe aur production-minded tareeqe se use kar saken ge.

## 1. Infrastructure as Code kya hai?

Infrastructure as Code (IaC) ka matlab infrastructure ko manually click karke banane ki jagah code/configuration files mein define karna hai.

Benefits:

- environments repeatable bante hain;
- Git mein changes review ho sakte hain;
- modules reuse hote hain;
- manual mistakes aur drift kam hoti hai;
- development, test aur production ke standards consistent rehte hain;
- infrastructure ka intent documented hota hai.

IaC risk ko zero nahi karta. Ghalat code repeatably ghalat infrastructure bana sakta hai, is liye review, testing, access control aur backup zaroori hain.

## 2. Terraform kya hai?

Terraform ek declarative IaC tool hai. Aap desired infrastructure configuration mein likhte hain. Terraform providers ke zariye platform APIs se baat karta hai, configuration aur state compare karta hai, execution plan banata hai aur approved changes apply karta hai.

```text
Configuration + State + Provider refresh
                 ↓
              Plan
                 ↓
             API changes
                 ↓
          Updated state
```

## 3. Terraform components

| Component | Kaam |
|---|---|
| Terraform CLI | Configuration read aur workflow run karta hai |
| Configuration | `.tf` files mein desired infrastructure |
| Provider | External platform API se communicate karne wala plugin |
| Resource | Object jo Terraform manage karta hai |
| Data source | Existing information read karta hai |
| State | Terraform addresses ko real objects se map karta hai |
| Backend | State kahan store hogi aur locking kaise hogi |
| Module | Reusable Terraform configuration directory |
| Registry | Providers aur modules publish karta hai |
| Lock file | Selected provider versions aur checksums record karta hai |

Providers Terraform se separately version hote hain. Version constraints declare karein aur root module ki `.terraform.lock.hcl` commit karein.

## 4. Project structure

```text
terraform-project/
├── versions.tf
├── providers.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── locals.tf
├── terraform.tfvars.example
├── .terraform.lock.hcl
└── README.md
```

Terraform current directory ki tamam `.tf` files ko ek root module samajhta hai.

Git mein aam tor par commit na karein:

- `.terraform/`;
- `*.tfstate` aur backups;
- saved plans;
- secrets wale `.tfvars`;
- credential ya crash files.

## 5. HCL resource block

```hcl
resource "local_file" "welcome" {
  filename = "${path.module}/welcome.txt"
  content  = "Managed by Terraform\n"
}
```

| Part | Example | Meaning |
|---|---|---|
| Block type | `resource` | Block ki category |
| Resource type | `local_file` | Provider-defined object |
| Local name | `welcome` | Module ke andar reference name |
| Argument | `filename` | Resource ko diya gaya input |

Resource address:

```text
local_file.welcome
```

## 6. Required versions aur provider

```hcl
terraform {
  required_version = ">= 1.8, < 2.0"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
```

Provider platform API ko Terraform operations mein translate karta hai. Credentials ko code mein hard-code na karein. Approved identity mechanism, environment ya credential store use karein.

## 7. Resource aur data source

Resource managed object declare karta hai:

```hcl
resource "local_file" "config" {
  filename = "${path.module}/app.conf"
  content  = "environment=${var.environment}\n"
}
```

Data source existing information read karta hai:

```hcl
data "local_file" "existing" {
  filename = "${path.module}/input.txt"
}
```

Simple farq:

```text
Resource → create/manage
Data source → read
```

## 8. Variables

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "environment must be dev, test, or prod."
  }
}
```

Common types:

- `string`, `number`, `bool`;
- `list`, `set`, `map`;
- `object`, `tuple`.

Values default, `.tfvars`, `-var`, `-var-file` ya `TF_VAR_name` environment variable se aa sakti hain. Secret command line par dene se shell history mein aa sakta hai.

## 9. Locals aur outputs

Locals repeated expressions ko naam dete hain:

```hcl
locals {
  name_prefix = "training-${var.environment}"
  common_tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

Output useful result expose karta hai:

```hcl
output "file_path" {
  value = local_file.config.filename
}
```

```bash
terraform output
terraform output file_path
terraform output -json
```

`sensitive = true` normal CLI display hide karta hai, lekin value state mein ho sakti hai. State ko protect karna phir bhi zaroori hai.

## 10. Core Terraform workflow

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
terraform output
```

### `terraform init`

Working directory prepare karta hai, backend initialize aur providers/modules download karta hai.

### `terraform fmt`

Configuration ko standard format mein karta hai:

```bash
terraform fmt -check -recursive
terraform fmt -recursive
```

### `terraform validate`

Syntax aur internal consistency check karta hai. Remote API ya specific run validate nahi karta.

### `terraform plan`

Proposed changes dikhata hai:

```text
+ create
~ update
- destroy
-/+ replace
```

Reviewed plan save karein:

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

Plan file mein sensitive data ho sakta hai.

### `terraform apply`

Plan execute karta hai. Saved plan na ho to naya plan bana kar approval mangta hai. `-auto-approve` sirf controlled automation mein use karein.

### Destroy

```bash
terraform plan -destroy -out=destroy.tfplan
terraform show destroy.tfplan
terraform apply destroy.tfplan
```

Destroy se pehle backend, workspace, account, region aur exact resources verify karein.

## 11. Dependencies

Reference implicit dependency banata hai:

```hcl
resource "local_file" "first" {
  filename = "${path.module}/first.txt"
  content  = "first"
}

resource "local_file" "second" {
  filename = "${path.module}/second.txt"
  content  = local_file.first.content
}
```

`depends_on` sirf tab use karein jab real dependency expression se infer na ho:

```hcl
depends_on = [local_file.first]
```

## 12. `count` aur `for_each`

Nearly identical numeric instances ke liye `count`:

```hcl
resource "local_file" "numbered" {
  count    = 3
  filename = "${path.module}/file-${count.index}.txt"
  content  = "index=${count.index}\n"
}
```

Stable meaningful keys ke liye `for_each`:

```hcl
resource "local_file" "environment" {
  for_each = toset(["dev", "test", "prod"])
  filename = "${path.module}/${each.key}.txt"
  content  = "environment=${each.key}\n"
}
```

Ek block mein `count` aur `for_each` dono use nahi hote.

## 13. Lifecycle rules

```hcl
lifecycle {
  create_before_destroy = true
  prevent_destroy       = true
}
```

- `create_before_destroy` replacement mein pehle naya object banane ki koshish karta hai;
- `prevent_destroy` destruction wali plan reject karta hai jab rule present ho;
- `ignore_changes` selected attributes ke changes ignore karta hai;
- `replace_triggered_by` referenced change par replacement trigger kar sakta hai.

`prevent_destroy` backup ka replacement nahi aur `ignore_changes` careless use se important drift chhup sakti hai.

## 14. Terraform state

State Terraform resource address ko real object se map karti hai.

Default files:

```text
terraform.tfstate
terraform.tfstate.backup
```

Rules:

- state JSON manually edit na karein;
- state Git mein commit na karein;
- state ko sensitive samjhein;
- supported changes ke liye `terraform state` commands use karein;
- access control aur backup rakhein;
- ek waqt mein ek authorized writer ho.

Commands:

```bash
terraform state list
terraform state show RESOURCE_ADDRESS
terraform show
terraform state pull
```

`state push` aur `force-unlock` high-risk recovery commands hain. Exact understanding aur authorization ke baghair use na karein.

## 15. Backend, remote state aur locking

Backend decide karta hai state kahan store hogi. Remote backend teamwork ke liye:

- shared state;
- encryption aur access control;
- versioning/recovery;
- supported ho to state locking;
- centralized collaboration provide kar sakta hai.

Locking concurrent writers ko state corrupt karne se bachati hai. Har backend locking support nahi karta.

Lock error par pehle check karein koi valid run active to nahi. Legitimate lock ko `-lock=false` se bypass na karein. `force-unlock` sirf apni confirmed stale lock par exact lock ID ke saath use karein.

## 16. Modules

Har Terraform directory module hai. Jis directory mein command run hoti hai woh root module hai; call hone wala module child module hai.

```hcl
module "web" {
  source = "./modules/web"

  environment    = var.environment
  instance_count = 2
}

output "web_ids" {
  value = module.web.instance_ids
}
```

Module structure:

```text
modules/web/
├── main.tf
├── variables.tf
├── outputs.tf
├── versions.tf
└── README.md
```

Module focused, documented, validated aur versioned hona chahiye.

## 17. Workspaces

CLI workspaces same configuration ke separate state instances dete hain:

```bash
terraform workspace list
terraform workspace new dev
terraform workspace select dev
terraform workspace show
```

Workspace complete security boundary nahi. Strong isolation ke liye separate accounts, identities, directories, backends aur pipelines zyada clear ho sakte hain.

## 18. Drift

Drift tab hoti hai jab real infrastructure configuration/state se different ho jaye.

```bash
terraform plan
terraform plan -refresh-only
```

Drift ko blindly accept na karein. Pehle decide karein approved intent code mein hai ya remote change mein.

## 19. Import

Import existing object ko Terraform resource address se associate karta hai.

```hcl
import {
  to = aws_s3_bucket.logs
  id = "existing-log-bucket"
}
```

Safe steps:

1. state backup;
2. resource configuration likhein;
3. backend aur target verify karein;
4. object import karein;
5. `terraform plan` run karein;
6. configuration ko approved reality ke mutabiq adjust karein;
7. review aur commit karein.

## 20. Security

- credentials hard-code na karein;
- short-lived workload identity use karein;
- state, plans, logs, variables aur outputs protect karein;
- provider credentials least privilege hon;
- provider/module source aur versions review karein;
- pull request aur controlled apply approval use karein;
- production apply permission limited rakhein;
- audit logs aur backups preserve karein.

```hcl
variable "api_token" {
  type      = string
  sensitive = true
}
```

`sensitive` display ko hide karta hai, state se value remove nahi karta.

## 21. Troubleshooting

Initialization issue:

```bash
terraform init
terraform providers
terraform version
```

Network, registry source, version constraints, lock file, proxy aur credentials check karein.

Validation:

```bash
terraform fmt -check -recursive
terraform validate
```

Unexpected replacement par changed attribute, provider docs, drift, address change, `count` index, alias aur lifecycle check karein.

Debug:

```bash
TF_LOG=DEBUG terraform plan
unset TF_LOG
```

Debug logs mein secrets ho sakte hain.

## 22. Safe production workflow

1. Repository, directory, backend, workspace, account aur region verify karein.
2. Feature branch mein code update karein.
3. Format, validate, lint, policy aur security checks run karein.
4. Controlled credentials se plan banayen.
5. Har create, update, replacement aur destroy review karein.
6. Required approval lein.
7. Approved saved plan controlled pipeline se apply karein.
8. Infrastructure health, outputs, monitoring aur state verify karein.
9. Result document karein.

Routine `-target` use avoid karein; yeh exceptional recovery ya focused operation ke liye hai.

## 23. Mini lab

`versions.tf`:

```hcl
terraform {
  required_version = ">= 1.5"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
```

`variables.tf`:

```hcl
variable "environment" {
  type    = string
  default = "dev"
}
```

`main.tf`:

```hcl
locals {
  files = toset(["web", "app", "db"])
}

resource "local_file" "service" {
  for_each = local.files
  filename = "${path.module}/generated/${each.key}.conf"
  content  = "service=${each.key}\nenvironment=${var.environment}\n"
}
```

`outputs.tf`:

```hcl
output "generated_files" {
  value = sort([for file in local_file.service : file.filename])
}
```

Workflow:

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
terraform output
terraform state list
```

Cleanup:

```bash
terraform plan -destroy -out=destroy.tfplan
terraform show destroy.tfplan
terraform apply destroy.tfplan
```

Dedicated lab directory use karein kyun ke local provider managed files destroy karega.

## Interview quick review

1. Terraform declarative IaC tool hai jo providers ke zariye resources manage karta hai.
2. `init` prepare, `fmt` format, `validate` check, `plan` preview aur `apply` execute karta hai.
3. Resource manage hota hai; data source read hota hai.
4. State addresses ko real objects se map karti hai aur sensitive ho sakti hai.
5. Backend state store karta hai aur supported ho to locking provide karta hai.
6. Reference implicit dependency banata hai; `depends_on` sirf zarurat par.
7. `count` numeric index aur `for_each` stable key use karta hai.
8. Module reusable configuration package hai.
9. `sensitive` value state se remove nahi karta.
10. Apply/destroy se pehle plan aur target verify karna zaroori hai.

