# Shell Scripting — Study Notes

## 1. What is shell scripting?

A shell script is a text file containing commands and control logic interpreted by a shell. Bash stands for **Bourne-Again SHell** and adds features such as arrays, `[[ ... ]]`, process substitution, and extended parameter expansion.

Use shell scripting for:

- connecting existing command-line tools;
- system checks and reports;
- file and log processing;
- service and user administration;
- backups and scheduled tasks;
- CI/CD helper steps;
- small deployment and recovery utilities.

Use Python or another language when the task needs complex data models, large APIs, extensive tests, high portability across operating systems, or substantial long-term application logic.

## 2. First script and interpreter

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

- The shebang selects the interpreter when the script is executed directly.
- `./hello.sh` needs execute permission and uses the shebang.
- `bash hello.sh` explicitly runs Bash and does not require the script's execute bit.
- `bash -n` parses syntax without executing ordinary commands.

For a script that requires Bash features, use a Bash shebang rather than `#!/bin/sh`. On many systems, `/bin/sh` is another POSIX shell with different behavior.

## 3. Script anatomy

```bash
#!/usr/bin/env bash
set -u

readonly SCRIPT_NAME=${0##*/}

main() {
    printf '%s\n' "$SCRIPT_NAME started"
}

main "$@"
```

Good scripts have a description, usage/help, inputs, validation, small functions, a `main`, meaningful output, exit codes, and cleanup.

## 4. Variables and environment

```bash
name='alice'                  # no spaces around =
readonly config='/etc/app.conf'
export APP_ENV='production'   # inherited by child processes
unset temporary_value
```

- A shell variable belongs to the current shell.
- An exported variable becomes part of the environment inherited by child processes.
- Environment variables are not automatically secure; do not print secrets.

Parameter expansion:

```bash
printf '%s\n' "$name"
printf '%s\n' "${name:-guest}"       # default if unset or empty
: "${API_TOKEN:?API_TOKEN is required}"
printf '%s\n' "${#name}"             # length
file='/var/log/app.log'
printf '%s\n' "${file##*/}"          # app.log
printf '%s\n' "${file%/*}"           # /var/log
```

## 5. Quoting: the most important rule

```bash
printf '%s\n' "$value"
cp -- "$source" "$destination"
```

- **Single quotes** preserve everything literally: `'$HOME'`.
- **Double quotes** preserve one argument while allowing `$variable`, `$(command)`, and arithmetic expansion.
- **Unquoted expansion** may undergo word splitting and filename expansion.
- `--` tells many utilities that later arguments are operands, protecting filenames beginning with `-`.

Prefer arrays when several arguments are required:

```bash
cmd=(rsync -a --delete)
cmd+=(-- "$source/" "$destination/")
"${cmd[@]}"
```

Do not store a full command in one string and expand it. Do not use `eval` to recover shell syntax from data.

## 6. Command substitution and arithmetic

```bash
kernel=$(uname -r)
count=$((count + 1))
(( retries++ ))
```

Use `$(...)` instead of legacy backticks because it nests clearly. Command substitution removes trailing newlines and cannot store NUL bytes. Quote the result: `"$(command)"`.

Arithmetic expansion uses integers. Numeric strings with leading zero may be interpreted unexpectedly in arithmetic contexts; validate external numeric input and force a known base where appropriate.

## 7. Positional parameters and options

- `$0`: script name/path.
- `$1`, `$2`, ...: arguments.
- `$#`: argument count.
- `"$@"`: all arguments, preserving each as a separate word.
- `$?`: most recent command or pipeline status.
- `$$`: current shell PID.
- `$!`: PID of the most recent background job.

```bash
usage() {
    printf 'Usage: %s [-v] FILE\n' "${0##*/}" >&2
}

verbose=false
while getopts ':vh' option; do
    case $option in
        v) verbose=true ;;
        h) usage; exit 0 ;;
        :) printf 'missing value for -%s\n' "$OPTARG" >&2; exit 2 ;;
        \?) printf 'unknown option: -%s\n' "$OPTARG" >&2; exit 2 ;;
    esac
done
shift "$((OPTIND - 1))"

(( $# == 1 )) || { usage; exit 2; }
file=$1
```

Use exit `0` for success and non-zero for failure. Reserve distinct codes for usage, dependency, or operational errors when useful.

## 8. Tests and conditionals

Bash scripts commonly use `[[ ... ]]`:

```bash
if [[ -f $file && -r $file ]]; then
    printf 'readable file: %s\n' "$file"
elif [[ -d $file ]]; then
    printf 'directory: %s\n' "$file"
else
    printf 'invalid path: %s\n' "$file" >&2
    exit 1
fi
```

File tests:

- `-e`: exists.
- `-f`: regular file.
- `-d`: directory.
- `-r`, `-w`, `-x`: access checks.
- `-s`: non-empty file.
- `-L`: symbolic link.

String/numeric:

```bash
[[ -n $name ]]
[[ -z $name ]]
[[ $state == active ]]
[[ $name == web* ]]          # pattern inside [[ ]]
[[ $port =~ ^[0-9]+$ ]]      # Bash regex
(( usage >= 80 ))
```

`[` is the `test` command and has stricter quoting/grammar requirements. `[[` is a Bash keyword and is safer for Bash scripts but is not POSIX `sh` syntax.

Use `case` for several patterns:

```bash
case $action in
    start|stop|restart) ;;
    status) ;;
    *) printf 'unsupported action\n' >&2; exit 2 ;;
esac
```

## 9. Loops

```bash
for host in "${hosts[@]}"; do
    printf 'checking %s\n' "$host"
done

while IFS= read -r line; do
    printf '%s\n' "$line"
done < input.txt

until curl -fsS --max-time 5 "$url/health"; do
    (( attempt++ ))
    (( attempt < 5 )) || exit 1
    sleep "$attempt"
done
```

Use `IFS= read -r` to preserve leading/trailing whitespace and backslashes. Avoid `for line in $(cat file)` because command substitution, word splitting, and globbing corrupt line boundaries.

Safe file iteration:

```bash
while IFS= read -r -d '' path; do
    printf '%q\n' "$path"
done < <(find /data -type f -print0)
```

NUL-delimited records safely support filenames containing spaces and newlines.

## 10. Functions, scope, and return status

```bash
log() {
    local level=$1
    shift
    printf '%(%FT%TZ)T %-5s %s\n' -1 "$level" "$*" >&2
}

is_service_active() {
    systemctl is-active --quiet "$1"
}
```

- Use `local` for function variables.
- Function arguments are `$1`, `$2`, etc. inside the function.
- `return` supplies an exit status from 0–255, not general text data.
- Print data to stdout and capture it, or set a documented variable.
- Keep functions small and separate pure decisions from external changes.

## 11. Arrays

```bash
hosts=(web01 'web server 02' db01)
hosts+=(cache01)

for host in "${hosts[@]}"; do
    printf '%s\n' "$host"
done

declare -A ports=(
    [http]=80
    [https]=443
)
printf '%s\n' "${ports[https]}"
```

`"${array[@]}"` expands each element as a separate argument. `"${array[*]}"` joins elements into one word using the first IFS character. Arrays are Bash-specific, not portable POSIX `sh`.

## 12. Standard streams and redirection

- stdin: file descriptor 0.
- stdout: file descriptor 1.
- stderr: file descriptor 2.

```bash
command >output.txt              # overwrite stdout
command >>output.txt             # append stdout
command 2>error.log              # stderr only
command >all.log 2>&1            # stdout and stderr to same open file
command <input.txt
producer | consumer
printf 'warning\n' >&2
```

Redirections are processed left to right:

```bash
command >all.log 2>&1    # both go to file
command 2>&1 >out.log    # stderr still points to original stdout
```

A quoted here-document delimiter disables expansion inside the body:

```bash
cat <<'EOF'
$HOME remains literal
EOF
```

## 13. Pipelines and exit statuses

Without `pipefail`, a pipeline normally returns the status of its last command:

```bash
set -o pipefail
producer | filter | consumer
status=$?
printf 'pipeline status=%d\n' "$status"
printf 'stages: %s\n' "${PIPESTATUS[*]}"
```

Most pipeline components run in subshells, so variable changes inside them may not remain in the parent shell. Prefer redirection/process substitution when loop state must survive:

```bash
count=0
while IFS= read -r line; do
    (( count++ ))
done < <(generate_lines)
```

## 14. `set -euo pipefail`: useful, not magic

```bash
set -Eeuo pipefail
```

- `-e` (`errexit`): may exit after an unhandled failure, but has exceptions in tests, lists, pipelines, substitutions, and other contexts.
- `-u` (`nounset`): errors on many unset expansions.
- `pipefail`: exposes a failing pipeline stage.
- `-E` (`errtrace`): inherits ERR traps in more contexts.

These options do not replace explicit error handling. Commands expected to fail should appear in conditions:

```bash
if ! output=$(dangerous_check); then
    printf 'check failed\n' >&2
    exit 1
fi
```

Understand each external command's exit codes. `grep` commonly uses 0 for match, 1 for no match, and greater than 1 for error.

## 15. Traps, temporary data, and cleanup

```bash
tmp_dir=$(mktemp -d) || exit 1

cleanup() {
    local status=$?
    rm -rf -- "$tmp_dir"
    exit "$status"
}

trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
```

Validate a cleanup target before recursive deletion. Never use an empty, broad, or unresolved variable with `rm -rf`. A dedicated `mktemp -d` directory gives a narrow cleanup boundary.

For atomic configuration replacement, write a temporary file in the same filesystem, validate it, set owner/mode, then rename it into place. Keep a backup and rollback path.

## 16. Idempotency, locking, and retries

Idempotent flow:

`Read current state → Compare desired state → Change only if needed → Verify`

Examples:

- use `mkdir -p` for an intended directory;
- check a user/service/rule before adding it;
- compare generated config before replacement;
- do not append the same line every run.

Prevent overlapping scheduled runs with `flock` where available:

```bash
exec 9>/run/lock/app-maintenance.lock
flock -n 9 || { printf 'already running\n' >&2; exit 75; }
```

Retries need a maximum attempt count, timeout, backoff, and a transient error definition. Do not blindly retry authentication errors or non-idempotent changes.

## 17. Security checklist

- Quote parameter and command substitutions unless splitting/globbing is explicitly intended.
- Use `--` before untrusted filenames when the command supports it.
- Validate allowed users, paths, services, ports, and actions.
- Avoid `eval`, dynamic `source`, and commands constructed as strings.
- Do not run untrusted input through `bash -c`.
- Keep secrets out of source, command-line arguments, logs, artifacts, and `set -x` traces.
- Use least privilege and separate discovery from privileged mutation.
- Resolve paths under an approved root and handle symlinks deliberately.
- Create temporary files with `mktemp`; set restrictive permissions.
- Do not parse human-formatted output when stable machine-readable output exists.

## 18. Portability

Choose explicitly:

- `#!/bin/sh` plus POSIX syntax for maximum Unix portability;
- `#!/usr/bin/env bash` for Bash features such as arrays, `[[ ]]`, `mapfile`, and process substitution.

Do not write Bash syntax under an `sh` shebang. Test on the oldest supported Bash and target distributions. Account for GNU/BSD command differences, locales, path locations, and unavailable utilities. Use `LC_ALL=C` only when stable machine parsing is intended and its effects are understood.

## 19. Testing and debugging

```bash
bash -n script.sh
shellcheck script.sh
bash -x script.sh --safe-test-input
PS4='+ ${BASH_SOURCE}:${LINENO}:${FUNCNAME[0]}: '
```

Never enable `set -x` around secrets. Prefer targeted tracing:

```bash
set -x
safe_command
set +x
```

Test in layers:

- syntax and static analysis;
- functions with known inputs;
- dry-run using temporary directories;
- integration against disposable containers/VMs;
- CI checks across supported shells/distributions;
- failure tests: missing file, permission denied, timeout, no disk space, interrupted run.

## 20. Scheduling and production readiness

Cron and systemd timers provide a minimal environment. Use absolute paths, a controlled `PATH`, an explicit working directory, locking, timeouts, logs, monitoring, and meaningful exit status.

Before production:

- owner and runbook defined;
- inputs validated;
- idempotency proven;
- concurrency controlled;
- destructive operations previewed;
- backups/rollback tested;
- secrets protected;
- logs and failure alerts available;
- behavior tested under the scheduler identity.

## 21. Practical project: disk-audit script

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

readonly SCRIPT_NAME=${0##*/}
threshold=80
mountpoint=/

usage() {
    printf 'Usage: %s [-t PERCENT] [-m MOUNTPOINT]\n' "$SCRIPT_NAME" >&2
}

while getopts ':t:m:h' option; do
    case $option in
        t) threshold=$OPTARG ;;
        m) mountpoint=$OPTARG ;;
        h) usage; exit 0 ;;
        :) printf 'missing value for -%s\n' "$OPTARG" >&2; exit 2 ;;
        \?) printf 'unknown option: -%s\n' "$OPTARG" >&2; exit 2 ;;
    esac
done
shift "$((OPTIND - 1))"
(( $# == 0 )) || { usage; exit 2; }

[[ $threshold =~ ^[0-9]+$ ]] || {
    printf 'threshold must be an integer\n' >&2
    exit 2
}
(( threshold >= 1 && threshold <= 100 )) || {
    printf 'threshold must be 1-100\n' >&2
    exit 2
}
mountpoint -q -- "$mountpoint" || {
    printf 'not a mountpoint: %s\n' "$mountpoint" >&2
    exit 2
}

usage_percent=$(df -P -- "$mountpoint" | awk 'NR==2 {gsub(/%/, "", $5); print $5}')
[[ $usage_percent =~ ^[0-9]+$ ]] || {
    printf 'could not determine disk usage\n' >&2
    exit 3
}

printf 'mount=%s usage=%s%% threshold=%s%%\n' \
    "$mountpoint" "$usage_percent" "$threshold"

if (( usage_percent >= threshold )); then
    printf 'CRITICAL: disk threshold reached\n' >&2
    exit 1
fi

printf 'OK: disk usage is below threshold\n'
```

Test:

```bash
bash -n disk-audit.sh
shellcheck disk-audit.sh
chmod 750 disk-audit.sh
./disk-audit.sh -t 80 -m /
printf 'exit=%d\n' "$?"
```

Next improvements: check inodes, support multiple mounts with an array, produce JSON, log duration, add lock/timeout, and test mocked `df` output.

## 22. Interview quick review

- The shebang selects the interpreter for direct execution.
- Quote expansions; `"$@"` preserves arguments.
- `[[ ]]` and arrays are Bash features, not POSIX `sh`.
- Use `IFS= read -r` for lines and NUL delimiters for arbitrary filenames.
- Functions return status; stdout carries data.
- Redirections are left-to-right; stdout is 1 and stderr is 2.
- `pipefail` exposes earlier pipeline failures.
- `set -e` has exceptions and does not replace explicit checks.
- Use `mktemp` plus an `EXIT` trap for temporary cleanup.
- Production automation needs validation, idempotency, locking, timeouts, safe logs, tests, rollback, and meaningful exit codes.

## Official references

- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [Bash quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html)
- [Bash shell expansions](https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html)
- [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)
- [ShellCheck](https://www.shellcheck.net/)

