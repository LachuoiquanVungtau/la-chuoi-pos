# Case study: stopping ghost web orders in ~36 hours

> Details are anonymized. No IP addresses, phone numbers or identifiers of real people are published.

## The problem
Our website lets regulars order bánh cuốn for delivery. One evening, after closing, someone sent **five fake orders in sixteen minutes**: a rude name, a non-existent phone prefix, a vague address, and one order with 30 items. At 04:30, when the terminals woke from night mode, they rang every 15 seconds for each fake order until staff cancelled them by hand.

A week earlier, two other fake orders had arrived. Staff had assumed they were prank calls.

## Investigation
- The guard log showed **all five came through our own API**, from one domestic mobile-network IP.
- Three of them used an **API testing tool** rather than a browser.
- The attacker **rotated four phone numbers** to stay under the "2 orders per phone per hour" limit, and stopped exactly at the per-IP limit. Somebody had read the error messages.

## Defense in depth (six layers)
| # | Layer | Stops |
|---|---|---|
| 1 | **Real mobile prefixes only** (on the page and the server) | Made-up numbers |
| 2 | **Opening hours** for web orders (configurable without a deploy); a friendly "we're closed, see you tomorrow" message | Night-time spam; the 04:30 ringing |
| 3 | **Browser-only:** requests must come from our order page (Origin/Referer) and must not look like API tools | Copy-paste scripts |
| 4 | **Phone rotation detection:** at most 2 distinct numbers per IP per 30 minutes | The exact trick that was used |
| 5 | **Invisible human check** (privacy-friendly challenge), with an owner on/off switch on the dashboard; always on at night | Automated tools, even well-disguised ones |
| 6 | **New-customer confirmation:** first-time COD orders land in "call to confirm" and are not auto-printed in the kitchen | Whatever still gets through |

Plus operational fixes:
- The POS bell rings **at most 3 times per order** and stays quiet from 21:00 to 04:30.
- Staff get one button, **"Cancel & block number"**. Only the owner can unblock.

## Evidence & anomaly log
- Every attempt is logged, **including rejected ones**, with the reason: fake number, closed hours, API tool, rate limit, blocked number, failed human check.
- An IP is **auto-locked for 24 hours** after 2 staff-blocked orders in 30 days, or 10 *abusive* rejections in an hour. Normal customers who simply try to order at 21:00 never count toward a lock; that was a bug we caught in review.
- Retention is deliberate: normal rows 30 days; flagged rows 12 months, as evidence if the owner ever needs to file a report. Only the owner can view them or export them to CSV.
- The dashboard's anomaly center turns red when an IP is locked or rejections spike.

## What made it fast
- The owner photographed the POS screen at 04:51 and asked for a technical plan.
- By 05:33 the local agent had deployed layers 1, 2 and 6, enabled the spreadsheet auth gate, and verified the evidence: the orders had gone through the API, using an API tool and rotated numbers.
- Layers 3–5, the anomaly log and the owner switch followed the same morning. Every step was tested on TEST and on real phones (Chrome and in-app browsers) before production.

## Lessons
- **Read your own logs before guessing.** Our first hypothesis, that the attacker had bypassed the API, was wrong. The guard log proved it in one query.
- **Limits leak information.** Error messages taught the attacker our thresholds. Rejections now use plain, friendly wording.
- **Protect the staff, not just the server.** The worst part of the attack was the 04:30 ringing, not the data.
