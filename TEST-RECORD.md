# B4 Test Record — one final run, start to finish

Everything below comes from a single final run on **2026-12-01**, in this order:
1. Sheet reset to seed.
2. Collection run.
3. Payment Update run.

Dummy data only. Every email went to the test inbox Rod controls. No real client address or real invoice sheet was touched.

| | |
|---|---|
| Builder | Claude-1 (sole builder on B4) |
| Platform | Make, Rod's org (us2 zone) |
| Test sheet | `B4 TEST — Dummy Invoices (fictional data only)`, tab `Invoices`, created for this build |
| Test inbox | Rod's Lead Sweep test inbox (the `testInbox` variable; `TEST_INBOX_PLACEHOLDER` in the exported blueprint) |
| Connections used | Gmail: "roderick's Gmail connection" · Anthropic: connection ID 8682888 (the only one) · Google Sheets: Rod's existing "My Google connection" (the one his working Sheets scenarios use) |
| AI model | claude-sonnet-5-5 (Anthropic Claude, Create a Message), temperature 0.3, max 500 tokens |

## 1. Sheet before the run (seed state)

*[Image from the run — "Sheet before" — not retained in this repo; the results it showed are recorded in the tables and text around it.]*

| Invoice | Contact | Amount | Due Date | Status | Last Stage Sent | Days past due (12-01) | Expected |
|---|---|---|---|---|---|---|---|
| INV-1001 | Marisol Vega | 1,250.00 | 2026-12-15 | Outstanding | 0 | −14 (not yet due) | skip |
| INV-1002 | Owen Pratt | 640.00 | 2026-12-01 | Outstanding | 0 | 0 (due today) → stage 1 | **chase, stage 1** |
| INV-1003 | Priya Nandakumar | 3,480.00 | 2026-11-15 | Outstanding | 0 | 16 → stage 3 | **chase, stage 3** |
| INV-1004 | Sam Ortiz | 410.00 | 2026-11-19 | Paid | 1 | — | skip (paid; not read) |
| INV-1005 | Grace Lindqvist | 875.00 | 2026-11-22 | Outstanding | 2 | 9 → stage 2 | skip (stage 2 already sent) |

## 2. Collection scenario — final run

- Execution ID `1796175281319_6daa0eb1f11a481f8ff2231abb8b5aa8`.
- Run once (manual) at 2026-12-01 17:34:41 PT.
- Status: **success**. 15 operations, 8.7 s.

| Module | Bundles | Result |
|---|---|---|
| 1 Read outstanding invoices (Search Rows) | 1 op → 4 rows | INV-1001, 1002, 1003, 1005 (Status = Outstanding). INV-1004 is Paid, so it was not read. |
| 2 Normalize fields | 4 | |
| 6 Stage + recipient | 4 | |
| Filter: due or overdue, stage not yet chased | **2 of 4 passed** | INV-1002 (stage 1 > 0) and INV-1003 (stage 3 > 0). INV-1001 was stopped at stage 0. INV-1005 was stopped because stage 2 is not above Last Stage Sent 2. |
| 3 Draft reminder (Claude) | 2 | model claude-sonnet-5-5, stop reason `end_turn` (screenshot below) |
| 4 Send reminder (Gmail) | 2 | both delivered to the test inbox |
| 5 Record stage sent (Update a Row) | 2 | rows 3 and 4 updated |

*[Image from the run — "Collection canvas, final run" — not retained in this repo; the results it showed are recorded in the tables and text around it.]*
*[Image from the run — "Claude module output, final run" — not retained in this repo; the results it showed are recorded in the tables and text around it.]*

### Emails received in the test inbox (5:34 PM, verbatim)

**[TEST] Invoice INV-1002: Payment reminder** (stage 1)

> Hi Owen,
>
> This is a friendly heads-up that invoice INV-1002 for $640.00 is due on 2026-12-01. It was issued to Brightwater Pool Care on 2026-11-01.
>
> If it has already been paid, please reply and let me know so I can update our records. If anything on the invoice is unclear, just reply and I'll be glad to help.
>
> Thanks,
> Roderick

**[TEST] Invoice INV-1003: Overdue, please confirm a payment date** (stage 3)

> Hi Priya,
>
> Invoice INV-1003 for $3,480.00, issued to Lantern Peak Roofing, was due on 2026-11-15 and is now 16 days past due. We have not yet received payment.
>
> Please reply with the date you plan to send payment so we can update our records.
>
> If the invoice has already been paid, let me know and I'll look into it on our end. And if anything on the invoice is unclear, tell me what it is and I'll help get it resolved.
>
> Thanks,
> Roderick

Checks:
- The amount, invoice number and due date match the sheet exactly.
- No fees, penalties, interest, deadlines or threats.
- The tone escalates from stage 1 to stage 3.
- Nothing went to the fictional `@example.com` client addresses: the recipient was the test inbox override.

*[Image from the run — "Test inbox list" — not retained in this repo; the results it showed are recorded in the tables and text around it.]*
*[Image from the run — "INV-1003 as received" — not retained in this repo; the results it showed are recorded in the tables and text around it.]*
*[Image from the run — "INV-1002 as received" — not retained in this repo; the results it showed are recorded in the tables and text around it.]*

The inbox list also shows two earlier **5:31 PM** copies. Those come from the development run, before the prompt fix, and are not part of this record. See "Before the final run" below.

### Sheet after the Collection run

*[Image from the run — "Sheet after collection" — not retained in this repo; the results it showed are recorded in the tables and text around it.]*

| Invoice | Last Stage Sent | Last Reminder Date | Changed? |
|---|---|---|---|
| INV-1001 | 0 | — | no |
| INV-1002 | **1** | **2026-12-01** | yes |
| INV-1003 | **3** | **2026-12-01** | yes |
| INV-1004 | 1 | 2026-11-19 | no |
| INV-1005 | 2 | 2026-11-29 | no |

Every other column was left exactly as it was.

## 3. Payment Update scenario — final run

- Execution ID `1796175401286_c26446bf5aae45658a8cd22404c16581`.
- Run once (manual, listening) at 2026-12-01 17:36:41 PT.
- Status: **success**. 4 operations.
- Dummy payment sent to the webhook: `invoice_id=INV-1003`, `amount=3480.00`, `paid_date=2026-12-01`, `reference=DUMMY-PAY-FINAL-01`. It was sent as a query-string GET because the browser blocks a cross-site POST. In production, a payment processor POSTs JSON; the webhook accepts both.

| Module | Bundles | Result |
|---|---|---|
| 1 Payment recorded (webhook) | 1 | payload received |
| 2 Find the invoice | 1 | row 4 (INV-1003) |
| Filter: invoice found and not already paid | 1 of 1 passed | Status was Outstanding |
| 3 Mark paid | 1 | Status, Paid Date and Payment Reference updated |
| 4 Acknowledge | 1 | 200 + JSON |

*[Image from the run — "Payment Update canvas, final run" — not retained in this repo; the results it showed are recorded in the tables and text around it.]*

### Sheet after the Payment Update run

*[Image from the run — "Sheet after payment" — not retained in this repo; the results it showed are recorded in the tables and text around it.]*

| Invoice | Status | Paid Date | Payment Reference |
|---|---|---|---|
| INV-1003 | Outstanding → **Paid** | — → **2026-12-01** | — → **DUMMY-PAY-FINAL-01** |

Its Last Stage Sent (3) and Last Reminder Date stayed as they were. The next Collection run reads only Outstanding rows, so INV-1003 will not be chased again.

## Before the final run (not part of the record above)

Two development passes ran first. Both sent only to the test inbox.

1. **Collection.**
   - The first attempt stopped at the Claude step: `max_tokens` had been sent as text instead of a number. Fixed.
   - The second attempt sent two reminders at 5:31 PM. Reading them showed a wording fault: the email called the invoice "from" the client's business. The prompt was corrected so the business is named as the customer who owes the invoice. A ban on invented deadlines and $1,234.56 amount formatting were added at the same time.
2. **Payment Update.** One dummy payment (`DUMMY-PAY-DEV-01`) confirmed the path worked.

Afterwards the sheet was reset by hand to the exact seed state shown in section 1. The final run above was then made from start to finish.
