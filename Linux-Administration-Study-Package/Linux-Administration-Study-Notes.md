# Linux Administration — Study Notes

## 1. What does a Linux administrator do?

A Linux administrator keeps systems secure, available, recoverable, observable, and consistent. Daily responsibilities include:

- managing users, groups, permissions, and access;
- installing and updating software;
- controlling services and boot behavior;
- monitoring processes, CPU, memory, storage, and logs;
- configuring networking, DNS, time, firewall, and SSH;
- managing disks, filesystems, LVM, mounts, and swap;
- applying security controls and patches;
- automating repeatable work;
- backing up data and testing recovery;
- troubleshooting incidents and documenting changes.

The safest operating pattern is:

`Inspect → Baseline → Plan → Back up → Change → Validate → Monitor → Document`

## 2. Linux architecture and important directories

Basic layers:

`Hardware → Kernel → systemd/services → Shell/tools → Applications/users`

Important directories:

- `/etc`: system and application configuration.
- `/var`: changing data such as logs, cache, spool, and service state.
- `/home`: regular users' home directories.
- `/root`: root user's home; not the filesystem root `/`.
- `/usr`: installed programs, libraries, and shared data.
- `/opt`: optional third-party software.
- `/tmp`: temporary data; do not treat it as permanent storage.
- `/run`: volatile runtime state since boot.
- `/boot`: kernel, initramfs, and bootloader-related files.
- `/dev`: device nodes.
- `/proc`: virtual process and kernel information.
- `/sys`: virtual device and kernel subsystem information.

Useful discovery commands:

```bash
cat /etc/os-release
uname -r
hostnamectl
uptime
who
lsblk -f
findmnt
ip -br address
```

## 3. Help and command discovery

```bash
man systemctl
man 5 fstab
info coreutils
command --help
type -a ls
command -v python3
apropos "copy files"
```

Manual sections matter: section 1 is user commands, 5 is file formats, and 8 is administration commands. For example, `man 5 passwd` explains the file format, while `man 1 passwd` explains the command.

Do not paste commands from the internet without understanding targets, privileges, and side effects.

## 4. Users, groups, sudo, and account state

Key files:

- `/etc/passwd`: user identity and login properties; password hashes are not stored here.
- `/etc/shadow`: protected password hashes and aging data.
- `/etc/group`: group definitions.
- `/etc/gshadow`: protected group administration data.
- `/etc/sudoers` and `/etc/sudoers.d/`: delegated privilege rules.

Useful commands:

```bash
id alice
getent passwd alice
getent group wheel
sudo useradd -m -s /bin/bash alice      # RHEL-family
sudo adduser alice                       # Debian/Ubuntu-friendly frontend
sudo passwd alice
sudo usermod -aG wheel alice             # RHEL-family sudo group
sudo usermod -aG sudo alice              # Debian/Ubuntu sudo group
sudo chage -l alice
sudo passwd -l alice
sudo userdel -r alice
```

Use `-aG` to append supplementary groups. Omitting `-a` can replace existing supplementary group memberships.

Edit sudo policy with `visudo`, or validate a drop-in:

```bash
sudo visudo -f /etc/sudoers.d/alice
sudo chmod 440 /etc/sudoers.d/alice
sudo visudo -cf /etc/sudoers.d/alice
```

Grant only required commands. Passwordless `ALL` is powerful and should not be a casual default. Use separate named administrator accounts and keep an auditable trail.

## 5. Ownership and permissions

Linux discretionary access control checks owner, group, and other permissions.

```bash
ls -ld /srv/app
stat /srv/app/config.ini
sudo chown alice:appteam file
chmod 640 file
chmod u=rw,g=r,o= file
umask
getfacl file
setfacl -m u:alice:r file
```

- Read `r`: read file or list directory entries.
- Write `w`: modify file or create/delete entries in a directory.
- Execute `x`: execute a file or traverse/search a directory.

Special bits:

- **SUID:** executable runs with file owner's effective identity; high risk and must be audited.
- **SGID:** executable uses file group identity; on a directory, new entries inherit the directory group.
- **Sticky bit:** in a shared writable directory, users can normally remove only their own files.
- **ACL:** adds permissions for named users/groups beyond the traditional mode bits.

Use the least access required. Recursive `chmod`/`chown` can cause major outages; preview exact targets first.

## 6. Processes and resource inspection

```bash
ps aux
ps -ef --forest
pgrep -a nginx
top
free -h
vmstat 1 5
pidstat 1 5
uptime
cat /proc/PID/status
```

Process states include running/runnable, sleeping, stopped, and zombie. A zombie has exited but its parent has not collected the status; killing the zombie itself is not the solution—investigate the parent.

Signals:

```bash
kill -TERM PID     # request graceful termination
kill -HUP PID      # often reloads configuration; service-specific
kill -KILL PID     # immediate; no cleanup; last resort
```

Prefer the service manager for managed daemons. Check capacity and downstream impact before killing processes.

## 7. systemd services and boot

```bash
systemctl status sshd
systemctl is-active sshd
systemctl is-enabled sshd
sudo systemctl start sshd
sudo systemctl stop sshd
sudo systemctl restart sshd
sudo systemctl reload sshd
sudo systemctl enable --now sshd
systemctl list-units --failed
systemctl cat sshd
systemctl show sshd -p FragmentPath -p ActiveState
```

- `start/stop`: changes current runtime state.
- `enable/disable`: changes whether a unit is started through boot dependencies; it does not necessarily start/stop it now.
- `reload`: asks a service to reread configuration without a full restart, if supported.
- `daemon-reload`: makes systemd reread unit definitions; it does not reload an application's own config.

Use drop-ins under `/etc/systemd/system/UNIT.d/` rather than editing vendor units in `/usr/lib/systemd/system/` or `/lib/systemd/system/`.

Before reboot, check active users, jobs, mounts, cluster role, maintenance approval, and recovery access.

## 8. Logs and the journal

```bash
journalctl -b
journalctl -b -1
journalctl -u nginx --since "30 minutes ago"
journalctl -p warning..alert
journalctl -f
dmesg --level=err,warn
tail -F /var/log/messages    # common RHEL-family log
tail -F /var/log/syslog      # common Debian-family log
```

Start with the first meaningful error near the incident time. Correlate service logs with kernel messages, authentication events, network state, deployment/change history, and resource pressure.

Configure log rotation and retention. Ensure systems use synchronized time; inaccurate clocks make incident correlation and authentication unreliable.

## 9. Package management and patching

RHEL-family:

```bash
dnf search nginx
dnf info nginx
sudo dnf install nginx
sudo dnf upgrade
rpm -q nginx
rpm -ql nginx
rpm -V nginx
dnf history
```

Debian/Ubuntu:

```bash
apt update
apt list --upgradable
sudo apt install nginx
sudo apt upgrade
dpkg -l nginx
dpkg -L nginx
```

Safe patch workflow:

1. confirm repository health and security advisories;
2. review dependencies, removed packages, disk space, and application compatibility;
3. test in a representative lower environment;
4. back up critical configuration/data and define rollback;
5. apply within an approved window;
6. determine whether service or kernel restart/reboot is required;
7. validate service, logs, ports, metrics, and user journeys;
8. document versions and outcome.

Avoid unverified repositories and unreviewed packages.

## 10. Filesystems, mounts, and swap

```bash
lsblk -f
blkid
findmnt
df -hT
df -ih
du -xhd1 /var | sort -h
swapon --show
mountpoint /data
```

- `df`: filesystem space and inodes.
- `du`: space attributed to files under a directory.
- A deleted but open file may consume space without appearing in `du`; check `lsof +L1`.
- Inode exhaustion can prevent file creation even when bytes are available.

Persistent mounts are defined in `/etc/fstab`. Prefer UUIDs or stable identifiers. Back it up, edit carefully, then validate without rebooting:

```bash
sudo cp -a /etc/fstab /etc/fstab.backup
sudo findmnt --verify
sudo mount -a
findmnt /data
```

An invalid root/boot mount can prevent normal startup; maintain console or recovery access.

## 11. LVM fundamentals

LVM flow:

`Disk/partition → Physical Volume (PV) → Volume Group (VG) → Logical Volume (LV) → Filesystem → Mount`

```bash
pvs
vgs
lvs -a -o +devices
sudo pvcreate /dev/sdb
sudo vgcreate data_vg /dev/sdb
sudo lvcreate -L 10G -n app_lv data_vg
sudo mkfs.xfs /dev/data_vg/app_lv
```

Before extending, confirm the filesystem type and available VG space. After extending the LV, grow the filesystem with the correct tool (`xfs_growfs` for mounted XFS, `resize2fs` for ext filesystems according to supported procedure).

Shrinking is riskier; XFS does not support shrinking. Never confuse a filesystem operation with an LV operation, and keep verified backups.

## 12. Networking and DNS

Layered troubleshooting:

```bash
ip -br link
ip -br address
ip route
ip route get 1.1.1.1
ss -lntup
ping -c 4 GATEWAY
dig +short example.com
getent hosts example.com
curl -v --connect-timeout 5 https://example.com/
nmcli device status
nmcli connection show
```

Follow the path:

`Link → IP/prefix → route/gateway → DNS → listening socket → firewall → application → remote dependency`

Do not use ping alone as proof that an application works; ICMP can be blocked while TCP succeeds, or the host can reply while the service is down.

When changing networking remotely, preserve a second session or console, schedule automatic rollback where possible, and verify routes/DNS before disconnecting.

## 13. Firewall and SSH

RHEL-family firewalld examples:

```bash
firewall-cmd --get-active-zones
firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
firewall-cmd --list-all
```

Ubuntu commonly uses `ufw`; lower-level systems may use `nftables`. Understand which layer owns the active rules and avoid conflicting managers.

SSH hardening basics:

- use individual accounts and key authentication;
- protect private keys and rotate compromised credentials;
- restrict root login and password authentication according to recovery requirements;
- allow only required users/groups and network sources;
- validate configuration before reload/restart;
- keep the current session open until a second login succeeds.

```bash
sudo sshd -t
sudo systemctl reload sshd
ss -lntp | grep ':22'
```

## 14. SELinux

SELinux adds Mandatory Access Control after traditional discretionary permissions. Processes and objects have contexts, and policy decides allowed interactions.

```bash
getenforce
ls -Z /var/www/html
ps -eZ | grep httpd
sudo restorecon -Rv /var/www/html
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/site(/.*)?'
sudo restorecon -Rv /srv/site
getsebool -a | grep httpd
sudo ausearch -m AVC -ts recent
```

Modes:

- **Enforcing:** policy is enforced; recommended normal state.
- **Permissive:** denials are logged but not blocked; useful for focused diagnosis.
- **Disabled:** no enforcement or normal labeling; strongly discouraged.

Do not disable SELinux to hide a problem. Check ordinary permissions first, inspect AVC denials, use correct labels/booleans/ports, and create a narrow local policy only when necessary.

## 15. Scheduling and recurring tasks

- `cron`: traditional recurring schedule.
- `at`: one-time scheduled command.
- systemd timer: service-integrated scheduling with dependencies, logging, and missed-run behavior.

```bash
systemctl list-timers --all
crontab -l
sudo crontab -l
atq
```

Scheduled jobs need absolute paths, controlled environment variables, logging, locking/concurrency protection, timeouts, meaningful exit codes, and alerting on failure. Test them with the same identity and environment used by the scheduler.

## 16. Backups and recovery

A backup is not proven until restore is tested.

Define:

- scope: data, configuration, metadata, secrets, databases;
- RPO: acceptable data loss measured in time;
- RTO: acceptable restoration time;
- retention, encryption, immutability/offsite copies;
- ownership and restore procedure.

Examples:

```bash
sudo tar --xattrs --acls -czf etc-backup.tgz /etc
rsync -aHAX --numeric-ids SOURCE/ DEST/
sha256sum backup-file
```

Application-consistent database backups need database-aware tools. Snapshots are useful but may not replace independent backups. Protect backup credentials and test restores in an isolated environment.

## 17. Performance baseline

```bash
uptime
top
free -h
vmstat 1 10
iostat -xz 1 10
pidstat -dur 1 10
sar -n DEV 1 10
ss -s
```

Interpret together:

- load average is runnable/uninterruptible work, not CPU percentage;
- high `wa` may indicate I/O waiting;
- available memory is more useful than assuming all cache is unavailable;
- swapping, disk latency, queue depth, network errors, and application concurrency matter;
- compare with a known-good baseline and the incident timeline.

Do not tune random kernel parameters. Form a hypothesis, change one variable, measure, and keep rollback.

## 18. Troubleshooting workflow

1. Define the exact symptom, impact, scope, start time, and last known good state.
2. Check recent changes: deployment, patch, config, certificate, storage, firewall, DNS.
3. Capture a baseline before restarting anything.
4. Trace the affected path layer by layer.
5. Read the first meaningful log error and validate permissions, space, dependencies, and sockets.
6. Form one hypothesis and run the least disruptive test.
7. Mitigate safely: rollback, fail over, scale, restore configuration, or restart only when justified.
8. Verify with the original user-facing check plus logs/metrics.
9. Document timeline, cause, commands, recovery, and prevention.

Quick triage:

```bash
date -Is; hostnamectl; uptime
systemctl --failed
journalctl -p err..alert --since "30 minutes ago"
df -hT; df -ih; free -h
ip -br a; ip route; ss -lntup
```

Sanitize output before sharing; logs and command results may contain secrets or personal data.

## 19. Practical lab: safe system audit

Create a non-destructive audit script:

```bash
#!/usr/bin/env bash
set -u

echo "===== IDENTITY ====="
id
hostnamectl

echo "===== OPERATING SYSTEM ====="
cat /etc/os-release
uname -r

echo "===== UPTIME / MEMORY ====="
uptime
free -h

echo "===== STORAGE ====="
lsblk -f
df -hT
df -ih

echo "===== NETWORK ====="
ip -br address
ip route
ss -lntup

echo "===== FAILED SERVICES ====="
systemctl --failed --no-pager

echo "===== RECENT ERRORS ====="
journalctl -p err..alert --since "1 hour ago" --no-pager
```

Validate and run:

```bash
bash -n system-audit.sh
chmod 750 system-audit.sh
./system-audit.sh | tee "audit-$(date +%F-%H%M).txt"
```

Review output rather than assuming every warning is an incident. Add distribution-aware commands, explicit timeouts, redaction, JSON output, and automated checks as the project grows.

## 20. Interview quick review

- Use `sudo` and least privilege; edit sudo policy with `visudo`.
- Permissions are owner/group/other; directory `x` means traversal.
- `systemctl start` affects now; `enable` affects boot relationships.
- `journalctl -u UNIT` filters service logs.
- `df` shows filesystem use; `du` accounts for files; `lsof +L1` finds deleted-open files.
- LVM is PV → VG → LV; grow the correct filesystem after the LV.
- Troubleshoot network from link through application.
- Validate `fstab`, firewall, SSH, and service configs before disruptive action.
- Keep SELinux enforcing and solve labels, booleans, ports, or policy correctly.
- Backups require tested restores; incidents require baseline, hypothesis, mitigation, verification, and documentation.

## Official references

- [RHEL 9 system administration documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/)
- [Managing software with DNF](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/)
- [Managing file systems](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_file_systems/)
- [Configuring and managing LVM](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/)
- [Configuring and managing networking](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/)
- [Configuring firewalls and packet filters](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_firewalls_and_packet_filters/)
- [Using SELinux](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/)
- [systemd manual pages](https://www.freedesktop.org/software/systemd/man/)

