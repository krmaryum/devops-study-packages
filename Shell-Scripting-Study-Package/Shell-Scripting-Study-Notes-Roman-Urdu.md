# Shell Scripting — Roman Urdu Notes

## 1. Shell scripting kya hai?

Shell script aik text file hai jisme commands aur control logic hota hai. Bash ka full form **Bourne-Again SHell** hai. Bash arrays, `[[ ]]`, functions, process substitution aur advanced parameter expansion deta hai.

Use cases:

- commands ko jorna;
- health checks/reports;
- files/logs process karna;
- users/services manage karna;
- backup aur scheduled jobs;
- CI/CD helper steps;
- deployment/recovery utilities.

Complex data, large APIs, bohat testing ya maintainable application logic ho to Python better ho sakta hai.

## 2. First script

```bash
#!/usr/bin/env bash
printf '%s\n' 'Hello from Bash'
```

```bash
chmod 750 hello.sh
./hello.sh
bash hello.sh
bash -n hello.sh
```

- Shebang direct execution par interpreter select karta hai.
- `./hello.sh` ko execute permission chahiye.
- `bash hello.sh` Bash explicitly chalata hai.
- `bash -n` syntax parse karta hai, normal commands execute nahi.

Bash feature use ho to Bash shebang dein; `#!/bin/sh` different POSIX shell ho sakta hai.

## 3. Script structure

```bash
#!/usr/bin/env bash
set -u

readonly SCRIPT_NAME=${0##*/}

main() {
    printf '%s\n' "$SCRIPT_NAME started"
}

main "$@"
```

Achi script mein description, usage, input, validation, small functions, `main`, exit codes aur cleanup hota hai.

## 4. Variables aur parameter expansion

```bash
name='alice'
readonly config='/etc/app.conf'
export APP_ENV='production'
```

Assignment mein `=` ke around spaces nahi. Exported variable child processes ko milta hai. Environment automatically secret nahi.

```bash
printf '%s\n' "$name"
printf '%s\n' "${name:-guest}"
: "${API_TOKEN:?API_TOKEN is required}"
printf '%s\n' "${#name}"
file='/var/log/app.log'
printf '%s\n' "${file##*/}"
```

## 5. Quoting sab se important rule

```bash
printf '%s\n' "$value"
cp -- "$source" "$destination"
```

- Single quotes sab literal rakhti hain.
- Double quotes expansion allow karke result ko aik argument rakhti hain.
- Unquoted expansion word splitting aur globbing kar sakti hai.
- `--` ke baad filename `-` se start ho to option nahi samjha jata.

Multiple arguments ke liye array:

```bash
cmd=(rsync -a --delete)
cmd+=(-- "$source/" "$destination/")
"${cmd[@]}"
```

Full command ko string mein store karke unquoted expand na karein aur `eval` avoid karein.

## 6. Command substitution aur arithmetic

```bash
kernel=$(uname -r)
count=$((count + 1))
```

`$(...)` nested aur readable hai. Trailing newlines remove ho jati hain; NUL byte store nahi hota. Result quote karein: `"$(command)"`.

External number ko validate karein; leading zero arithmetic mein unexpected base bana sakta hai.

## 7. Arguments aur `getopts`

- `$0`: script naam/path.
- `$1`, `$2`: arguments.
- `$#`: argument count.
- `"$@"`: har argument separately preserve.
- `$?`: last status.
- `$$`: shell PID.
- `$!`: latest background PID.

```bash
while getopts ':vh' option; do
    case $option in
        v) verbose=true ;;
        h) usage; exit 0 ;;
        :) exit 2 ;;
        \?) exit 2 ;;
    esac
done
shift "$((OPTIND - 1))"
```

Success exit `0`, failure non-zero. Usage error ko `2` jaisa distinct code de sakte hain.

## 8. Conditions

```bash
if [[ -f $file && -r $file ]]; then
    printf 'readable: %s\n' "$file"
elif [[ -d $file ]]; then
    printf 'directory: %s\n' "$file"
else
    exit 1
fi
```

Tests: `-e` exists, `-f` file, `-d` directory, `-r/-w/-x` access, `-s` non-empty, `-L` symlink.

```bash
[[ -n $name ]]
[[ -z $name ]]
[[ $state == active ]]
[[ $port =~ ^[0-9]+$ ]]
(( usage >= 80 ))
```

`[[ ]]` Bash keyword hai; POSIX `sh` mein nahi. Multiple patterns ke liye `case` use karein.

## 9. Loops aur input

```bash
for host in "${hosts[@]}"; do
    printf '%s\n' "$host"
done

while IFS= read -r line; do
    printf '%s\n' "$line"
done < input.txt
```

`IFS= read -r` whitespace/backslashes preserve karta hai. `for line in $(cat file)` line boundaries kharab karta hai.

Arbitrary filenames ke liye NUL delimiter:

```bash
while IFS= read -r -d '' path; do
    printf '%q\n' "$path"
done < <(find /data -type f -print0)
```

## 10. Functions aur scope

```bash
log() {
    local level=$1
    shift
    printf '%s %s\n' "$level" "$*" >&2
}

is_active() {
    systemctl is-active --quiet "$1"
}
```

Function variables ko `local` rakhein. `return` status 0–255 deta hai, general text nahi. Data stdout par print/capture karein. Functions small rakhein.

## 11. Arrays

```bash
hosts=(web01 'web server 02' db01)
hosts+=(cache01)
for host in "${hosts[@]}"; do
    printf '%s\n' "$host"
done

declare -A ports=([http]=80 [https]=443)
```

`"${array[@]}"` har element separate argument. Arrays Bash-specific hain.

## 12. Streams aur redirection

- stdin `0`
- stdout `1`
- stderr `2`

```bash
command >output.txt
command >>output.txt
command 2>error.log
command >all.log 2>&1
command <input.txt
producer | consumer
printf 'warning\n' >&2
```

Redirection left-to-right hoti hai:

- `>all.log 2>&1`: dono file mein.
- `2>&1 >out.log`: stderr original stdout par reh sakta hai.

Quoted heredoc delimiter body ki expansion band karta hai.

## 13. Pipelines aur status

Default pipeline last command ka status deti hai. `pipefail` earlier failure expose karta hai:

```bash
set -o pipefail
producer | filter | consumer
printf '%s\n' "${PIPESTATUS[*]}"
```

Pipeline parts aksar subshell mein chalte hain, is liye variable parent shell mein persist na ho. State chahiye ho to process substitution/redirection use karein.

## 14. `set -euo pipefail`

```bash
set -Eeuo pipefail
```

- `-e`: kuch unhandled failures par exit, magar contexts/exceptions hain.
- `-u`: unset variable expansion par error.
- `pipefail`: pipeline stage failure expose.
- `-E`: ERR trap inheritance improve.

Yeh explicit error handling ka replacement nahi. Expected failure ko condition mein rakhein:

```bash
if ! output=$(check_command); then
    printf 'check failed\n' >&2
    exit 1
fi
```

Command exit codes samjhein; `grep` ka `1` no-match hota hai, zaroori nahi operational error.

## 15. Traps aur temporary data

```bash
tmp_dir=$(mktemp -d) || exit 1

cleanup() {
    local status=$?
    rm -rf -- "$tmp_dir"
    exit "$status"
}
trap cleanup EXIT
```

Recursive delete se pehle target validate karein. Empty/broad variable ke saath `rm -rf` kabhi nahi. `mktemp -d` narrow cleanup boundary deta hai.

Config replace mein same filesystem temporary file, validation, owner/mode aur atomic rename use karein. Backup/rollback rakhein.

## 16. Idempotency, lock aur retry

`Current state → Desired state compare → Sirf required change → Verify`

- `mkdir -p` intended directory ke liye.
- User/service/rule add se pehle check.
- Config compare before replace.
- Same line har run append na karein.

Overlapping run rokne ke liye:

```bash
exec 9>/run/lock/app.lock
flock -n 9 || exit 75
```

Retry mein maximum attempts, timeout, backoff aur transient error definition ho. Auth error ya non-idempotent change blindly retry na karein.

## 17. Security checklist

- Expansions quote karein.
- Supported command mein filenames se pehle `--`.
- Users, paths, services, ports aur actions allowlist/validate.
- `eval`, dynamic `source`, untrusted `bash -c` avoid.
- Secrets source, args, logs, artifacts aur `set -x` se door.
- Least privilege; discovery aur mutation separate.
- Approved root ke andar paths resolve aur symlinks deliberate.
- Temp files `mktemp` se.
- Human output parse na karein agar stable machine format available ho.

## 18. Portability

- `#!/bin/sh` + POSIX syntax maximum Unix portability.
- `#!/usr/bin/env bash` Bash arrays, `[[ ]]`, `mapfile`, process substitution ke liye.

Bash syntax ko `sh` shebang ke neeche na likhein. Oldest supported Bash/distribution par test karein. GNU/BSD differences, locale aur utility availability check karein.

## 19. Testing aur debugging

```bash
bash -n script.sh
shellcheck script.sh
bash -x script.sh
```

Secrets ke around `set -x` nahi. Targeted trace karein. Syntax/static analysis, functions, dry-run temp directory, disposable VM/container, CI aur failure cases test karein.

Failure tests: missing file, permission denied, timeout, no disk space aur interrupted run.

## 20. Production readiness

Cron/systemd timer ka environment minimal hota hai. Absolute paths, controlled `PATH`, working directory, lock, timeout, logs, monitoring aur exit code define karein.

Production se pehle owner/runbook, validation, idempotency, concurrency, dry-run, backup/rollback, secrets, alerts aur scheduler identity testing complete ho.

## 21. Practical project

`disk-audit.sh` banayein jo:

1. `getopts` se threshold aur mount le;
2. threshold integer aur 1–100 validate kare;
3. `mountpoint -q -- "$mountpoint"` se target confirm kare;
4. `df -P` se usage nikale aur numeric validate kare;
5. threshold hit ho to stderr par CRITICAL aur exit `1`;
6. normal ho to OK aur exit `0`;
7. `bash -n` aur ShellCheck se validate ho.

Next: inodes, multiple mounts array, JSON output, lock, timeout aur tests add karein.

## 22. Interview quick review

- Shebang direct execution ka interpreter.
- Expansions quote; `"$@"` arguments preserve.
- `[[ ]]` aur arrays Bash-specific.
- Lines ke liye `IFS= read -r`; arbitrary filenames ke liye NUL.
- Function status return karta, stdout data deta hai.
- Redirection left-to-right; stdout 1, stderr 2.
- `pipefail` earlier pipeline failure expose.
- `set -e` magic nahi; explicit checks chahiye.
- `mktemp` + EXIT trap cleanup.
- Production script ko validation, idempotency, locking, timeout, tests, rollback aur clear exit codes chahiye.

## Official references

- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [Bash quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html)
- [Bash shell expansions](https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html)
- [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)
- [ShellCheck](https://www.shellcheck.net/)

