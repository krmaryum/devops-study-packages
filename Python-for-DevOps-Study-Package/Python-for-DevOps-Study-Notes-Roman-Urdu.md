# Python for DevOps — Roman Urdu Notes

## 1. DevOps mein Python kyun?

Jab automation choti shell script se zyada structured ho jaye to Python bohat useful hai. Is ki syntax readable, standard library strong, SDKs mature aur testing support achi hai. Linux, Windows, cloud, APIs aur CI/CD mein chal sakta hai.

Common kaam:

- server inventory aur health checks;
- files/logs process karna;
- REST API automation;
- cloud resources manage karna;
- configuration validate karna;
- reports aur monitoring integration;
- CI/CD helper tools;
- incident utilities.

Choti shell pipelines ke liye Bash theek hai. JSON, API, validation, complex errors, tests, portability ya maintainability ho to Python prefer karein.

## 2. Safe project setup

```bash
python3 --version
mkdir python-devops-lab
cd python-devops-lab
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Virtual environment project ke packages ko OS aur doosre projects se isolate karta hai. `.venv/` Git mein commit na karein. `python -m pip` selected interpreter ka sahi pip use karta hai. Dependencies ko review, record aur deliberate tareeqay se update karein.

## 3. Script structure aur exit codes

```python
#!/usr/bin/env python3
import sys

def main() -> int:
    print("Automation started")
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

- `main()` flow ko organized aur testable rakhta hai.
- `__main__` block import ke waqt script ko automatically chalne se rokta hai.
- Exit code `0` success aur non-zero failure hota hai.
- CI/CD exit code se result samajhta hai.

## 4. Basic data types

- `str`: text, hostname.
- `int` / `float`: count, port, threshold.
- `bool`: true/false.
- `list`: ordered mutable collection.
- `tuple`: ordered immutable collection.
- `dict`: key/value data, JSON/config ke liye common.
- `set`: unique values.
- `None`: value absent hai.

```python
servers = ["web01", "web02"]
service = {"name": "nginx", "port": 443, "enabled": True}
for server in servers:
    print(f"checking {server}")
```

Clear names, small functions aur helpful type hints use karein.

## 5. Functions aur exceptions

```python
def percentage(used: int, total: int) -> float:
    if total <= 0:
        raise ValueError("total must be greater than zero")
    return used / total * 100
```

Sirf woh exception catch karein jise handle kar sakte hain. Khali broad `except` se errors hide na karein. Files aur resources ke liye `with` context manager use karein taake error ke baad bhi cleanup ho.

## 6. `pathlib` se files

```python
from pathlib import Path

report = Path("reports") / "health.txt"
report.parent.mkdir(parents=True, exist_ok=True)
report.write_text("healthy\n", encoding="utf-8")
print(report.read_text(encoding="utf-8"))
```

Change/delete se pehle exact path resolve aur validate karein, approved root ke andar hone ki confirmation karein, risky symlinks handle karein, dry-run dikhayein aur possible ho to recoverable operation use karein. User input ya environment variable se direct destructive path na banayein.

## 7. JSON, YAML, TOML aur CSV

```python
import json
from pathlib import Path

data = json.loads(Path("inventory.json").read_text(encoding="utf-8"))
Path("report.json").write_text(
    json.dumps(data, indent=2) + "\n",
    encoding="utf-8",
)
```

- JSON ke liye standard `json` module.
- YAML ke liye PyYAML jaisi library aur ordinary/untrusted config par `yaml.safe_load()`.
- TOML read karne ke liye modern Python mein `tomllib`.
- CSV mein `newline=""`, explicit encoding aur `DictReader` useful hain.

Parse hone ke baad required keys, types, ranges aur allowed values zaroor validate karein.

## 8. Environment variables aur secrets

```python
import os
api_url = os.getenv("API_URL", "https://api.example.com")
token = os.environ["API_TOKEN"]
```

Environment variable automatically secure nahi hota. Token ko print, exception, Git, artifact ya command argument mein expose na karein. Workload identity, IAM role, managed identity, OIDC ya secrets manager prefer karein. Credentials short-lived aur least privilege hon.

## 9. `argparse` CLI

```python
import argparse

parser = argparse.ArgumentParser(description="Audit a service")
parser.add_argument("service")
parser.add_argument("--timeout", type=float, default=5.0)
parser.add_argument("--dry-run", action="store_true")
args = parser.parse_args()
```

`argparse` help, defaults, types, required options aur errors provide karta hai. Safe CLI mein `--help`, meaningful exit codes aur change ke liye `--dry-run` hona chahiye.

## 10. Commands safely chalana

```python
import subprocess

result = subprocess.run(
    ["systemctl", "is-active", "nginx"],
    check=False,
    capture_output=True,
    text=True,
    timeout=10,
)
```

- `check=True`: non-zero par exception.
- `capture_output=True`: stdout/stderr capture.
- `text=True`: strings return.
- `timeout`: infinite wait rokta hai.

User input ke saath `shell=True` avoid karein. Command aur arguments ki list shell injection risk kam karti hai. Simple file operations ke liye shell ki jagah `pathlib`, `glob`, `shutil` use karein.

## 11. HTTP API automation

```python
import requests

response = requests.get(
    "https://api.example.com/v1/health",
    timeout=(3.05, 10),
)
response.raise_for_status()
data = response.json()
```

Production rules:

- timeout zaroor set karein;
- status code check karein;
- response schema/content type validate karein;
- repeated calls ke liye `Session`;
- sirf transient failures retry;
- exponential backoff + jitter;
- rate limit aur `Retry-After` respect;
- authorization header/body log na karein.

Non-idempotent `POST` ko blindly retry na karein; supported ho to idempotency key use karein.

## 12. Cloud SDK automation

SDK structured data, authentication, signing, pagination aur service errors ko CLI output parsing se behtar handle karta hai.

```python
import boto3

ec2 = boto3.client("ec2", region_name="us-east-1")
paginator = ec2.get_paginator("describe_instances")
for page in paginator.paginate():
    for reservation in page["Reservations"]:
        for instance in reservation["Instances"]:
            print(instance["InstanceId"], instance["State"]["Name"])
```

Hard-coded AWS keys na use karein. IAM role ya temporary federation use karein. Region explicit, pagination handle, throttling distinguish, resources tag aur mutations mein dry-run/confirmation dein.

## 13. Idempotency

Idempotent automation baar baar run hokar same desired state par converge karti hai, duplicate ya unnecessary changes nahi karti.

Flow:

`Current state read → Desired state se compare → Plan → Zarurat par change → Verify`

Errors ignore karna idempotency nahi. Accurate current state, concurrent changes aur final verification zaroori hai. API support kare to ETag/version ya idempotency token use karein.

## 14. Logging aur observability

Production tool mein scattered `print()` ki jagah `logging` use karein:

```python
import logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)
logger = logging.getLogger(__name__)
logger.info("audit started")
```

DEBUG diagnostic detail, INFO normal milestone, WARNING recoverable unusual condition, ERROR failure aur CRITICAL severe problem. Operation, target, outcome, duration aur correlation ID log karein, secrets nahi.

## 15. Retry aur failure design

- **Timeout:** wait time limit.
- **Retry:** transient failure dobara try.
- **Backoff:** har attempt ke darmiyan delay barhta hai.
- **Jitter:** random delay retry storm rokta hai.
- **Circuit breaker:** failing dependency ko repeated calls rokta hai.

Connection reset, selected timeouts, throttling ya documented server errors retry ho sakte hain. Authentication, validation ya destructive non-idempotent operation ko blindly retry na karein. Remote timeout ke baad verify karein ke operation shayad complete ho chuka ho.

## 16. Testing

```python
import unittest
from audit import percentage

class PercentageTests(unittest.TestCase):
    def test_percentage(self):
        self.assertEqual(percentage(50, 200), 25.0)
```

```bash
python -m unittest discover -v
```

- Unit tests: validation aur transformation.
- Mocked tests: API/subprocess boundaries.
- Integration tests: disposable test resources.
- End-to-end: critical workflow.
- CI: formatting, type checks, tests aur dependency scan.

Destructive test production par kabhi na chalayein. Temporary directories, fake data, least-privilege test accounts aur cleanup use karein.

## 17. Security checklist

- Input type, length, format, range aur allowlist validate karein.
- `shell=True` aur untrusted command strings avoid karein.
- Filesystem root restrict aur symlinks carefully handle karein.
- APIs par TLS verification aur timeout use karein.
- Secrets source, logs, arguments aur artifacts se door rakhein.
- Short-lived identity aur least privilege prefer karein.
- Dependencies pin/review/scan karein.
- YAML ke liye `safe_load()`.
- Changes mein dry-run, confirmation, rollback aur audit log.
- External input par `eval()`/`exec()` kabhi na use karein.

## 18. Practical project idea

`service_audit.py` CLI banayein jo:

1. `argparse` se service, timeout aur output path le;
2. `subprocess.run(["systemctl", "is-active", service])` chalaye;
3. timeout aur OS errors handle kare;
4. service, state, health aur UTC timestamp ka JSON report banaye;
5. healthy par exit `0`, unhealthy par `1`, invalid input par `2` return kare;
6. optional file ko `pathlib` se safely write kare.

Phir `subprocess.run` ko mock karke tests likhein aur CI mein report artifact upload karein.

## 19. Troubleshooting

1. Interpreter check: `python -c 'import sys; print(sys.executable)'`.
2. Package check: `python -m pip show PACKAGE`.
3. Full traceback mein final exception se upar parhein.
4. Smallest input se reproduce aur safe DEBUG logs use karein.
5. `type(value)` aur `repr(value)` inspect karein.
6. CWD, permissions, encoding, env, DNS, proxy, TLS, timeout aur API response check karein.
7. Subprocess ke arguments, return code, stdout/stderr record karein—secrets ke baghair.
8. Fix ke baad regression test add karein.

## 20. Interview quick review

- Virtual environment project packages isolate karta hai.
- `main()` + `SystemExit` testable flow aur exit status deta hai.
- `pathlib` paths aur context manager cleanup handle karta hai.
- Parsed config ko validate karna zaroori hai.
- `argparse` reliable CLI banata hai.
- `subprocess.run([...])` shell parsing avoid karta hai.
- API calls ko timeout, status check, validation aur bounded retries chahiye.
- Cloud SDK structured automation ke liye CLI text parsing se better hai.
- Idempotent automation sirf required change karti aur final state verify karti hai.
- Tests logic ko external effects se separate karte hain.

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

