# Python for DevOps — Study Notes

## 1. Why Python for DevOps?

Python is useful when an automation task needs more structure than a small shell script. It has readable syntax, a large standard library, mature SDKs, strong testing tools, and support across Linux, Windows, cloud platforms, CI/CD systems, and APIs.

Common DevOps uses:

- inventory and health checks;
- filesystem and log processing;
- REST API automation;
- cloud resource management;
- configuration validation;
- report generation;
- monitoring integrations;
- CI/CD helper tools;
- incident-response utilities.

Use Bash for short command pipelines tightly connected to the shell. Prefer Python when data structures, JSON, APIs, validation, error handling, tests, portability, or long-term maintenance become important.

## 2. Safe project setup

Check the interpreter:

```bash
python3 --version
python3 -c 'import sys; print(sys.executable)'
```

Create an isolated virtual environment:

```bash
mkdir python-devops-lab
cd python-devops-lab
python3 -m venv .venv
source .venv/bin/activate        # Linux/macOS
# .venv\Scripts\Activate.ps1    # Windows PowerShell
python -m pip install --upgrade pip
```

A virtual environment keeps the project's interpreter and packages separate from the operating system and other projects. Do not commit `.venv/`.

Prefer `python -m pip` because it uses the `pip` associated with the selected Python interpreter. Record dependencies in a reproducible project configuration or requirements file, review them, pin appropriately, and update them deliberately.

## 3. Script structure and exit codes

```python
#!/usr/bin/env python3

import sys


def main() -> int:
    print("Automation started")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- `main()` keeps orchestration organized and testable.
- `if __name__ == "__main__"` prevents automatic execution when imported.
- Exit code `0` means success; a non-zero code means failure.
- `raise SystemExit(code)` returns the intended result to the shell or CI system.

## 4. Core Python data types

- `str`: text, paths from user input, hostnames.
- `int` / `float`: counts, ports, thresholds, durations.
- `bool`: true/false state.
- `list`: ordered mutable collection.
- `tuple`: ordered immutable collection.
- `dict`: key/value mapping, common for JSON and configuration.
- `set`: unique values and fast membership tests.
- `None`: absence of a value.

```python
servers = ["web01", "web02"]
service = {"name": "nginx", "port": 443, "enabled": True}

for server in servers:
    print(f"checking {server}")
```

Use clear variable names, small functions, and type hints where they improve understanding.

## 5. Functions, exceptions, and cleanup

```python
def percentage(used: int, total: int) -> float:
    if total <= 0:
        raise ValueError("total must be greater than zero")
    return used / total * 100
```

Catch exceptions you can handle. Do not hide every error with a broad empty `except`.

```python
try:
    result = percentage(80, 100)
except ValueError as exc:
    print(f"invalid input: {exc}", file=sys.stderr)
    raise SystemExit(2)
```

Use `with` context managers for files, locks, network sessions, and temporary resources so cleanup happens even after errors.

## 6. Filesystem automation with `pathlib`

`pathlib.Path` offers readable, cross-platform path operations:

```python
from pathlib import Path

log_dir = Path("/var/log/myapp")
report = Path("reports") / "health.txt"
report.parent.mkdir(parents=True, exist_ok=True)
report.write_text("healthy\n", encoding="utf-8")

for path in sorted(log_dir.glob("*.log")):
    print(path.name, path.stat().st_size)
```

Before changing or deleting a file:

1. resolve and validate the exact target;
2. ensure it is inside the approved root;
3. reject unexpected symlinks where relevant;
4. use preview/dry-run mode;
5. make backups or use recoverable operations when practical.

Do not build destructive paths from unvalidated environment variables, globs, or user input.

## 7. JSON, YAML, TOML, and CSV

### JSON

```python
import json
from pathlib import Path

data = json.loads(Path("inventory.json").read_text(encoding="utf-8"))
print(data["servers"][0]["name"])

Path("report.json").write_text(
    json.dumps(data, indent=2, sort_keys=True) + "\n",
    encoding="utf-8",
)
```

### YAML

YAML normally requires a third-party library such as PyYAML. Use `yaml.safe_load()` for untrusted or ordinary configuration; unsafe object construction can execute unexpected Python behavior.

### TOML

Modern Python includes `tomllib` for reading TOML in binary mode. It does not write TOML.

### CSV

Use the `csv` module with `newline=""` and an explicit encoding. Use `DictReader`/`DictWriter` when column names improve clarity.

Always validate required keys, data types, ranges, allowed values, and unknown fields after parsing.

## 8. Environment variables and secrets

```python
import os

api_url = os.getenv("API_URL", "https://api.example.com")
token = os.environ["API_TOKEN"]  # fails clearly if missing
```

Environment variables are useful for runtime configuration, but are not automatically secret. Never print tokens, embed them in exceptions, commit `.env` files, or pass sensitive values on a command line where process listings may expose them.

Prefer workload identities, instance roles, managed identities, OIDC, or a secrets manager. Grant least privilege and use short-lived credentials.

## 9. Command-line interfaces with `argparse`

```python
import argparse


def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Audit a service")
    parser.add_argument("service")
    parser.add_argument("--host", default="localhost")
    parser.add_argument("--timeout", type=float, default=5.0)
    parser.add_argument("--dry-run", action="store_true")
    return parser.parse_args()
```

`argparse` provides help text, type conversion, defaults, required options, choices, and useful error messages. Validate semantic rules after parsing. A safe automation CLI should support `--help`, meaningful exit codes, and `--dry-run` for changes.

## 10. Running system commands safely

Use `subprocess.run()` with an argument list:

```python
import subprocess

result = subprocess.run(
    ["systemctl", "is-active", "nginx"],
    check=False,
    capture_output=True,
    text=True,
    timeout=10,
)

print(result.stdout.strip())
```

Important options:

- `check=True`: raise `CalledProcessError` for non-zero exit status.
- `capture_output=True`: capture stdout and stderr.
- `text=True`: return strings rather than bytes.
- `timeout=...`: stop waiting indefinitely.
- `cwd=...`: set an explicit working directory.
- `env=...`: provide a controlled environment.

Avoid `shell=True`, especially with user-controlled input. An argument list prevents shell metacharacters from being interpreted by a shell. Use Python modules such as `pathlib`, `glob`, and `shutil` instead of invoking a shell for basic file operations.

## 11. HTTP API automation

The popular third-party `requests` library makes HTTP calls readable:

```python
import requests

response = requests.get(
    "https://api.example.com/v1/health",
    headers={"Authorization": "Bearer <token>"},
    timeout=(3.05, 10),
)
response.raise_for_status()
payload = response.json()
```

Production rules:

- always configure connection/read timeouts;
- call `raise_for_status()` or handle status codes explicitly;
- validate response schemas and content types;
- use a `Session` for connection reuse and shared configuration;
- retry only appropriate transient failures;
- use exponential backoff with jitter;
- respect server rate limits and `Retry-After`;
- never log authorization headers or sensitive bodies.

Be careful retrying non-idempotent operations such as `POST`; use idempotency keys when the API supports them.

## 12. Cloud automation with SDKs

Cloud SDKs return structured data and handle authentication, signing, pagination, and service-specific errors better than parsing CLI text.

AWS example:

```python
import boto3

ec2 = boto3.client("ec2", region_name="us-east-1")
paginator = ec2.get_paginator("describe_instances")

for page in paginator.paginate():
    for reservation in page["Reservations"]:
        for instance in reservation["Instances"]:
            print(instance["InstanceId"], instance["State"]["Name"])
```

Use IAM roles or temporary federated credentials rather than hard-coded access keys. Set explicit regions, handle pagination, distinguish throttling from permanent errors, tag resources, and implement dry-run or confirmation controls for mutations.

## 13. Idempotency and state

An idempotent automation operation can run repeatedly and converge on the same desired result without creating duplicates or unnecessary changes.

Unsafe:

```python
create_bucket(name)  # fails or duplicates behavior every run
```

Better logic:

```text
Read current state → Compare with desired state → Plan change → Apply only if needed → Verify
```

Do not confuse idempotency with ignoring errors. Detect current state accurately, handle concurrent changes, and verify the final state. For APIs, use version/ETag checks or idempotency tokens when supported.

## 14. Logging and observability

Use `logging` instead of scattered `print()` statements for production tools:

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)
logger = logging.getLogger(__name__)
logger.info("audit_started", extra={"service": "nginx"})
```

Use DEBUG for diagnostic detail, INFO for normal milestones, WARNING for recoverable unusual conditions, ERROR for failures, and CRITICAL for severe process-level problems.

Include operation, target, outcome, duration, request/correlation ID, and safe error context. Do not log secrets or unnecessary personal data. Emit metrics for success/failure counts and duration when the tool becomes operationally important.

## 15. Retries, timeouts, and failure design

- **Timeout:** bounds how long an operation may wait.
- **Retry:** repeats a transient failure.
- **Backoff:** increases delay between attempts.
- **Jitter:** adds randomness to avoid synchronized retry storms.
- **Circuit breaker:** stops repeated calls to a failing dependency.

Retry connection resets, selected timeouts, throttling, or documented retryable server errors. Do not blindly retry authentication failures, validation errors, or destructive/non-idempotent operations.

Return meaningful exit codes and error messages. Preserve the original exception context, clean up partial work, and verify whether a timed-out remote operation may still have succeeded.

## 16. Testing DevOps automation

Test pure logic separately from external effects:

```python
import unittest

from audit import percentage


class PercentageTests(unittest.TestCase):
    def test_percentage(self):
        self.assertEqual(percentage(50, 200), 25.0)

    def test_rejects_zero_total(self):
        with self.assertRaises(ValueError):
            percentage(10, 0)
```

Run:

```bash
python -m unittest discover -v
```

Testing layers:

- unit tests for validation and transformations;
- mocked tests at API/subprocess boundaries;
- integration tests against disposable test resources;
- end-to-end tests for critical workflows;
- static analysis, formatting, type checking, and dependency scanning in CI.

Never run destructive tests against production. Use fixtures, temporary directories, fake data, least-privilege test accounts, and guaranteed cleanup.

## 17. Security checklist

- Validate input type, length, format, range, and allowlisted values.
- Avoid `shell=True`; never concatenate untrusted command strings.
- Restrict filesystem roots and handle symlinks carefully.
- Use TLS verification, timeouts, and trusted endpoints for APIs.
- Keep secrets out of source, logs, command arguments, and artifacts.
- Prefer short-lived workload identity and least privilege.
- Pin/review dependencies and scan for known vulnerabilities.
- Deserialize data safely; use `yaml.safe_load()`.
- Design dry-run, confirmation, rollback, and audit logging for changes.
- Do not use `eval()` or `exec()` on configuration or external input.

## 18. Practical project: service-audit CLI

Create `service_audit.py`:

```python
#!/usr/bin/env python3

import argparse
import json
import subprocess
import sys
from datetime import datetime, timezone
from pathlib import Path


def check_service(name: str, timeout: float) -> dict[str, object]:
    result = subprocess.run(
        ["systemctl", "is-active", name],
        check=False,
        capture_output=True,
        text=True,
        timeout=timeout,
    )
    state = result.stdout.strip() or "unknown"
    return {
        "service": name,
        "state": state,
        "healthy": result.returncode == 0 and state == "active",
        "checked_at": datetime.now(timezone.utc).isoformat(),
    }


def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Audit one systemd service")
    parser.add_argument("service")
    parser.add_argument("--timeout", type=float, default=5.0)
    parser.add_argument("--output", type=Path)
    return parser.parse_args()


def main() -> int:
    args = parse_args()
    if args.timeout <= 0:
        print("timeout must be greater than zero", file=sys.stderr)
        return 2

    try:
        report = check_service(args.service, args.timeout)
    except subprocess.TimeoutExpired:
        print("service check timed out", file=sys.stderr)
        return 3
    except OSError as exc:
        print(f"could not execute systemctl: {exc}", file=sys.stderr)
        return 4

    text = json.dumps(report, indent=2) + "\n"
    if args.output:
        args.output.parent.mkdir(parents=True, exist_ok=True)
        args.output.write_text(text, encoding="utf-8")
    else:
        print(text, end="")
    return 0 if report["healthy"] else 1


if __name__ == "__main__":
    raise SystemExit(main())
```

Try:

```bash
python service_audit.py ssh
python service_audit.py nginx --timeout 3 --output reports/nginx.json
echo $?
python -m compileall -q service_audit.py
```

Next improvements: allow a validated list of services, add logging and duration, write unit tests with mocked `subprocess.run`, support a non-systemd platform adapter, and publish results as a CI artifact.

## 19. Troubleshooting

1. Confirm interpreter and virtual environment: `python -c 'import sys; print(sys.executable)'`.
2. Confirm package location: `python -m pip show PACKAGE`.
3. Read the full traceback from the final exception upward.
4. Reproduce with the smallest input and enable safe DEBUG logging.
5. Inspect types and representation with `type(value)` and `repr(value)`.
6. Check working directory, permissions, encoding, environment variables, DNS, proxy, TLS, timeout, and API response.
7. For subprocess failures, record the argument list, return code, stdout, and stderr without secrets.
8. Add a regression test after fixing the root cause.

## 20. Interview quick review

- Virtual environments isolate project packages.
- `main()` plus `SystemExit` gives testable flow and meaningful exit status.
- `pathlib` handles paths; context managers ensure cleanup.
- Parse JSON/YAML/TOML/CSV safely and validate the resulting data.
- `argparse` builds reliable command-line interfaces.
- `subprocess.run([...])` avoids shell parsing; use timeouts and check return codes.
- API calls need timeouts, status checking, schema validation, bounded retries, and secret protection.
- SDKs are preferable to parsing CLI text for structured cloud automation.
- Idempotent automation compares current and desired state before changing anything.
- Tests isolate logic and mock boundaries; integration tests use disposable resources.

## Official references

- [Python documentation](https://docs.python.org/3/)
- [`venv`](https://docs.python.org/3/library/venv.html)
- [`pathlib`](https://docs.python.org/3/library/pathlib.html)
- [`argparse`](https://docs.python.org/3/library/argparse.html)
- [`subprocess`](https://docs.python.org/3/library/subprocess.html)
- [`logging`](https://docs.python.org/3/library/logging.html)
- [`unittest`](https://docs.python.org/3/library/unittest.html)
- [Requests quickstart](https://requests.readthedocs.io/en/stable/user/quickstart/)
- [Boto3 credentials](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html)

