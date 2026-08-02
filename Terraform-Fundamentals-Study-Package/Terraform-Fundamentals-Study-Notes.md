# Terraform Fundamentals — Study Notes

## Learning objectives

After completing this module, you should be able to:

- explain Infrastructure as Code and Terraform's purpose;
- understand providers, resources, data sources, variables, locals, and outputs;
- use the core Terraform CLI workflow;
- read and write basic HCL configuration;
- explain state, backends, locking, drift, and sensitive data risks;
- use modules, expressions, dependencies, `count`, `for_each`, and lifecycle rules;
- import existing infrastructure safely;
- follow production-minded validation, review, security, and troubleshooting practices.

## 1. Infrastructure as Code

Infrastructure as Code (IaC) means defining infrastructure in version-controlled configuration rather than creating everything manually.

Benefits include:

- repeatable environments;
- reviewable changes through pull requests;
- reusable modules and standards;
- easier testing and automation;
- reduced manual configuration drift;
- documented infrastructure intent;
- consistent development, test, and production patterns.

IaC does not remove operational risk. A configuration can consistently create the wrong infrastructure, so peer review, testing, access control, backups, and change management remain essential.

## 2. What is Terraform?

Terraform is a declarative Infrastructure as Code tool. You describe the desired infrastructure using Terraform configuration. Terraform communicates with provider APIs, compares configuration with state and remote objects, creates an execution plan, and applies approved changes.

Terraform can manage:

- cloud infrastructure;
- networking and DNS;
- identity and access resources;
- Kubernetes and SaaS objects;
- monitoring integrations;
- local files and many other API-managed resources.

## 3. Declarative model and reconciliation

In a declarative model, you describe the desired result, not every API call required to reach it.

```text
Configuration + State + Provider refresh
                 ↓
            Execution plan
                 ↓
             API changes
                 ↓
            Updated state
```

Terraform builds a dependency graph and can operate on independent resources in parallel. Dependencies are usually inferred from references.

## 4. Terraform architecture and components

| Component | Purpose |
|---|---|
| Terraform CLI | Reads configuration and runs the workflow |
| Configuration | `.tf` files written in Terraform language/HCL syntax |
| Provider | Plugin that communicates with an external platform API |
| Resource | Infrastructure object Terraform creates or manages |
| Data source | Reads information without managing its lifecycle |
| State | Maps resource addresses to real remote objects and stores metadata |
| Backend | Determines where state is stored and may provide locking |
| Module | Directory containing reusable Terraform configuration |
| Registry | Publishes providers and modules |
| Lock file | Records selected provider versions and checksums |

Providers are versioned separately from Terraform. Declare compatible provider constraints and commit `.terraform.lock.hcl` so teams and automation use consistent selections.

## 5. Install and verify Terraform

Use HashiCorp's supported installation instructions for your operating system. Verify the CLI:

```bash
terraform version
terraform -help
terraform -help plan
```

Do not download unofficial binaries. In production, validate source, signatures, checksums, and your organization's approved version.

## 6. Basic project structure

Terraform loads `.tf` files in the current working directory as one root module. Filenames help humans organize the code; Terraform evaluates the configuration together.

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

Do not commit:

- `.terraform/` provider and module cache;
- `*.tfstate` and state backups;
- saved plans that may contain sensitive data;
- real secret-bearing `.tfvars` files;
- crash logs or credential files.

## 7. HCL block structure

Example:

```hcl
resource "local_file" "welcome" {
  filename = "${path.module}/welcome.txt"
  content  = "Managed by Terraform\n"
}
```

| Part | Example | Meaning |
|---|---|---|
| Block type | `resource` | Kind of configuration block |
| Resource type | `local_file` | Provider-defined object type |
| Local name | `welcome` | Name used inside the module |
| Argument | `filename` | Input to the resource |
| Expression | `${path.module}/...` | Computes a value |

Resource address:

```text
local_file.welcome
```

## 8. Terraform and provider requirements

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

Version constraints communicate compatibility. Avoid leaving production provider versions completely unconstrained.

After `terraform init`, the dependency lock file records the selected provider version and checksums. Commit it for root modules.

## 9. Providers

A provider translates Terraform operations into API requests.

Cloud example:

```hcl
provider "aws" {
  region = var.aws_region
}
```

Provider credentials should usually come from an approved identity mechanism, environment, workload identity, or credential store—not hard-coded values in `.tf` files.

Provider aliases support multiple configurations:

```hcl
provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

resource "aws_s3_bucket" "logs" {
  provider = aws.west
  bucket   = var.log_bucket_name
}
```

## 10. Resources and data sources

Resource:

```hcl
resource "local_file" "config" {
  filename = "${path.module}/app.conf"
  content  = "environment=${var.environment}\n"
}
```

Data source:

```hcl
data "local_file" "existing" {
  filename = "${path.module}/input.txt"
}
```

A resource declares an object Terraform manages. A data source reads an existing object or value. Always check the provider's versioned documentation for supported arguments and behavior.

## 11. Input variables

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
- `list(type)`, `set(type)`, `map(type)`;
- `object({...})`, `tuple([...])`.

Variable values can come from:

- defaults;
- interactive prompts;
- `terraform.tfvars` or `*.auto.tfvars`;
- `-var` and `-var-file`;
- environment variables such as `TF_VAR_environment`.

Do not pass secrets on command lines when they may appear in shell history or process listings.

## 12. Local values

Locals give names to expressions and reduce repetition:

```hcl
locals {
  common_tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
  name_prefix = "training-${var.environment}"
}
```

Reference a local with `local.name_prefix`.

## 13. Output values

```hcl
output "file_path" {
  description = "Generated file path"
  value       = local_file.config.filename
}
```

Commands:

```bash
terraform output
terraform output file_path
terraform output -json
```

`sensitive = true` hides an output in normal CLI display, but sensitive values can still exist in state. Protect the state and any generated JSON or plan artifacts.

## 14. Core workflow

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

Prepares the working directory, initializes the backend, downloads providers and modules, and updates dependency selections according to command options and constraints.

Run it when starting a project or after relevant provider, module, or backend changes.

### `terraform fmt`

Rewrites configuration into Terraform's standard style.

```bash
terraform fmt -check -recursive
terraform fmt -recursive
```

### `terraform validate`

Checks syntax and internal consistency. It requires an initialized directory but does not validate remote APIs or a particular runtime plan.

```bash
terraform init -backend=false
terraform validate
```

### `terraform plan`

Creates a proposed set of changes. Common action symbols include:

```text
+ create
~ update in place
- destroy
-/+ replace
```

Save a reviewed plan when you want `apply` to execute that exact plan:

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

Treat plan files as sensitive artifacts.

### `terraform apply`

Executes a saved plan or, without one, creates a new plan and requests approval. Use `-auto-approve` only within a properly controlled automated workflow.

### `terraform destroy`

Creates and applies a destroy plan for all resources in the current state:

```bash
terraform plan -destroy -out=destroy.tfplan
terraform show destroy.tfplan
terraform apply destroy.tfplan
```

Destruction can be irreversible. Confirm the backend, workspace, account, region, state, and plan scope first.

## 15. References and dependency graph

Terraform infers dependencies when one resource references another:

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

Use `depends_on` only for a real dependency Terraform cannot infer from expressions:

```hcl
depends_on = [local_file.first]
```

Excessive explicit dependencies reduce parallelism and can produce unnecessarily conservative plans.

## 16. `count` and `for_each`

`count` is suitable for nearly identical instances indexed by number:

```hcl
resource "local_file" "numbered" {
  count    = 3
  filename = "${path.module}/file-${count.index}.txt"
  content  = "index=${count.index}\n"
}
```

`for_each` is suitable when instances have stable meaningful keys:

```hcl
resource "local_file" "environment" {
  for_each = toset(["dev", "test", "prod"])
  filename = "${path.module}/${each.key}.txt"
  content  = "environment=${each.key}\n"
}
```

Addresses:

```text
local_file.numbered[0]
local_file.environment["prod"]
```

Do not use both `count` and `for_each` in the same block.

## 17. Expressions and functions

Terraform expressions can use:

- references;
- conditional expressions;
- `for` expressions;
- splat expressions;
- string templates;
- built-in functions.

Examples:

```hcl
upper(var.environment)
length(var.server_names)
merge(local.common_tags, { Owner = var.owner })
var.environment == "prod" ? 3 : 1
[for name in var.server_names : upper(name)]
```

Use the interactive console for expression testing:

```bash
terraform console
```

## 18. Lifecycle rules

```hcl
resource "example_resource" "main" {
  # provider-specific arguments

  lifecycle {
    create_before_destroy = true
    prevent_destroy       = true
  }
}
```

Common lifecycle rules:

- `create_before_destroy` attempts replacement creation before deletion;
- `prevent_destroy` rejects plans that would destroy the resource while the rule remains;
- `ignore_changes` tells Terraform not to propose updates for selected managed attributes;
- `replace_triggered_by` can force replacement when referenced managed objects or attributes change.

Lifecycle rules are not substitutes for backups, policy controls, or review. `ignore_changes` can hide meaningful drift if used carelessly.

## 19. State

Terraform state maps resource addresses in configuration to real infrastructure objects and stores metadata needed for planning.

Default local files:

```text
terraform.tfstate
terraform.tfstate.backup
```

Important rules:

- never edit state JSON manually;
- never commit state to Git;
- treat state as sensitive because values and secrets may appear in it;
- use `terraform state` commands for supported state operations;
- back up and control access to state;
- ensure only one authorized writer operates on a state at a time.

Useful commands:

```bash
terraform state list
terraform state show RESOURCE_ADDRESS
terraform show
terraform show -json
terraform state pull
```

`terraform state push` and `terraform force-unlock` are high-risk recovery operations. Use them only with exact understanding, backups, and authorization.

## 20. Backends, remote state, and locking

A backend determines where Terraform stores state and how operations interact with it.

Local state is simple for learning but unsuitable for most team workflows. A properly configured remote backend can provide:

- shared state access;
- encryption and access controls;
- versioning and recovery features;
- state locking when supported;
- centralized collaboration.

State locking prevents concurrent writers from corrupting state. Terraform automatically attempts locking for operations that write state when the backend supports it.

Backend example shape:

```hcl
terraform {
  backend "s3" {
    bucket = "example-terraform-state"
    key    = "network/dev.tfstate"
    region = "us-east-1"
  }
}
```

Backend capabilities and locking behavior vary. Follow the current official documentation for the selected backend.

## 21. Modules

Every Terraform configuration directory is a module. The directory where you run Terraform is the root module. A module called from another module is a child module.

```hcl
module "web" {
  source = "./modules/web"

  environment = var.environment
  instance_count = 2
}

output "web_ids" {
  value = module.web.instance_ids
}
```

A reusable module should commonly include:

```text
modules/web/
├── main.tf
├── variables.tf
├── outputs.tf
├── versions.tf
└── README.md
```

Good module practices:

- define a focused responsibility;
- document inputs, outputs, assumptions, and examples;
- declare provider requirements without embedding ordinary provider configurations in shared child modules;
- validate inputs;
- avoid unnecessary complexity;
- version published modules.

## 22. Workspaces and environment separation

CLI workspaces provide separate state instances for the same configuration:

```bash
terraform workspace list
terraform workspace new dev
terraform workspace select dev
terraform workspace show
```

Workspaces are not a complete security boundary. Separate directories, backends, accounts/subscriptions, identities, and pipelines are often clearer for strongly isolated environments.

Never assume the selected workspace; verify it before planning or applying.

## 23. Drift and refresh

Drift occurs when real infrastructure differs from configuration and recorded state, often because of manual changes or external automation.

```bash
terraform plan
terraform plan -refresh-only
```

A normal plan refreshes remote object data and proposes changes to reach configuration. Refresh-only mode reviews changes needed to update state and outputs without changing remote objects.

Do not accept drift blindly. Determine whether configuration or infrastructure represents the approved intent.

## 24. Import existing infrastructure

Import associates an existing remote object with a Terraform resource address. Import does not automatically guarantee that your written configuration matches every remote setting.

Configuration-driven import example:

```hcl
import {
  to = aws_s3_bucket.logs
  id = "existing-log-bucket"
}
```

Safe import workflow:

1. back up state;
2. write the resource configuration;
3. confirm the correct backend and target identity;
4. import the remote object;
5. run `terraform plan`;
6. adjust configuration until the plan matches approved intent;
7. review and commit the code.

## 25. Moving and removing resource addresses

When refactoring, use a `moved` block to tell Terraform an address changed:

```hcl
moved {
  from = local_file.old_name
  to   = local_file.new_name
}
```

This can prevent Terraform from destroying and recreating an unchanged object solely because its address changed.

State subcommands such as `terraform state mv` and `terraform state rm` alter Terraform's bindings. They do not behave like ordinary infrastructure deletion commands. Review their exact effect and back up state first.

## 26. Secrets and security

- never hard-code credentials in Terraform files;
- use short-lived workload identity where possible;
- protect state, plan files, logs, variable files, and outputs;
- mark variables and outputs `sensitive`, while understanding this does not remove values from state;
- use least-privilege provider credentials;
- constrain and review provider/module sources and versions;
- scan configuration and plans for security violations;
- require peer review and controlled apply permissions;
- separate plan permissions from production apply permissions;
- preserve audit logs and state backups.

Example sensitive variable:

```hcl
variable "api_token" {
  type      = string
  sensitive = true
}
```

## 27. Troubleshooting

### Provider or module will not initialize

```bash
terraform init
terraform providers
terraform version
```

Check network access, registry source, version constraints, lock-file selections, proxy settings, credentials, and platform compatibility.

### Validation fails

```bash
terraform fmt -check -recursive
terraform validate
```

Read the exact file, line, block, argument, and type error. Provider schemas define resource-specific arguments.

### Plan proposes unexpected replacement

Inspect the changed attributes and provider documentation. Some attributes cannot be updated in place. Also check address changes, `count` index shifts, provider aliases, lifecycle rules, and drift.

### State lock error

Determine whether another authorized run is active. Do not use `-lock=false` or `force-unlock` to bypass a legitimate writer. Force-unlock only your own stale lock using the exact lock ID after confirming no operation is active.

### Debug logs

```bash
TF_LOG=DEBUG terraform plan
```

Debug logs can contain sensitive data. Store and share them carefully, and unset the variable afterward:

```bash
unset TF_LOG
```

## 28. Safe production workflow

1. Confirm target repository, directory, backend, workspace, account, and region.
2. Update configuration in a feature branch.
3. Run formatting, validation, linting, policy, and security checks.
4. Generate a plan using controlled credentials.
5. Review every create, update, replacement, and destroy action.
6. Obtain required approval.
7. Apply the saved approved plan through the controlled pipeline.
8. Verify infrastructure health, outputs, monitoring, and state.
9. Record the result and recovery information.

Avoid routine `-target` use. It is intended for exceptional recovery or focused operations and can produce an incomplete view of changes.

## 29. Practical mini lab — local provider

This lab creates local files only, making it suitable for Terraform workflow practice.

### Create `versions.tf`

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

### Create `variables.tf`

```hcl
variable "environment" {
  type        = string
  description = "Lab environment name"
  default     = "dev"
}
```

### Create `main.tf`

```hcl
locals {
  files = toset(["web", "app", "db"])
}

resource "local_file" "service" {
  for_each = local.files

  filename = "${path.module}/generated/${each.key}.conf"
  content  = <<-EOT
    service=${each.key}
    environment=${var.environment}
    managed_by=terraform
  EOT
}
```

### Create `outputs.tf`

```hcl
output "generated_files" {
  value = sort([for file in local_file.service : file.filename])
}
```

### Run the workflow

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

Inspect the generated files, change `environment`, create and review another plan, then clean up safely:

```bash
terraform plan -destroy -out=destroy.tfplan
terraform show destroy.tfplan
terraform apply destroy.tfplan
```

The local provider deletes files it manages during destroy. Use a dedicated lab directory.

## 30. Interview quick review

1. Terraform is declarative IaC that manages objects through providers.
2. `init` prepares the directory; `fmt` formats; `validate` checks configuration; `plan` previews; `apply` executes.
3. A resource is managed; a data source is read.
4. State maps Terraform addresses to remote objects and can contain sensitive data.
5. Backends store state and may provide locking.
6. Remote state supports collaboration but requires encryption, access control, recovery, and locking.
7. References create implicit dependencies; use `depends_on` only when needed.
8. `count` uses numeric indices; `for_each` uses stable keys.
9. Modules package reusable configuration with inputs and outputs.
10. Always review the plan and verify the target before apply or destroy.

## Official references

- [Terraform CLI commands](https://developer.hashicorp.com/terraform/cli/commands)
- [Terraform configuration language](https://developer.hashicorp.com/terraform/language)
- [Providers](https://developer.hashicorp.com/terraform/language/providers)
- [Resources](https://developer.hashicorp.com/terraform/language/resources)
- [Modules](https://developer.hashicorp.com/terraform/language/modules/configuration)
- [State](https://developer.hashicorp.com/terraform/language/state)
- [Backends and locking](https://developer.hashicorp.com/terraform/language/state/backends)

