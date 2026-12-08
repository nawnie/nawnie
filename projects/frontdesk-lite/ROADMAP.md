# Front Desk Lite — validation and portfolio roadmap

**Status:** v0.9.0 release candidate, based on the August 18, 2026 review. Portable core tests were reported passing; native Windows release evidence and a live property pilot remain open. Proprietary source stays private. This is a roadmap, not a download or production deployment claim.

## Goal
Demonstrate how a hotel front desk maintains accurate room inventory and recovers from a failed backup using fictional records only.

## Phase 1 — baseline and Windows build
- [ ] Locate the reviewed source archive and compare SHA-256 with the internal release review.
- [ ] Commit baseline to a verified private repository; record commit and compiler versions.
- [ ] Run the existing release command from the source checkout:

```powershell
.\scripts\build-windows.ps1 -Configuration Release -Clean
```

- [ ] Record CTest results, portable executable and installer hashes, and BUILD_INFO.txt.
- [ ] Test clean install, normal-user launch, upgrade, uninstall and reinstall on Windows. Confirm data is under the intended user's profile.

**Gate:** No demonstration claims until the real executable launches and regression tests pass.

## Phase 2 — fictional shift
- [ ] Seed synthetic rooms, guests and reservations in a disposable test database.
- [ ] Check in a reservation; verify it leaves Arrivals and appears in In House.
- [ ] Move the guest to an available room; verify inventory and folio continuity.
- [ ] Exercise folio adjustments, checkout and night audit using fictional transactions only.
- [ ] Verify clerk/owner permissions and denial of unauthorized actions.

## Phase 3 — recovery
- [ ] Make a known-good backup of the disposable database and record expected totals.
- [ ] Attempt restore of a deliberately corrupted copy; confirm rejection and unchanged active state.
- [ ] Restore the known-good backup; compare room statuses, folio balances and audit state with expected results.
- [ ] Record failures and fixes rather than silently rerunning until success.

## Phase 4 — portfolio evidence
- [ ] Capture actual UI screenshots with no personal information, secrets or customer data.
- [ ] Record a 90–120 second demo: check-in, room move, corrupt-backup rejection, successful recovery.
- [ ] Publish a concise case study explaining architecture, business constraints, test methods, measured outcomes, contribution and limitations.
- [ ] Link sanitized evidence and version references; do not publish proprietary source, installer, private logs or credentials without separate approval.

## Phase 5 — commercial release (separate from hiring demo)
- [ ] Physical printer and Windows scaling/keyboard QA.
- [ ] Controlled property pilot with explicit permission and privacy safeguards.
- [ ] Fix pilot-proven issues, code-sign installer and approve v1.0.0.

## Scope lock
No OTA/cloud sync, multi-property support, accounting, mobile application, revenue management or key encoding until the pilot. Real payment processor and key integrations are not claimed by this roadmap.

## Evidence template

| Check | Expected | Observed | Pass/fail | Artifact |
| --- | --- | --- | --- | --- |
| Windows build | CTest passes | Pending | Pending | Build log |
| Check-in | Arrival moves to In House | Pending | Pending | Screenshot/test log |
| Room move | Inventory and folio consistent | Pending | Pending | Screenshot/test log |
| Corrupt backup | Rejected; active state unchanged | Pending | Pending | Test log |
| Valid restore | Expected inventory and balances | Pending | Pending | Test log |

Record date, OS, hardware, commit, build configuration and actual outcomes for each run.
