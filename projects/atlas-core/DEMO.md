# Atlas Core — reliable automation demonstration

## Business problem

When a reservation cancellation arrives twice, or a worker stops after applying an action but before acknowledging it, an automation system must not release inventory twice. Human approval, stable identity and durable evidence matter more than a convincing chatbot response.

[Atlas Core repository](https://github.com/nawnie/atlas-core) · [Architecture](https://github.com/nawnie/atlas-core/blob/main/docs/ARCHITECTURE.md) · [Build evidence](https://github.com/nawnie/atlas-core/blob/main/docs/BUILD_STATUS.md)

## Architecture

Synthetic reservation -> canonical observation -> change detection -> proposed action -> human approval -> execution outbox -> local PMS sandbox -> verification receipt.

The published implementation is a deterministic local product foundation, not a live vendor integration. No LLM, real guest information or external PMS is needed for this exercise.

## Reproduce the existing demo

Use Python 3.12 and a fresh local checkout. Run from the repository root in PowerShell; keep generated runtime data out of Git.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
.\.venv\Scripts\python.exe -m atlas_core.cli demo --database runtime\portfolio-demo.db
```

Use a new, unused database filename if repeating the initial scenario. The CLI demonstrates ingestion of two versions of a fictional reservation, detection of a cancellation/revenue change, and a pending approval proposal.

For the documented operator console, run:

```powershell
.\.venv\Scripts\python.exe scripts\run_operator.py
```

Open http://127.0.0.1:8791/ locally. Use its bundled Hotel workspace and isolated synthetic fixtures; the console's database need not be the CLI demo database.

## Demonstration storyboard

| Step | Show | Acceptance condition |
| --- | --- | --- |
| 1 | Synthetic reservation and changed version | Canonical change has source lineage |
| 2 | Pending proposal | Inventory has not changed before approval |
| 3 | Approve and separately confirm sandbox execution | One authorized inventory release with a durable receipt |
| 4 | Replay the identical action using the existing isolated conformance/test path | Same stable idempotency identity; no second inventory release |
| 5 | Verify provider state and inspect audit evidence | Actual inventory matches intended state |
| 6 | Exercise sandbox rollback and rollback replay | Original state restored; replay does not repeat the effect |

Do not force a crash into the live operator database. An interruption after provider mutation but before acknowledgement is an additional isolated regression scenario: demonstrate uncertainty, reconciliation and no duplicate effect before making that specific claim. If the current tests do not exercise that exact interruption, record the gap.

## Evidence and limitations

The repository's July 24, 2026 build status reports 113 passing tests in the installed bundle environment, provider conformance with execute/replay/rollback/state-restoration checks, and a successful synthetic inventory-release smoke test. Those are historical documented results, not a new test run.

Capture the exact commit, Python version, fresh test count, before/after sandbox state, redacted receipt identifiers and a short recording. Mark each check pass/fail only after observation. Do not share databases, keys, credentials, proprietary source copies or private provider configuration.

## Hiring takeaway

The project illustrates canonical event modeling, transactional execution, human approval boundaries, idempotency, testable recovery, and operational verification. Its value is predictable behavior when automation encounters uncertainty, not a claim that it is already deployed in a hotel.
