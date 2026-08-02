# Linux Administration — Roman Urdu Notes

## 1. Linux administrator kya karta hai?

Linux administrator systems ko secure, available, recoverable aur stable rakhta hai. Common kaam:

- users, groups, permissions aur sudo;
- software install/update;
- services aur boot;
- process, CPU, memory, disk aur logs;
- networking, DNS, time, firewall aur SSH;
- filesystem, LVM, mounts aur swap;
- patches aur SELinux;
- automation, backup aur recovery;
- incident troubleshooting aur documentation.

Safe pattern:

`Inspect → Baseline → Plan → Backup → Change → Validate → Monitor → Document`

## 2. Linux architecture aur directories

`Hardware → Kernel → systemd/services → Shell/tools → Applications/users`

- `/etc`: configuration.
- `/var`: logs, cache, spool aur changing service data.
- `/home`: normal users ke home.
- `/root`: root user ka home; `/` se different.
- `/usr`: installed programs/libraries.
- `/tmp`: temporary data.
- `/run`: boot ke baad volatile runtime state.
- `/boot`: kernel/initramfs/bootloader files.
- `/dev`: devices.
- `/proc`: processes aur kernel info.
- `/sys`: devices/kernel subsystems.

```bash
cat /etc/os-release
uname -r
hostnamectl
uptime
lsblk -f
findmnt
ip -br address
```

## 3. Help kaise lein?

```bash
man systemctl
man 5 fstab
command --help
type -a ls
command -v python3
apropos "copy files"
```

`man 5 passwd` file format aur `man 1 passwd` command explain karta hai. Internet se command samjhe baghair paste na karein—target, privilege aur side effect check karein.

## 4. Users, groups aur sudo

Important files:

- `/etc/passwd`: user identity/login fields.
- `/etc/shadow`: password hashes/aging.
- `/etc/group`: groups.
- `/etc/sudoers.d/`: delegated sudo rules.

```bash
id alice
getent passwd alice
sudo useradd -m -s /bin/bash alice
sudo passwd alice
sudo usermod -aG wheel alice   # RHEL
sudo usermod -aG sudo alice    # Ubuntu
sudo chage -l alice
sudo passwd -l alice
```

Supplementary group add karte waqt `-aG` use karein. Sirf `-G` existing memberships replace kar sakta hai.

Sudo rule ko `visudo` se edit/validate karein:

```bash
sudo visudo -f /etc/sudoers.d/alice
sudo chmod 440 /etc/sudoers.d/alice
sudo visudo -cf /etc/sudoers.d/alice
```

Sirf required commands dein. `NOPASSWD:ALL` bohat powerful hai aur casual default nahi hona chahiye.

## 5. Ownership aur permissions

```bash
ls -ld /srv/app
stat file
sudo chown alice:appteam file
chmod 640 file
getfacl file
setfacl -m u:alice:r file
```

- File par `r` read, `w` modify, `x` execute.
- Directory par `r` names list, `w` entries create/delete, `x` traverse/search.
- **SUID:** executable owner identity se run; carefully audit.
- **SGID directory:** new entries directory group inherit karte hain.
- **Sticky bit:** shared writable directory mein users normally apni files hi delete karte hain.
- **ACL:** named users/groups ko extra permission.

Recursive `chmod`/`chown` se pehle exact targets preview karein.

## 6. Processes aur resources

```bash
ps aux
ps -ef --forest
pgrep -a nginx
top
free -h
vmstat 1 5
pidstat 1 5
```

Zombie process exit kar chuka hota hai magar parent ne status collect nahi kiya. Zombie ko kill karna solution nahi; parent investigate karein.

```bash
kill -TERM PID   # graceful request
kill -HUP PID    # service-specific reload
kill -KILL PID   # no cleanup, last resort
```

Managed daemon ko systemd se control karna prefer karein.

## 7. systemd services

```bash
systemctl status sshd
systemctl is-active sshd
systemctl is-enabled sshd
sudo systemctl restart sshd
sudo systemctl reload sshd
sudo systemctl enable --now sshd
systemctl list-units --failed
systemctl cat sshd
```

- `start/stop`: abhi ki runtime state.
- `enable/disable`: boot dependencies; necessarily abhi start/stop nahi karta.
- `reload`: application config reread, agar supported.
- `daemon-reload`: systemd unit files reread; application config nahi.

Vendor unit ko direct edit na karein; `/etc/systemd/system/UNIT.d/` drop-in use karein.

## 8. Logs

```bash
journalctl -b
journalctl -b -1
journalctl -u nginx --since "30 minutes ago"
journalctl -p warning..alert
journalctl -f
dmesg --level=err,warn
```

Incident time ke qareeb pehla meaningful error dhoondein. Service, kernel, auth, network, change history aur resources ko correlate karein. Time synchronization zaroori hai warna logs ka timeline unreliable hoga.

## 9. Packages aur patching

RHEL:

```bash
dnf search nginx
dnf info nginx
sudo dnf install nginx
sudo dnf upgrade
rpm -q nginx
rpm -ql nginx
dnf history
```

Ubuntu:

```bash
apt update
apt list --upgradable
sudo apt install nginx
sudo apt upgrade
dpkg -l nginx
```

Patch se pehle repo, dependencies, disk, compatibility, backup aur rollback check karein. Lower environment mein test, approved window mein apply, required restart/reboot determine aur service/log/port/user journey validate karein.

## 10. Filesystems, mounts aur swap

```bash
lsblk -f
blkid
findmnt
df -hT
df -ih
du -xhd1 /var | sort -h
swapon --show
lsof +L1
```

- `df`: filesystem bytes/inodes.
- `du`: directory ke visible files ka use.
- Deleted-open file `du` mein nahi magar disk use kar sakti hai; `lsof +L1`.
- Inodes finish hon to free bytes ke bawajood file create nahi hoti.

`/etc/fstab` backup aur validation:

```bash
sudo cp -a /etc/fstab /etc/fstab.backup
sudo findmnt --verify
sudo mount -a
findmnt /data
```

Bad fstab boot rok sakti hai, is liye console/recovery access rakhein.

## 11. LVM

`Disk → PV → VG → LV → Filesystem → Mount`

```bash
pvs
vgs
lvs -a -o +devices
sudo pvcreate /dev/sdb
sudo vgcreate data_vg /dev/sdb
sudo lvcreate -L 10G -n app_lv data_vg
```

LV extend ke baad correct filesystem tool se filesystem grow karein. XFS mounted grow ho sakta hai magar shrink support nahi karta. Filesystem aur LV operation ko confuse na karein; verified backup rakhein.

## 12. Networking aur DNS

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
```

Path:

`Link → IP/prefix → route/gateway → DNS → listening socket → firewall → application → dependency`

Sirf ping application health prove nahi karta. Remote network change mein second session/console aur rollback rakhein.

## 13. Firewall aur SSH

```bash
firewall-cmd --get-active-zones
firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
firewall-cmd --list-all
```

RHEL mein firewalld, Ubuntu mein aam tor par ufw aur lower level par nftables ho sakta hai. Active rules ka owner samjhein aur managers mix na karein.

SSH mein individual accounts, keys, restricted root/password login, allowed users/groups aur required sources use karein. Config test karke reload karein aur current session tab tak open rakhein jab tak second login successful na ho:

```bash
sudo sshd -t
sudo systemctl reload sshd
```

## 14. SELinux

SELinux traditional permissions ke baad Mandatory Access Control add karta hai. Processes/files ke contexts aur policy access decide karte hain.

```bash
getenforce
ls -Z /var/www/html
ps -eZ | grep httpd
sudo restorecon -Rv /var/www/html
sudo ausearch -m AVC -ts recent
```

- **Enforcing:** policy block/log karti hai; recommended.
- **Permissive:** denial log, block nahi; diagnosis ke liye temporary.
- **Disabled:** enforcement/normal labeling off; strongly discouraged.

SELinux disable karke problem hide na karein. Pehle normal permissions, phir AVC, label, boolean, port aur narrow policy solve karein.

## 15. Scheduling

- `cron`: recurring jobs.
- `at`: one-time job.
- systemd timer: unit-integrated scheduling/logging.

```bash
systemctl list-timers --all
crontab -l
sudo crontab -l
atq
```

Scheduled job mein absolute paths, controlled environment, logs, locking, timeout, exit code aur failure alerting hon. Scheduler wali identity se test karein.

## 16. Backup aur recovery

Backup tab proven hota hai jab restore test ho.

- **RPO:** kitna data loss time ke hisaab se acceptable.
- **RTO:** restore mein kitna time acceptable.
- Scope, retention, encryption, offsite/immutable copy aur ownership define karein.

```bash
sudo tar --xattrs --acls -czf etc-backup.tgz /etc
rsync -aHAX --numeric-ids SOURCE/ DEST/
sha256sum backup-file
```

Database ke liye application-consistent tools use karein. Snapshot independent backup ka full replacement nahi. Restore isolated environment mein test karein.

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

Load average CPU percentage nahi. High `wa` I/O wait ho sakta hai. Available memory, swap, disk latency, queue, network errors aur application concurrency ko together dekhein. Known-good baseline se compare karein. Random kernel tuning na karein; hypothesis, one change, measurement aur rollback use karein.

## 18. Troubleshooting workflow

1. Exact symptom, user impact, scope, start time aur last-good state.
2. Recent deployment, patch, config, cert, disk, firewall, DNS changes.
3. Restart se pehle baseline capture.
4. Affected path layer by layer trace.
5. First meaningful log error, permission, space, dependency, socket.
6. Aik hypothesis aur least-disruptive test.
7. Safe mitigation: rollback/failover/scale/restart only if justified.
8. Original user check + logs/metrics se recovery verify.
9. Timeline, cause, commands aur prevention document.

```bash
date -Is; hostnamectl; uptime
systemctl --failed
journalctl -p err..alert --since "30 minutes ago"
df -hT; df -ih; free -h
ip -br a; ip route; ss -lntup
```

Share karne se pehle output sanitize karein.

## 19. Practical lab

Non-destructive `system-audit.sh` banayein jo yeh run kare:

```bash
id
hostnamectl
cat /etc/os-release
uname -r
uptime
free -h
lsblk -f
df -hT
df -ih
ip -br address
ip route
ss -lntup
systemctl --failed --no-pager
journalctl -p err..alert --since "1 hour ago" --no-pager
```

```bash
bash -n system-audit.sh
chmod 750 system-audit.sh
./system-audit.sh | tee "audit-$(date +%F-%H%M).txt"
```

Har warning ko incident na samjhein; baseline aur context se review karein.

## 20. Interview quick review

- `sudo` + least privilege; sudo rules `visudo` se.
- Directory `x` traversal hota hai.
- `systemctl start` abhi; `enable` boot relation.
- `journalctl -u UNIT` service logs.
- `df` filesystem, `du` visible files, `lsof +L1` deleted-open files.
- LVM: PV → VG → LV; phir filesystem grow.
- Network: link se application tak troubleshoot.
- fstab/firewall/SSH/service config validate before disruption.
- SELinux enforcing rakhein aur correct labels/booleans/policy solve karein.
- Backup ko restore test chahiye; incident ko baseline, hypothesis, mitigation aur verification.

## Official references

- [RHEL 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/)
- [Managing software with DNF](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/)
- [Managing file systems](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_file_systems/)
- [Configuring LVM](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/)
- [Managing networking](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/)
- [Using SELinux](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/)

