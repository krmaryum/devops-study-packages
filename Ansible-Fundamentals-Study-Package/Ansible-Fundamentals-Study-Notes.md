# Ansible Fundamentals — Study Notes

## Learning objectives

After completing this module, you should be able to:

- explain what Ansible is and where Linux administrators use it;
- identify the control node, managed nodes, inventory, modules, tasks, plays, and playbooks;
- configure SSH access and an inventory;
- run ad hoc commands and basic playbooks;
- use variables, facts, conditions, loops, handlers, templates, tags, roles, and Vault;
- validate and troubleshoot common Ansible problems;
- apply basic production-safety practices.

## 1. What is Ansible?

Ansible is an open-source automation tool used for configuration management, application deployment, provisioning, orchestration, and routine administration. Instead of logging in to many servers and repeating the same commands, an administrator describes the required state and lets Ansible apply it consistently.

Common Linux administrator use cases include:

- installing and updating packages;
- creating users and groups;
- copying configuration files;
- starting and enabling services;
- patching groups of servers;
- applying security settings;
- collecting system information;
- deploying applications;
- performing repeatable health checks.

## 2. Why administrators use Ansible

- **Agentless for normal POSIX management:** Ansible usually connects over SSH. An Ansible agent is not normally installed on Linux managed nodes.
- **Readable automation:** Playbooks are written in YAML.
- **Idempotent design:** Many modules make a change only when the current state differs from the requested state.
- **Repeatable:** The same automation can be tested and run again.
- **Scalable:** One control node can target many hosts and groups.
- **Reusable:** Roles and collections help organize and share automation.

> Idempotence does not mean that every command is automatically safe to repeat. Prefer purpose-built modules over `shell` or `command` when a suitable module exists.

## 3. Core architecture

| Component | Meaning |
|---|---|
| Control node | System where Ansible is installed and commands/playbooks are started |
| Managed node | Target server or device controlled by Ansible |
| Inventory | List of managed hosts, groups, and related variables |
| Plugin | Code that extends Ansible behavior, such as connection or lookup plugins |
| Module | Unit of work, such as package, user, file, copy, or service management |
| Task | One call to a module with arguments |
| Play | Maps an ordered list of tasks to selected hosts |
| Playbook | YAML file containing one or more plays |
| Collection | Distributed package of modules, plugins, roles, and related content |
| Role | Standard directory structure for reusable tasks, handlers, defaults, files, templates, and variables |

### Basic workflow

1. An administrator runs Ansible on the control node.
2. Ansible reads configuration, inventory, and the playbook or ad hoc command.
3. A host pattern selects managed nodes.
4. Ansible connects—normally through SSH for Linux.
5. Modules perform tasks on the managed nodes.
6. Ansible reports results such as `ok`, `changed`, `unreachable`, or `failed`.

## 4. Requirements and installation

For normal Linux management, the control node needs Ansible and network access to the targets. A managed Linux node usually needs an SSH-accessible account, an interactive POSIX shell, and Python suitable for the modules being used. Some modules and network devices have different requirements.

Check installation:

```bash
ansible --version
ansible-playbook --version
```

Examples of distribution packages:

```bash
# RHEL-family systems when the package is available
sudo dnf install ansible-core

# Ubuntu/Debian package example
sudo apt update
sudo apt install ansible
```

Package versions vary by distribution. For a current or isolated installation, follow the official installation guide and consider `pipx`.

## 5. SSH preparation

Generate a key on the control node if needed:

```bash
ssh-keygen -t ed25519
```

Copy the public key to a lab target:

```bash
ssh-copy-id admin@192.168.56.11
```

Test SSH before blaming Ansible:

```bash
ssh admin@192.168.56.11
```

For privileged tasks, the remote account normally needs permitted `sudo` access. Use `become: true` in the play instead of logging in directly as root.

## 6. Inventory

An inventory defines managed nodes and groups. It may be static (INI or YAML) or dynamic (for example, from a cloud inventory plugin).

### INI inventory example

```ini
[web]
web01 ansible_host=192.168.56.11
web02 ansible_host=192.168.56.12

[db]
db01 ansible_host=192.168.56.21

[linux:children]
web
db

[linux:vars]
ansible_user=admin
```

Inspect and validate it:

```bash
ansible-inventory -i inventory.ini --graph
ansible-inventory -i inventory.ini --list
```

Host patterns choose targets:

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
ansible web -i inventory.ini -m ansible.builtin.ping
ansible 'web:!web02' -i inventory.ini -m ansible.builtin.ping
```

Quote patterns containing shell-sensitive characters such as `!`.

## 7. Configuration file

An `ansible.cfg` file can set project defaults:

```ini
[defaults]
inventory = ./inventory.ini
remote_user = admin
host_key_checking = True
retry_files_enabled = False

[privilege_escalation]
become = True
become_method = sudo
```

Useful inspection commands:

```bash
ansible-config dump --only-changed
ansible-config view
```

Keep host-key checking enabled for real environments. Disabling it may be convenient in a disposable lab but weakens protection against connecting to an unexpected host.

## 8. Ad hoc commands

An ad hoc command performs a quick, one-time task:

```bash
ansible web -i inventory.ini -m ansible.builtin.ping
ansible all -i inventory.ini -m ansible.builtin.command -a 'uptime'
ansible web -i inventory.ini -b -m ansible.builtin.package -a 'name=httpd state=present'
ansible web -i inventory.ini -b -m ansible.builtin.service -a 'name=httpd state=started enabled=true'
```

Important options:

| Option | Purpose |
|---|---|
| `-i` | Select inventory |
| `-m` | Select module |
| `-a` | Supply module arguments |
| `-b` / `--become` | Use privilege escalation |
| `-K` | Ask for become password |
| `-u` | Select remote user |
| `-l` / `--limit` | Further restrict targeted hosts |
| `-v`, `-vv`, `-vvv` | Increase diagnostic detail |

`ansible.builtin.ping` is not ICMP ping. It tests whether Ansible can connect and execute a small module successfully.

## 9. First playbook

```yaml
---
- name: Configure Apache web servers
  hosts: web
  become: true

  tasks:
    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Publish home page
      ansible.builtin.copy:
        content: "Managed by Ansible\n"
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: "0644"

    - name: Start and enable Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true
```

Validate and run:

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check --diff
ansible-playbook -i inventory.ini site.yml
```

Check mode predicts changes when supported; it is not a guarantee because module support varies. `--diff` may expose file content, so handle sensitive output carefully.

## 10. YAML essentials

- Indentation uses spaces, not tabs.
- Lists begin with `-`.
- Dictionaries use `key: value`.
- Quote file modes such as `"0644"`.
- Begin documents with `---` by convention.
- Correct indentation represents structure.

## 11. Variables and precedence

Variables prevent repeated hard-coded values:

```yaml
- name: Install selected package
  hosts: web
  become: true
  vars:
    web_package: httpd
  tasks:
    - name: Ensure package is installed
      ansible.builtin.package:
        name: "{{ web_package }}"
        state: present
```

Common locations include play variables, role defaults and vars, inventory variables, `group_vars/`, `host_vars/`, registered results, facts, and extra variables. Precedence has many levels; avoid defining the same variable in many places. Extra variables supplied with `-e` have very high precedence.

## 12. Facts, registered results, and debug

Facts describe managed nodes and are normally gathered at the start of a play:

```yaml
- name: Show operating system
  ansible.builtin.debug:
    msg: "{{ inventory_hostname }} runs {{ ansible_facts.distribution }}"
```

Register module output:

```yaml
- name: Read uptime
  ansible.builtin.command: uptime
  register: uptime_result
  changed_when: false

- name: Display uptime
  ansible.builtin.debug:
    var: uptime_result.stdout
```

## 13. Conditions and loops

```yaml
- name: Install Apache on Red Hat family
  ansible.builtin.dnf:
    name: httpd
    state: present
  when: ansible_facts.os_family == "RedHat"

- name: Create support groups
  ansible.builtin.group:
    name: "{{ item }}"
    state: present
  loop:
    - operations
    - developers
```

Do not wrap a complete `when` expression in `{{ }}`. The condition is already evaluated as an expression.

## 14. Handlers and notifications

A handler normally runs only when a notifying task reports a change. It runs once at the end of the relevant play section even if notified multiple times.

```yaml
tasks:
  - name: Install web configuration
    ansible.builtin.template:
      src: httpd.conf.j2
      dest: /etc/httpd/conf/httpd.conf
      mode: "0644"
    notify: Restart Apache

handlers:
  - name: Restart Apache
    ansible.builtin.service:
      name: httpd
      state: restarted
```

This avoids unnecessary service restarts when the configuration is unchanged.

## 15. Templates

The `template` module renders a Jinja template on the control node and transfers the result to the managed node.

`templates/app.conf.j2`:

```jinja2
server_name={{ inventory_hostname }}
environment={{ environment_name }}
```

Task:

```yaml
- name: Render application configuration
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/myapp/app.conf
    owner: root
    group: root
    mode: "0640"
  notify: Restart myapp
```

## 16. Tags

Tags let you select parts of a playbook:

```yaml
- name: Install package
  ansible.builtin.package:
    name: httpd
    state: present
  tags: [packages, web]
```

```bash
ansible-playbook site.yml --list-tags
ansible-playbook site.yml --tags packages
ansible-playbook site.yml --skip-tags web
```

## 17. Roles and collections

Create a role skeleton:

```bash
ansible-galaxy role init roles/webserver
```

Typical role structure:

```text
roles/webserver/
├── defaults/main.yml
├── files/
├── handlers/main.yml
├── meta/main.yml
├── tasks/main.yml
├── templates/
└── vars/main.yml
```

Collections use fully qualified collection names (FQCNs), such as `ansible.builtin.copy`. Install a required collection only from a trusted source and pin versions in a requirements file when reproducibility matters.

## 18. Secrets with Ansible Vault

Vault encrypts data at rest, such as a variables file:

```bash
ansible-vault create group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml
ansible-vault view group_vars/all/vault.yml
ansible-playbook site.yml --ask-vault-pass
```

Vault does not automatically hide secret values after decryption during execution. Use `no_log: true` on tasks that could print sensitive data, protect vault passwords, and do not commit plaintext secrets.

## 19. Useful validation and troubleshooting

```bash
ansible-inventory -i inventory.ini --graph
ansible all -i inventory.ini -m ansible.builtin.ping
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --list-hosts
ansible-playbook site.yml --list-tasks
ansible-playbook site.yml --check --diff
ansible-playbook site.yml -vvv
ansible-doc ansible.builtin.copy
```

| Symptom | Likely check |
|---|---|
| `UNREACHABLE` | DNS/IP, routing, firewall, SSH port, key, username, host key |
| Permission denied | SSH identity, remote user, sudo policy, `become` settings |
| Module/Python error | Managed-node Python/interpreter and module requirements |
| YAML syntax error | Spacing, list markers, colons, quoting, indentation |
| Wrong hosts changed | Inventory source, host pattern, `--limit`, and `--list-hosts` |
| Variable undefined | Spelling, scope, inventory vars, `group_vars`, `host_vars` |
| Service name wrong | OS family and distribution package/service names |

## 20. Production safety checklist

Before a production run:

1. Store playbooks in version control and require review.
2. Use meaningful task names and fully qualified module names.
3. Test with representative non-production hosts.
4. Validate inventory and preview targets with `--list-hosts`.
5. Run `--syntax-check`, then `--check --diff` where appropriate.
6. Limit the first run to one canary host with `--limit`.
7. Use `serial` for controlled rolling changes when suitable.
8. Back up critical data and prepare a rollback plan.
9. Protect secrets with Vault or an approved secret system and use `no_log` carefully.
10. Review the recap and verify application health after the run.

## 21. Mini hands-on lab

### Goal

Use a control node to manage one or more disposable Linux targets.

### Project structure

```text
ansible-lab/
├── ansible.cfg
├── inventory.ini
└── site.yml
```

### Playbook

```yaml
---
- name: Baseline Linux lab hosts
  hosts: linux
  become: true

  vars:
    admin_group: operations

  tasks:
    - name: Create administration group
      ansible.builtin.group:
        name: "{{ admin_group }}"
        state: present

    - name: Install useful packages
      ansible.builtin.package:
        name:
          - curl
          - vim
        state: present

    - name: Add managed message
      ansible.builtin.copy:
        content: "Managed by Ansible\n"
        dest: /etc/ansible-managed
        owner: root
        group: root
        mode: "0644"
```

### Safe execution sequence

```bash
ansible-inventory --graph
ansible linux -m ansible.builtin.ping
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
ansible-playbook site.yml
```

On the second normal run, idempotent tasks should generally report `ok` rather than `changed` because the requested state already exists.

## 22. Interview quick review

**What is Ansible?**  
An agentless automation engine commonly used for configuration management, provisioning, deployments, orchestration, and administration.

**What is inventory?**  
A source that defines managed hosts, groups, and related variables.

**Ad hoc command versus playbook?**  
An ad hoc command is useful for a quick one-time operation. A playbook records repeatable, reviewable automation.

**What is idempotence?**  
Running the same desired-state automation repeatedly should not create unnecessary changes once the target is compliant.

**What is a handler?**  
A task triggered by notification, often used to restart a service only after its configuration changes.

**What is `become`?**  
Privilege escalation, commonly through `sudo` on Linux.

**What is the difference between `copy` and `template`?**  
`copy` transfers static content or files; `template` renders Jinja expressions before installing the result.

**Why prefer modules over `shell`?**  
Purpose-built modules understand resources and desired state, usually offering clearer parameters, better change reporting, and safer repeatability.

## 23. Command cheat sheet

```bash
ansible --version
ansible-config dump --only-changed
ansible-inventory -i inventory.ini --graph
ansible all -i inventory.ini -m ansible.builtin.ping
ansible all -i inventory.ini -m ansible.builtin.setup
ansible-doc ansible.builtin.service
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check --diff
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible-playbook -i inventory.ini site.yml --limit web01
ansible-playbook -i inventory.ini site.yml --tags packages
ansible-playbook -i inventory.ini site.yml -vvv
```

## Official references

- [Getting started with Ansible](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html)
- [Installing Ansible](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html)
- [How to build your inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html)
- [Patterns: targeting hosts and groups](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_patterns.html)
- [Introduction to ad hoc commands](https://docs.ansible.com/projects/ansible/latest/command_guide/intro_adhoc.html)
- [Ansible playbooks](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)
- [Roles](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html)

