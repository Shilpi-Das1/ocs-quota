

\# ocs-quota



Storage quota enforcement and monitoring for OCP (OpenShift Container Storage) namespaces.



This repository contains the source code, tests (Python/pytest, Java/JUnit 5, Go), and CI

configuration used to demonstrate end-to-end log triage with the

\[OCS Log Analyser](https://github.com/your-org/ocs-log-analyser).



\---



\## Repository layout





ocs-quota/

├── quota/                            # Python package — core quota logic

│   ├── init.py

│   ├── manager.py                    # QuotaManager: tracks per-namespace usage

│   └── k8s\_quota\_client.py          # Thin wrapper for the K8s ResourceQuota API

│

├── tests/                            # Python pytest suite

│   ├── test\_quota\_manager.py

│   └── test\_k8s\_quota\_client.py

│

├── src/

│   ├── main/java/com/ocs/quota/      # Java source

│   │   ├── model/QuotaLimit.java     # Immutable value object (namespace, limitGib, usedGib)

│   │   ├── QuotaManager.java         # Java port of the quota manager

│   │   ├── QuotaExceededException.java

│   │   └── K8sQuotaClient.java       # HTTP client for the K8s ResourceQuota REST API

│   │

│   └── test/java/com/ocs/quota/      # JUnit 5 test suite

│       ├── QuotaManagerTest.java

│       └── K8sQuotaClientTest.java

│

├── quota\_go/                         # Go package

│   ├── go.mod

│   ├── manager.go                    # Go port of the quota manager

│   ├── k8s\_client.go                 # Go HTTP client + ParseQuantityGiB

│   ├── manager\_test.go               # Go tests

│   └── k8s\_client\_test.go

│

├── pytest.ini                        # pytest config: testpaths=tests, pythonpath=.

├── requirements.txt                  # pytest>=8.0

├── pom.xml                           # Maven build: JUnit 5, Jackson, Surefire XML reports

└── .github/

└── workflows/

└── ci.yml                    # GitHub Actions: pytest + Maven + Go jobs





\---



\## Intentional bugs (for log-analyser demo)



Each language has the same two bugs so the analyser can triage failures across languages.



\### Bug 1 — `addUsage` overwrites instead of accumulating



Calling `addUsage` / `AddUsage` more than once for the same namespace replaces the

stored byte count instead of adding to it.



| File | Buggy line |

|---|---|

| `quota/manager.py` | `self.\_usage\[namespace] = bytes\_used` |

| `src/main/java/…/QuotaManager.java` | `usageBytes.put(namespace, bytes)` |

| `quota\_go/manager.go` | `m.usage\[namespace] = bytes` |



\*\*Fix:\*\* accumulate — `self.\_usage\[namespace] = self.\_usage.get(namespace, 0) + bytes\_used`

(Python), `usageBytes.merge(namespace, bytes, Long::sum)` (Java),

`m.usage\[namespace] += bytes` (Go).



\### Bug 2 — `utilisationPct` truncates small percentages to 0



Integer division is used where floating-point division is required. Any utilisation below

1 % returns `0` instead of the correct fractional value.



| File | Buggy line |

|---|---|

| `quota/manager.py` | `return total // (self.limit\_bytes / 100)` |

| `src/main/java/…/QuotaManager.java` | `return totalUsed / limitBytes \* 100` |

| `quota\_go/manager.go` | `return float64(total / m.limitBytes \* 100)` |



\*\*Fix:\*\* use floating-point division — `total \* 100 / self.limit\_bytes` (Python),

`(double) totalUsed / limitBytes \* 100` (Java),

`float64(total) / float64(m.limitBytes) \* 100` (Go).



\### Product bugs (K8s API — test expectations are correct)



| Test | Description |

|---|---|

| `test\_k8s\_quota\_status\_reflects\_pvc\_deletion` | After a PVC is deleted, the OCP 4.14 kube-controller-manager quota reconciler does not decrement `status.used` when the StorageClass uses a Retain reclaim policy. |

| `test\_k8s\_quota\_status\_missing\_storage\_key\_raises` | Some OCP versions return a ResourceQuota with `requests.storage` absent from `status.used` even when PVCs are active, silently under-reporting usage. |



Reference: `https://issues.redhat.com/browse/OCPBUGS-XXXXX`



\---



\## Running the tests locally



\### Python



```bash

python -m venv .venv

\# Windows

.\\.venv\\Scripts\\Activate.ps1

\# Linux / macOS

source .venv/bin/activate



pip install -r requirements.txt

pytest





Java (Maven)

\# Requires Java 17+ and Maven 3.8+

mvn test

\# JUnit XML reports land in: target/surefire-reports/



Go

cd quota\_go

go test ./... -v



GitHub Actions CI

The workflow at .github/workflows/ci.yml runs all three

test suites on every push and pull request to main.



Job	Runner	Test command	Artifact

pytest	ubuntu-latest	pytest tests/ -v	pytest-output.log

maven	ubuntu-latest	mvn --batch-mode test	maven-output.log, surefire-reports/\*.xml

go	ubuntu-latest	go test ./quota\_go/... -v	go-test-output.log

Artifacts are retained for 30 days and are available on the Actions → run → Artifacts

panel. All three jobs upload their log even when tests fail (continue-on-error: true on

the test step, explicit exit 1 at the end).



Triggers:



Push to main, feature/\*\*, fix/\*\*, log-analyser/\*\*

Pull requests targeting main

Manual dispatch from the Actions tab (workflow\_dispatch)


## Setting up the local self-hosted runner (Windows)

The three test jobs run on GitHub-hosted runners (`ubuntu-latest`). Only the
`notify-log-analyser` job in `ci.yml` uses `runs-on: self-hosted`. It has to run on
your machine because it posts the failed logs to the log analyser at
`http://localhost:5000`, which GitHub's cloud runners cannot reach.

### Prerequisites

| Requirement | Why | Check |
|---|---|---|
| GitHub repo with **admin** access (or org owner approval) | Only admins can create runner registration tokens | Repo -> Settings -> Actions -> Runners is visible |
| Windows 10/11 or Server 2019+ (x64) | The job uses `shell: powershell` and `curl.exe` | `winver` |
| Outbound HTTPS to `github.com`, `api.github.com`, `*.actions.githubusercontent.com` | The runner polls GitHub (no inbound port is needed) | `Test-NetConnection api.github.com -Port 443` |
| PowerShell 5.1+ | Runs the job's `run:` script | `$PSVersionTable.PSVersion` |
| `curl.exe` (built into Windows 10 1803+) | Posts the logs with `-F` multipart | `curl.exe --version` |
| Log analyser running on the same machine | The job posts to `http://localhost:5000/api/runs` | `python app.py`, then open http://localhost:5000 |
| `ocs-quota` registered in the log analyser | The job posts `project=ocs-quota` | See "Connecting to the OCS Log Analyser" below |
| `.github/workflows/ci.yml` and `rerun.yml` on the default branch | `workflow_dispatch` is only offered once the workflow exists on `main` | Actions tab lists both workflows |

No Python, Java or Go install is needed for the runner. The test jobs run on GitHub's
runners, and the self-hosted job only downloads artifacts and calls `curl.exe`.

### Install and register the runner

1. In the GitHub repo open **Settings -> Actions -> Runners -> New self-hosted runner**,
   then choose **Windows / x64**.
2. Run the commands GitHub shows in PowerShell. They look like this (version and token
   differ per download):

   ```powershell
   mkdir C:\Users\<you>\actions-runner; cd C:\Users\<you>\actions-runner
   Invoke-WebRequest -Uri https://github.com/actions/runner/releases/download/v<version>/actions-runner-win-x64-<version>.zip -OutFile actions-runner-win-x64.zip
   Add-Type -AssemblyName System.IO.Compression.FileSystem
   [System.IO.Compression.ZipFile]::ExtractToDirectory("$PWD\actions-runner-win-x64.zip", "$PWD")

   .\config.cmd --url https://github.com/<your-org>/ocs-quota --token <REGISTRATION_TOKEN>
   ```

3. Answer the `config.cmd` prompts:

   | Prompt | Answer |
   |---|---|
   | Runner group | Enter (default) |
   | Runner name | Enter, or a name such as `ocs-quota-local` |
   | Additional labels | Enter. The default labels `self-hosted, Windows, X64` match `runs-on: self-hosted` |
   | Work folder | Enter (`_work`) |

   The registration token expires after about 1 hour. If `config.cmd` reports an
   authentication error, generate a new token on the same GitHub page.

4. Start the runner:

   ```powershell
   .\run.cmd
   ```

   Healthy output looks like this:

   ```text
   √ Connected to GitHub
   Current runner version: '2.338.2'
   <timestamp>: Listening for Jobs
   ```

   `Listening for Jobs` means the runner is registered and idle. The repeated
   `Connected to GitHub` / `Listening for Jobs` pair is normal, because the runner
   re-establishes its long-poll connection. In **Settings -> Actions -> Runners** the
   runner should show as **Idle**.

5. Leave that window open. The runner is only online while `run.cmd` is running. If it
   is closed, the `notify-log-analyser` job stays **Queued** until it is started again.

### Verify the setup end to end

1. Start the log analyser (`python app.py` in `log-analyser-v2`) and keep `run.cmd` running.
2. In GitHub, go to **Actions -> OCS Quota CI -> Run workflow**. The two intentional bugs
   make the test jobs fail, so `if: failure()` triggers `notify-log-analyser`.
3. In the runner window you should see `Running job: Trigger log analyser`, followed by
   `Job Trigger log analyser completed with result: Succeeded`.
4. In the log analyser UI a new run for `ocs-quota` appears with source `github_actions`,
   the run URL, branch and SHA.

### Optional: run as a service

To avoid keeping a console open, install the runner as a Windows service from an
**elevated** PowerShell in the runner folder:

```powershell
.\config.cmd --url https://github.com/<your-org>/ocs-quota --token <TOKEN> --runasservice
```

A service runs as `NT AUTHORITY\NETWORK SERVICE` by default. `localhost` still works, but
make sure the log analyser itself is also running (it is not started by the runner).

To remove the runner: `.\config.cmd remove --token <REMOVAL_TOKEN>` (the token comes
from the same Runners page).

### Using a different log analyser URL

By default the job posts to `http://localhost:5000`. To use another host (for example the
Docker container), add a repository secret **`LOG_ANALYSER_URL`** under
**Settings -> Secrets and variables -> Actions**. The runner machine must be able to reach it.

### Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `notify-log-analyser` stays **Queued** | The runner is offline. Start `.\run.cmd` and check that the runner shows **Idle**. |
| Job is skipped | `if: failure()` only fires when a test job fails. If all tests pass, no log is posted. |
| `Post failed for ...` or `curl: (7) Failed to connect` | The log analyser is not running on `localhost:5000`, or `LOG_ANALYSER_URL` is wrong. |
| `Project not found` (4xx from `/api/runs`) | `ocs-quota` has not been registered in the log analyser. |
| `Http response code: Unauthorized` from `config.cmd` | The registration token expired or was already used. Generate a new one. |
| Runner works for a while, then goes offline | The console was closed or the machine slept. Run it as a service. |
| `Run workflow` button is missing for `rerun.yml` | The workflow has to be merged to the default branch once. |

### Security notes

- Use self-hosted runners only with **private** repositories you trust. On a public repo,
  a pull request from a fork could run arbitrary code on your machine.
- This workflow limits the exposure: only `notify-log-analyser` uses the self-hosted
  runner, and the code-executing test jobs stay on GitHub-hosted runners.
- Do not store tokens in the runner folder. The `.credentials` and `.runner` files in it
  authenticate the runner to GitHub. Keep them private.


Connecting to the OCS Log Analyser

1\. Register the project

Call add\_project once (UI, MCP tool, or the Flask API):



name        = ocs-quota

path        = ocs-quota            ← sub-folder under PROJECTS\_ROOT

log\_format  = auto                 ← auto-detects pytest / junit / go

github\_repo = your-org/ocs-quota  ← issues and PRs go to this repo only



2\. Required .env entries in the log-analyser

\# Authenticates all GitHub API calls (PAT with repo scope)

GITHUB\_TOKEN=ghp\_...



\# Safety switch — set false only when you are ready to publish real issues/PRs

GITHUB\_DRY\_RUN=false



GITHUB\_REPO in .env is the global fallback for projects that have no

github\_repo field. Because ocs-quota is registered with its own github\_repo,

issues and PRs will go to your-org/ocs-quota and nowhere else.



3\. Feed a CI log into the analyser

Manual: Download the artifact zip from the Actions run, extract the .log or .xml,

and upload it via the UI Submit Log tab or the submit\_log MCP tool.



Automated (optional): Uncomment the notify-log-analyser job at the bottom of

ci.yml, add a LOG\_ANALYSER\_URL repository secret, and every failing run will POST

all log files to /api/submit automatically:



\- name: Post logs to log-analyser

&#x20; env:

&#x20;   LOG\_ANALYSER\_URL: ${{ secrets.LOG\_ANALYSER\_URL }}

&#x20; run: |

&#x20;   for f in ci-logs/\*\*/\*.log ci-logs/\*\*/\*.xml; do

&#x20;     \[ -f "$f" ] || continue

&#x20;     curl -sS -X POST "$LOG\_ANALYSER\_URL/api/submit" \\

&#x20;       -F "project=ocs-quota" \\

&#x20;       -F "log=@$f" \\

&#x20;       -F "name=$(basename $f)"

&#x20;   done



4\. End-to-end triage flow

submit\_log (pytest / maven / go log)

&#x20; └─► analyse\_all\_failures

&#x20;       └─► provide\_info          (if needs\_info = true)

&#x20;             └─► generate\_patch  (if can\_patch = true)

&#x20;                   └─► submit\_rerun

&#x20;                         ├─ passed ──► draft\_pull\_request ──► create\_pull\_request

&#x20;                         └─ failed ──► draft\_issue         ──► create\_issue



create\_issue and create\_pull\_request both require approved=true. An agent must

never pass approved=true without first showing the draft to a human.



Sample log files

Pre-generated log files are available in the log-analyser samples/ directory for

demo and testing without running the full CI:



File	Format	Failures

samples/pytest\_ocs\_quota.log	pytest	2 (accumulate + int division)

samples/pytest\_k8s\_quota\_product\_bug.log	pytest	2 (product bugs)

samples/java\_ocs\_quota\_surefire.xml	JUnit XML (Surefire)	2

samples/go\_ocs\_quota\_test.log	Go go test -v	4

License

Apache 2.0 — see LICENSE.





\---



\*\*Key sections at a glance:\*\*



\- \*\*Layout\*\* — every file explained with its role

\- \*\*Intentional bugs\*\* — both bugs documented with the exact buggy line and the fix, in all three languages

\- \*\*Product bugs\*\* — K8s API regression documented with the OCPBUGS reference

\- \*\*Running locally\*\* — Python, Java, Go commands

\- \*\*GitHub Actions\*\* — job table, artifact names, retention, triggers

\- \*\*Log Analyser wiring\*\* — `add\_project` call, `.env` entries, manual vs automated log feeding, end-to-end flow diagram, approval safety rule

\- \*\*Sample logs\*\* — where to find the pre-built `.log` / `.xml` files for demos

