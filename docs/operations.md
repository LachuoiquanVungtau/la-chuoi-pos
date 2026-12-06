# Operations playbook

## Daily rhythm
| Time | What the system does | What people do |
|---|---|---|
| 04:30 | Terminals leave night mode (3–7 s polling) | — |
| 05:00 | Web orders open | Staff open the shop |
| 05:00–20:30 | Selling. Payment speaker reads each transfer. Web orders appear on the POS (new customers flagged "call to confirm"). | Staff take orders, confirm web orders, call shippers |
| 20:30 | Web orders close ("we're closed" message) | End-of-day report and print |
| 21:00 | POS web-order bell goes quiet | — |
| 22:00 | Nightly reconciliation (report-only) | — |
| 22:30 | Night mode (60 s polling) | — |
| Morning | — | Owner glances at the dashboard: anomaly center, reconciliation report |

## Releases
1. Change on a branch → regression suites → **TEST** environment.
2. Fast lane: same session to production. Safe lane: wait for the owner's approval.
3. Worker deploys only through the gate script; each one records **new version ID + rollback version ID**.
4. App releases: Flutter analyze + tests → signed APK (same signing key, higher version) → install on one terminal → owner checks → push over-the-air to the others **when tables are free** (usually after closing).
5. Merge to `master`, tag `vXX.YY-prod`, update the project-state document.

## Rollback
- **Workers:** roll back to the recorded version ID (seconds).
- **Feature flags:** most risky behaviours (spreadsheet auth gate, new-customer confirmation, human check, automatic invoicing) have a switch; turning a flag off takes effect immediately.
- **POS app:** *never downgrade*. Android requires uninstalling to go back, which would wipe local data. Instead: turn off the flag, keep selling, ship a higher version.
- **Signing key:** backed up in three places. Losing it would force an uninstall on every terminal.

## Security basics
- No default PINs anywhere: owner, staff, report and speaker PINs are set by the owner in the dashboard and stored only as hashes.
- Per-terminal tokens for the spreadsheet and the API. Anonymous calls are rejected.
- Secrets live only in the platform secret store and an untracked local folder. Never in git.
- Owner-only views (anomaly log, CSV export, unlock) require the owner PIN; staff get 403.
- All repositories with real code are private.

## Things that are deliberately manual
- Turning on automatic e-invoicing: done by the owner, after several days of report-only results that match the orders to the đồng.
- Unblocking a phone number or an IP.
- Approving anything in the safe lane.
