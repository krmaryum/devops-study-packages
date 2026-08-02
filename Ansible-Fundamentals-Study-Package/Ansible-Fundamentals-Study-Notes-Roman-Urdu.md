# Ansible Fundamentals — Roman Urdu Study Notes

## Learning objectives

Is module ke baad aap:

- Ansible ka purpose aur Linux administration mein us ka use samajh saken ge;
- control node, managed node, inventory, module, task, play aur playbook identify kar saken ge;
- SSH access aur inventory configure kar saken ge;
- ad hoc commands aur basic playbooks chala saken ge;
- variables, facts, conditions, loops, handlers, templates, roles aur Vault samajh saken ge;
- common errors troubleshoot aur production run ko safely plan kar saken ge.

## 1. Ansible kya hai?

Ansible ek open-source automation tool hai. Is ki madad se hum bohat se servers par repeat hone wale kaam ek consistent tareeqe se kar sakte hain.

Common use cases:

- packages install ya update karna;
- users aur groups banana;
- configuration files copy ya generate karna;
- services start aur enable karna;
- server patching karna;
- security settings apply karna;
- applications deploy karna;
- health checks aur information collection automate karna.

Ansible normal Linux management ke liye aam tor par **agentless** hota hai. Control node se SSH ke zariye managed nodes par connect hota hai.

## 2. Ansible ke faide

- YAML playbooks insaan ke liye parhna asaan hote hain.
- Ek hi automation multiple servers par chal sakti hai.
- Repeatable aur version-control friendly hoti hai.
- Purpose-built modules desired state manage karte hain.
- Roles aur collections automation ko reusable banate hain.

### Idempotence

Idempotence ka matlab hai ke agar desired state pehle se mojood ho to dobara run karne par unnecessary change na ho.

Misal: Package pehle se installed ho to task aam tor par `ok` report kare ga, `changed` nahi.

> Har `shell` ya `command` task automatically idempotent nahi hota. Jahan mumkin ho purpose-built module use karein.

## 3. Core architecture aur components

| Component | Roman Urdu mein matlab |
|---|---|
| Control node | Jahan Ansible installed hota aur commands/playbooks run hote hain |
| Managed node | Target server ya device jise Ansible manage karta hai |
| Inventory | Hosts, groups aur related variables ki list |
| Module | Ek specific kaam karne wala unit, jaise package ya service management |
| Task | Module aur us ke arguments ka ek step |
| Play | Selected hosts ke liye ordered tasks |
| Playbook | YAML file jismein ek ya zyada plays hote hain |
| Plugin | Connection, lookup ya doosra behavior extend karta hai |
| Role | Reusable standard directory structure |
| Collection | Modules, plugins, roles aur docs ka distributable package |

Workflow:

```text
Administrator → Control Node → Inventory + Playbook → SSH → Managed Nodes
```

## 4. Requirements aur installation

Control node par Ansible installed hona chahiye. Linux managed node ko aam tor par:

- network connectivity;
- SSH-accessible user;
- POSIX shell;
- modules ke liye suitable Python chahiye.

Check:

```bash
ansible --version
ansible-playbook --version
```

Examples:

```bash
sudo dnf install ansible-core

sudo apt update
sudo apt install ansible
```

Distribution packages ki versions different ho sakti hain. Current installation method ke liye official documentation check karein.

## 5. SSH preparation

Key banayein:

```bash
ssh-keygen -t ed25519
```

Target par key copy karein:

```bash
ssh-copy-id admin@192.168.56.11
```

Pehle normal SSH test karein:

```bash
ssh admin@192.168.56.11
```

Agar SSH khud kaam nahi kar raha to Ansible bhi connect nahi kare ga. Privileged tasks ke liye authorized `sudo` aur `become: true` use karein; direct root login avoid karein.

## 6. Inventory

Inventory managed hosts aur groups define karti hai.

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

Validate:

```bash
ansible-inventory -i inventory.ini --graph
ansible-inventory -i inventory.ini --list
```

Patterns se targets select hote hain:

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
ansible web -i inventory.ini -m ansible.builtin.ping
ansible 'web:!web02' -i inventory.ini -m ansible.builtin.ping
```

Shell-sensitive pattern ko quote karein.

## 7. `ansible.cfg`

```ini
[defaults]
inventory = ./inventory.ini
remote_user = admin
host_key_checking = True

[privilege_escalation]
become = True
become_method = sudo
```

Configuration inspect karein:

```bash
ansible-config dump --only-changed
ansible-config view
```

Production mein host-key checking enabled rakhna unexpected host se connection ke risk ko kam karta hai.

## 8. Ad hoc commands

Ad hoc command quick, one-time task ke liye useful hoti hai:

```bash
ansible web -i inventory.ini -m ansible.builtin.ping
ansible all -i inventory.ini -m ansible.builtin.command -a 'uptime'
ansible web -i inventory.ini -b \
  -m ansible.builtin.package -a 'name=httpd state=present'
```

| Option | Kaam |
|---|---|
| `-i` | Inventory select karta hai |
| `-m` | Module select karta hai |
| `-a` | Module arguments deta hai |
| `-b` | Privilege escalation use karta hai |
| `-K` | Become password poochta hai |
| `-u` | Remote user select karta hai |
| `--limit` | Hosts ko aur restrict karta hai |
| `-vvv` | Detailed troubleshooting output deta hai |

`ansible.builtin.ping` ICMP ping nahi; yeh login aur basic module execution test karta hai.

## 9. Pehla playbook

```yaml
---
- name: Configure web servers
  hosts: web
  become: true

  tasks:
    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Start and enable Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true
```

Run se pehle:

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check --diff
ansible-playbook -i inventory.ini site.yml
```

Check mode har module ke liye complete guarantee nahi hota. `--diff` sensitive content show kar sakta hai.

## 10. YAML basics

- Tabs nahi, spaces use karein.
- List item `-` se start hota hai.
- Dictionary `key: value` format mein hoti hai.
- File mode ko quote karein: `"0644"`.
- Indentation structure ko represent karti hai.

## 11. Variables, facts aur registered results

Variable:

```yaml
vars:
  web_package: httpd

tasks:
  - name: Install web package
    ansible.builtin.package:
      name: "{{ web_package }}"
      state: present
```

Fact target system ki discovered information hoti hai:

```yaml
- name: Show operating system
  ansible.builtin.debug:
    msg: "{{ inventory_hostname }} runs {{ ansible_facts.distribution }}"
```

Result register karein:

```yaml
- name: Read uptime
  ansible.builtin.command: uptime
  register: uptime_result
  changed_when: false

- ansible.builtin.debug:
    var: uptime_result.stdout
```

## 12. Conditions aur loops

```yaml
- name: Install on Red Hat family
  ansible.builtin.dnf:
    name: httpd
    state: present
  when: ansible_facts.os_family == "RedHat"

- name: Create groups
  ansible.builtin.group:
    name: "{{ item }}"
    state: present
  loop:
    - operations
    - developers
```

`when` expression ko complete `{{ }}` mein wrap na karein.

## 13. Handlers aur notifications

Handler tab run hota hai jab notifying task `changed` report kare:

```yaml
tasks:
  - name: Install configuration
    ansible.builtin.template:
      src: httpd.conf.j2
      dest: /etc/httpd/conf/httpd.conf
    notify: Restart Apache

handlers:
  - name: Restart Apache
    ansible.builtin.service:
      name: httpd
      state: restarted
```

Is se unchanged configuration par unnecessary restart avoid hota hai.

## 14. Templates, tags, roles aur collections

Template Jinja expressions render karta hai:

```jinja2
server_name={{ inventory_hostname }}
environment={{ environment_name }}
```

Tags selected tasks run karne dete hain:

```bash
ansible-playbook site.yml --tags packages
ansible-playbook site.yml --skip-tags web
```

Role skeleton:

```bash
ansible-galaxy role init roles/webserver
```

Role tasks, handlers, defaults, vars, files aur templates ko standard reusable structure mein rakhta hai. Collection modules, plugins, roles aur related content ka package hota hai.

## 15. Ansible Vault

Vault sensitive Ansible data ko at rest encrypt karta hai:

```bash
ansible-vault create group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml
ansible-vault view group_vars/all/vault.yml
ansible-playbook site.yml --ask-vault-pass
```

Vault execution ke dauran har output automatically hide nahi karta. Sensitive task par zarurat ke mutabiq `no_log: true` use karein aur plaintext secrets Git mein commit na karein.

## 16. Validation aur troubleshooting

```bash
ansible-inventory -i inventory.ini --graph
ansible all -i inventory.ini -m ansible.builtin.ping
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --list-hosts
ansible-playbook site.yml --check --diff
ansible-playbook site.yml -vvv
ansible-doc ansible.builtin.copy
```

| Problem | Kya check karein |
|---|---|
| `UNREACHABLE` | IP/DNS, network, firewall, SSH, user aur key |
| Permission denied | Remote user, identity, sudo aur `become` |
| Python/module error | Target Python aur module requirements |
| YAML error | Indentation, colon, list marker aur quoting |
| Wrong hosts | Inventory, pattern, `--limit`, `--list-hosts` |
| Undefined variable | Spelling, scope, `group_vars`, `host_vars` |
| Wrong service name | Distribution aur OS family |

## 17. Production safety checklist

1. Playbooks ko version control aur review mein rakhein.
2. Inventory aur `--list-hosts` se targets confirm karein.
3. `--syntax-check` run karein.
4. Test environment mein verify karein.
5. Jahan suitable ho `--check --diff` use karein.
6. Pehle canary host par `--limit` use karein.
7. Rolling changes ke liye `serial` consider karein.
8. Backup aur rollback plan ready rakhein.
9. Secrets protect karein.
10. Run ke baad recap aur application health verify karein.

## 18. Mini hands-on lab

```yaml
---
- name: Baseline Linux lab hosts
  hosts: linux
  become: true

  tasks:
    - name: Create operations group
      ansible.builtin.group:
        name: operations
        state: present

    - name: Install useful packages
      ansible.builtin.package:
        name:
          - curl
          - vim
        state: present

    - name: Add managed marker
      ansible.builtin.copy:
        content: "Managed by Ansible\n"
        dest: /etc/ansible-managed
        mode: "0644"
```

Run sequence:

```bash
ansible-inventory --graph
ansible linux -m ansible.builtin.ping
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
ansible-playbook site.yml
```

Second run mein idempotent tasks aam tor par `ok` report karein ge.

## 19. Interview quick review

**Inventory kya hai?**  
Managed hosts, groups aur related variables ka source.

**Ad hoc command aur playbook mein farq?**  
Ad hoc quick one-time task ke liye; playbook repeatable aur reviewable automation ke liye.

**Handler kya hai?**  
Notification se trigger hone wala task, jaise config change ke baad service restart.

**`become` kya hai?**  
Privilege escalation, Linux par aam tor par `sudo` ke zariye.

**`copy` aur `template` mein farq?**  
`copy` static content transfer karta hai; `template` Jinja variables render karta hai.

**Modules ko `shell` par preference kyun?**  
Modules resource aur desired state samajh kar behtar change reporting aur repeatability dete hain.

## 20. Command cheat sheet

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
ansible-playbook -i inventory.ini site.yml -vvv
```

## Summary

Ansible ka basic formula yaad rakhein:

```text
Inventory target select karti hai
Playbook work define karta hai
Task module call karta hai
Module desired state apply karta hai
Handler change ke baad reaction deta hai
```

