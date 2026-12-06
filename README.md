<p align="center">
  <img src="assets/banner.svg" alt="La Chuoi POS — a restaurant system built in-house with AI coding agents" width="100%">
</p>

# La Chuoi POS

**A complete point-of-sale, online-ordering and e-invoicing system that a small Vietnamese *bánh cuốn* restaurant built for itself — with AI coding agents — and runs every day in production.**

> 🇻🇳 [Đọc bản tiếng Việt](#-giới-thiệu-tiếng-việt) · 📐 [Architecture](docs/architecture.md) · 🤖 [How we build with AI agents](docs/ai-agent-workflow.md) · 🛡️ [Case study: stopping ghost orders in 36 hours](docs/case-study-ghost-orders.md) · 🧾 [Operations playbook](docs/operations.md)

---

## Why this exists

Off-the-shelf POS software in Vietnam is built for the average shop. Our restaurant is not average:

- **Dine-in, takeaway and delivery at one counter.** The same staff handle all three, often for the same customer.
- **Breakfast rush.** We open at 05:00. Most of the day's orders arrive before 09:00, on three landscape Android POS terminals.
- **Customers change dishes constantly.** "Spicy", "no herbs", "extra pork roll", "*less* pork roll, cheaper please" — modifiers that add *or subtract* money.
- **Money arrives in many ways.** Cash, dynamic QR on the receipt, a static QR printed on the counter, delivery COD, and orders from our own website.
- **E-invoicing is mandatory.** Sales must be invoiced electronically, and the books must agree to the đồng.

So the owner — a restaurateur, not a professional developer — decided to build exactly what the restaurant needs, using AI coding agents as the engineering team, and himself as product owner, tester and release manager.

## What it does

| Area | Highlights |
|---|---|
| 🧾 **POS (Android, Flutter)** | Table map, takeaway codes, large touch-first modifier chips grouped into *customer requests / add-ons (+) / remove-ons (−)*, inline quantity entry (100 cakes = type "100", not tap + 100 times), line discounts, table merge, void with reason, refunds, kitchen & receipt printing, shift close. **Works offline**; syncs when the network returns. |
| 🔊 **Payment speaker** | Reads incoming bank transfers aloud within seconds. Three independent tiers (edge worker → cloud function → spreadsheet backend) with automatic failover. Quiet "night mode" to save battery and quota. |
| 🌐 **Online ordering** | Mobile web menu with live stock, delivery-fee calculation and real road-distance estimates, order chat, and order tracking for the customer. |
| 🛵 **Delivery** | In-house shipper book plus third-party courier integration; distance, COD settlement and per-shipper daily ledger. |
| 🧮 **E-invoicing & reconciliation** | Bank payments are matched to POS orders by an exact payment code (never by guessing on amount and time), and e-invoices are prepared from the matched orders. Anything that does not match is flagged for the owner to review. A nightly job runs in **report-only mode** until the owner flips the switch. |
| 📊 **Owner dashboard** | Revenue by day / payment method / dish (including modifier money), cash audit, a 7-category **anomaly center** (ghost web orders, voids, heavy discounts, stuck deliveries, bank-vs-POS gaps, silent terminals), and owner-only switches. |
| 🛡️ **Abuse protection** | Six independent layers against fake web orders — see the [case study](docs/case-study-ghost-orders.md). |

<p align="center">
  <img src="assets/pos-item-editor.svg" alt="Item editor mock-up: big modifier chips grouped by free / add-on / remove-on" width="80%">
  <br><em>Item editor (illustration, fictional data). Staff use modifiers constantly and discounts rarely, so modifiers get the big default tab.</em>
</p>

## Architecture at a glance

```mermaid
flowchart LR
  subgraph Store["🏪 In the restaurant"]
    POS1["POS terminal ×3<br/>Flutter · local SQLite<br/>offline-first"]
    PRN["Kitchen & receipt printers"]
  end
  subgraph Edge["☁️ Edge (serverless)"]
    API["Admin / order API<br/>(edge workers)"]
    DB[("Edge SQL database<br/>orders · bank tx · logs")]
    OBJ[("Object storage<br/>menu images · APK releases")]
    BOSS["Owner dashboard"]
    WEB["Customer web menu"]
  end
  SHEET["Spreadsheet backend<br/>(config & 48-hour mirror)"]
  BACKUP["Backup speaker<br/>(cloud functions)"]
  BANK["Bank webhook<br/>(payment gateway)"]
  EINV["Government e-invoice<br/>provider API"]
  COURIER["Courier API"]

  POS1 <-- "token-signed sync" --> API
  POS1 --> PRN
  WEB --> API
  BOSS --> API
  API <--> DB
  API <--> OBJ
  API <--> SHEET
  BANK --> API
  BANK --> BACKUP
  BACKUP -. "failover" .-> POS1
  API --> EINV
  API <--> COURIER
```

Full write-up: **[docs/architecture.md](docs/architecture.md)**.

<p align="center">
  <img src="assets/anomaly-center.svg" alt="Owner dashboard anomaly center mock-up" width="80%">
  <br><em>Owner dashboard: anomaly center (illustration, fictional data).</em>
</p>

## Built by a restaurant owner + AI coding agents

This is the interesting part. Nobody on the team is a full-time software engineer. The system was written and is maintained by AI coding agents, directed by the owner in plain Vietnamese, with a strict human-in-the-loop process:

- 🧠 **Agents as the engineering team.** One agent reviews and writes code in the cloud; another runs on a local Windows "build machine" with the Android toolchain and deploy credentials. They hand work to each other through **GitHub pull requests and PR comments**, never through shared secrets.
- 📜 **A project constitution (`AGENTS.md`).** Every agent reads the same rules: never deploy by hand (only through a gated deploy script), never commit secrets, never change a SQLite column destructively, always bump the app version, never "guess" an invoice match.
- 🚦 **Fast lane vs. safe lane.** UI and reporting changes go straight to production after automated tests on a TEST environment. Anything that touches real e-invoices or large data writes **stops at TEST and waits for the owner's "ok duyệt" (approved)**.
- 🧪 **Tests before trust.** 15 regression suites run in the deploy gate; Flutter tests run on every APK build; a two-day sales simulation (≈ 80–250 orders, bank webhooks, attackers, nightly invoicing job) replays real-world usage on the TEST environment.
- 🔁 **Overnight reviews.** While the owner sleeps, an agent re-reviews everything shipped that day and leaves a morning report with fixes ready as a PR.

Read the full process: **[docs/ai-agent-workflow.md](docs/ai-agent-workflow.md)**.

## By the numbers (illustrative, rounded)

| | |
|---|---|
| POS terminals in daily use | 3 |
| Payment-speaker failover tiers | 3 |
| Independent anti-ghost-order layers | 6 |
| Regression test suites in the deploy gate | 15 |
| Production releases during the week documented here | 10+ (v20.64 → v20.75) |
| Time from "5 ghost orders at 23:10" to full fix in production | ≈ 36 hours |

## What we learned

1. **Real users find the bugs tests don't.** A button that "felt stiff" turned out to be rendered *outside* the touch area once the on-screen keyboard opened on a short landscape screen. A photo from the owner beat every unit test.
2. **Money must be conserved everywhere, not just at checkout.** Adding "remove-on" modifiers (negative prices) was a 20-line UI change — and a review of every place a line price is used (dashboard, invoices, spreadsheet sync, menu sync between terminals) found four places that silently ignored modifier money.
3. **Defaults are the enemy of security.** Old hard-coded PINs survived three releases in caches and fallbacks. We now treat "no default" as a rule, and test for it.
4. **Report-only first.** Anything that issues official documents runs in report-only mode for days before it is allowed to issue real documents.
5. **Agents are fast; owners decide.** The agents propose; the owner approves anything irreversible. That single rule kept a fast-moving week safe.

## What I'd build next with Grok

Plans, not shipped features. These are the next things I want to try, each on the TEST environment first and under the same owner-approval rules as everything else:

- **End-of-day briefing in Vietnamese.** Read the day's sales, voids, discounts and anomaly log, then give the owner a short spoken summary: what sold, what looked unusual, what to check tomorrow morning.
- **"Why is this flagged?"** One tap on an anomaly explains in plain language why it was raised and what the staff did around it, so the owner does not have to read raw logs.
- **Menu setup from a photo.** Photograph a handwritten price list or a new dish, get a draft menu item with modifiers (including "less X, cheaper" options) for the owner to approve.
- **Web-order helper.** Answer customers' common questions (opening hours, delivery area, what is in a dish) before they order, and hand over to staff for anything else.
- **A second coding agent in the loop.** Try Grok Build as a reviewer or local agent in the existing multi-agent workflow and compare it honestly against the current setup.

## About this repository

- This repository is a **public showcase**. The production source code, infrastructure identifiers, credentials, customer data and business figures are **private and intentionally not included**.
- All screenshots here are **illustrations with fictional data**. Names, phone numbers, addresses, bank accounts and amounts are made up.
- Documentation is licensed **CC BY 4.0** — see [LICENSE](LICENSE).

---

## 🇻🇳 Giới thiệu (tiếng Việt)

**La Chuoi POS** là hệ thống bán hàng, đặt món online và hóa đơn điện tử do **một quán bánh cuốn ở Việt Nam tự làm**, với **các trợ lý AI lập trình** đóng vai đội kỹ sư. Hệ thống đang chạy thật mỗi ngày tại quán.

**Vì sao tự làm?** Phần mềm có sẵn không hợp với cách quán vận hành: một quầy phục vụ cả ăn tại chỗ, mang đi và giao hàng, mở cửa từ 5 giờ sáng, khách đổi món liên tục (thêm topping, bớt topping), tiền về bằng nhiều đường (tiền mặt, QR động, QR tĩnh, COD, web), và bán hàng phải xuất hóa đơn điện tử.

**Cách làm:** Chủ quán ra yêu cầu bằng tiếng Việt và duyệt mọi bước quan trọng. AI viết code, kiểm thử và rà soát. Các AI làm việc với nhau qua GitHub: một AI viết và rà soát code trên Cloud, một AI chạy ở máy tính tại chỗ để build app và đưa lên bản thật. Mọi việc đều theo bộ luật chung `AGENTS.md`: không deploy tay, không đưa mật khẩu lên GitHub, việc liên quan hóa đơn thật thì dừng ở bản TEST chờ chủ quán duyệt.

**Nổi bật:**
- Máy POS chạy được khi mất mạng, có mạng lại thì tự đồng bộ.
- Loa đọc tiền chuyển khoản với 3 tầng dự phòng.
- 6 lớp chặn đơn ma trên web.
- Đối soát tiền chuyển khoản với đơn hàng theo mã thanh toán, chuẩn bị hóa đơn điện tử.
- Trang chủ quán có trung tâm cảnh báo bất thường.
- Kiểm thử mô phỏng 2 ngày bán hàng thật.

**Dự định thử với Grok** (chưa làm, đều chạy thử ở bản TEST trước):
- Tóm tắt cuối ngày bằng giọng nói cho chủ quán: bán gì, có gì bất thường, sáng mai cần kiểm tra gì.
- Bấm vào một cảnh báo để xem giải thích dễ hiểu vì sao nó bị gắn cờ.
- Chụp ảnh bảng giá hoặc món mới, ra bản nháp món và tùy chọn để chủ quán duyệt.
- Trả lời câu hỏi thường gặp của khách trên web trước khi đặt món.
- Thử Grok Build làm một AI rà soát code trong quy trình hiện tại.

Toàn bộ hình ảnh trong kho này là **minh họa với dữ liệu giả**. Mã nguồn thật, tài khoản, số liệu kinh doanh và thông tin khách hàng **không** được công bố.
