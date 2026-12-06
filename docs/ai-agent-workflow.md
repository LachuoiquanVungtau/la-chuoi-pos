# How a restaurant builds software with AI coding agents

## The team
| Role | Who | Works where |
|---|---|---|
| Product owner, tester, release approver | The restaurant owner | Phone + the counter |
| Reviewer / implementer | Cloud AI coding agent | A cloud workspace with the repository |
| Build & deploy engineer | Local AI coding agent | A Windows PC with the Android toolchain, printers and deploy credentials |
| Staff (real users) | Cashiers & kitchen | The POS terminals |

The two agents **never share credentials**. The cloud agent can read and push code and open pull requests; only the local agent holds the deploy keys. They coordinate **through GitHub pull request comments**: the cloud agent posts numbered, copy-paste-ready instructions; the local agent executes them and posts evidence (test output, version IDs, screenshots) back on the PR.

## The rules every agent follows (`AGENTS.md`)
1. **No bare deploys.** Every deploy goes through a gate script that runs syntax checks and all regression suites, packages assets, and smoke-tests the live URL afterwards.
2. **Fast lane vs. safe lane.**
   - *Fast lane:* UI, reports, speaker, performance. Test environment first, then production in the same session.
   - *Safe lane:* anything that issues real e-invoices or overwrites lots of data. Stop at TEST, post evidence, and **wait for the owner's "ok duyệt" (approved)**.
3. **Never commit secrets, keystores, environment files or APKs.**
4. **Local database changes are additive only.**
5. **Every app build bumps the version.**
6. **Truth over green checkmarks.** A cross-check with the bank or the e-invoice provider must call the *real* third-party API; reading our own database and reporting "verified" is forbidden. Invoice details shown to staff come from the signed document, never re-generated.
7. **Update the project-state document and push after every session or release**, with rollback IDs for every deployed component.

## A day in the loop (real example, details anonymized)
| Time | What happened |
|---|---|
| 21:44 | Owner: "Write tomorrow's to-do list, then review everything while I sleep." |
| 22:00–02:00 | Cloud agent re-reviews the day's release and finds four issues (address validation too strict for real short addresses, old PIN still accepted offline, wrong rollback advice, rate limit too tight for shared office Wi-Fi). It fixes them on a branch with tests, opens a PR and writes the morning report. |
| 02:15 | Owner (awake briefly) answers one question in the doc: "ship it this morning". |
| 02:31 | Local agent deploys through the gate and posts version IDs. |
| 04:27 | Owner tests at the counter: the speaker is slow. Agent traces it to "night mode" ending at 05:15 while the shop opens at 05:00. Fixed: night mode now ends at 04:30. |
| 08:43 | First real web order of the day. Distance shows "—". Agent finds the province-merger address issue, fixes it, and adds the missing geocoding key. |
| 18:53 | Owner: "A customer ordered 100 cakes and staff had to tap + 100 times." Inline quantity entry ships that night. |

## Communication pattern that works
- **The owner writes in plain Vietnamese**, often with a photo of the POS screen.
- The cloud agent replies with **(1) what is wrong, in one sentence, (2) what it changed, (3) one short command to paste to the local agent**.
- Every instruction to the local agent says what **not** to do ("do not deploy the worker", "keep the auto-invoice switch OFF", "only delete rows by explicit id").
- The owner can verify anything from his phone: PR comments, a living to-do doc, and the dashboard.

## Mistakes we made, and the rule each one created
| Mistake | New rule |
|---|---|
| Test data ("TEST-…" shipment) left in production after "cleanup" | Cleanups must run a SELECT before and after, and post both. Test features on TEST, not production. |
| A query in instructions used a UTC timestamp where local time was meant | Instructions state the timezone explicitly. The executing agent double-checks timestamps. |
| Old default PINs survived in caches and fallbacks for three releases | "No defaults" rule, with a regression test that fails if a default appears. |
| A dashboard query referenced a column that didn't exist; an error-swallowing helper hid it | Reviews read every new SQL against the real schema. Agents review each other's merged work. |

## Testing strategy
- **Unit & regression:** 15 Node suites (invoicing, reconciliation, timeouts, security, anti-abuse, anomaly log; some run on a real in-memory SQLite) plus the Flutter test suite.
- **Simulation:** a seeded generator produces two full sales days (orders by hour, modifiers including negative ones, line discounts, cash / dynamic QR / static QR, voids, refunds, web orders, attackers, a network outage, the nightly invoicing job) together with a **ground-truth file**. The local agent plays staff (UI automation on an emulator running the Sandbox build), customers (browser automation), the bank (fake webhooks to TEST only) and attackers, then compares every total with the ground truth, to the đồng.
- **The owner at the counter** is the final test. Most UX bugs were found from his photos.
