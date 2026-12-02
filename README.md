# Overdue Invoice Chaser (B4)

## What this does

Unpaid invoices get chased for you. Every morning it checks your invoice sheet, and each invoice that is due or overdue gets a polite reminder by email. The reminders get firmer the longer the invoice goes unpaid, and the same reminder never goes out twice. When a payment comes in, the sheet marks that invoice Paid straight away, so the reminders stop by themselves.

The implementation is in **Make** (two connected scenarios). The source design was an n8n flow; it was rebuilt in Make, not imported into n8n.

## Canvas

**Scenario 1 — Collection** (runs on a schedule; *Run once* for manual testing)

![Collection scenario canvas](screenshots/02-canvas-collection-final-run.jpg)

**Scenario 2 — Payment Update** (runs the moment a payment is reported)

![Payment Update scenario canvas](screenshots/08-canvas-payment-update-final-run.jpg)

## How it works

Both scenarios point at the **same invoice sheet**, which is what keeps chasing and payments in sync.

**Collection scenario**

1. **Schedule trigger:** daily at 09:00, in the Make org's timezone. You can also click *Run once* for a manual test run.
2. **Read outstanding invoices** (Google Sheets, Search Rows): every row whose Status is `Outstanding`.
3. **Normalize fields** (Set variables): today's date, days past due (today minus Due Date), the contact's first name, and the last reminder stage already sent.
4. **Stage + recipient** (Set variables):
   - Works out the reminder stage from days past due: not yet due = 0, due to 6 days late = 1, 7–13 = 2, 14–20 = 3, 21 or more = 4.
   - Works out who receives the email. While a test inbox is set, every email goes to the test inbox and never to the client.
5. **Filter: due or overdue, stage not yet chased.** An invoice only passes if:
   - its stage is above 0;
   - its stage is higher than the Last Stage Sent recorded on the sheet;
   - it is still Outstanding.

   Not-yet-due invoices, paid invoices and stages already chased stop here. The scenario handles invoices one at a time.
6. **Draft reminder** (Anthropic Claude, Create a Message): writes the email body from the invoice record only.
   - The tone follows the stage: a friendly heads-up, then a polite follow-up, then a firm request for a payment date, then a final courteous reminder offering a call.
   - It is told never to invent fees, penalties, interest, new due dates, deadlines or consequences, and never to threaten.
7. **Send reminder** (Gmail): subject `Invoice <number>: <stage label>`. Test runs add a `[TEST]` prefix.
8. **Record stage sent** (Google Sheets, Update a Row): writes the stage into Last Stage Sent and today's date into Last Reminder Date. The next run will not repeat that stage.

**Payment Update scenario**

1. **Payment recorded** (custom webhook): receives `invoice_id`, `amount`, `paid_date` and `reference` from whatever records the payment.
2. **Find the invoice** (Google Sheets, Search Rows): the row whose Invoice ID matches.
3. **Filter: invoice found and not already paid.**
4. **Mark paid** (Google Sheets, Update a Row):
   - Status becomes `Paid`.
   - Paid Date is the payment's date, or today if none was sent.
   - Payment Reference is the reference sent with the payment.

   The Collection scenario only reads Outstanding rows, so it stops chasing this invoice.
5. **Acknowledge** (webhook response): returns `200` and a small JSON confirmation to the sender.

**Invoice sheet columns** (A–L, header row 1): Invoice ID · Business · Contact Name · Contact Email · Amount · Issue Date · Due Date (YYYY-MM-DD) · Status (`Outstanding` / `Paid`) · Last Stage Sent (0–4) · Last Reminder Date · Paid Date · Payment Reference.

## What it takes to run

- **Make**, the account that runs both scenarios (operations: roughly 3 per invoice read plus about 5 per reminder sent).
- **Google Sheets**, the invoice tracker, through a Google connection in Make.
- **Gmail**, the address the reminders are sent from, through a Gmail connection in Make.
- **Anthropic (Claude)**, an API connection in Make, used to draft each reminder.
- **Something that reports payments** to the webhook: a payment processor, an invoicing app, or a person submitting a form. The webhook accepts JSON POST or query-string GET.

To import: in Make, create a new scenario, choose *Import Blueprint* from the ⋯ menu, and select a file in `blueprints/`. Do this once per file. Then fill in the placeholders listed in `BUILD-REPORT.md`.

## What a production version adds

- **Error handling:**
  - A blank or malformed Due Date or Amount should route the row to a "needs attention" list instead of stopping the run.
  - A failed send should retry, and should never be recorded as sent.
  - Payments that don't match an invoice ID, and partial payments, should go to a person instead of being ignored or marked Paid.
- **Conversation awareness.** The source flow checked the Gmail thread and skipped a reminder if the invoice had been discussed in the last 72 hours. This version does not, yet. Production should add that check before the send, so a client who replied yesterday doesn't get a reminder today.
- **Monitoring:**
  - A daily summary: reminders sent, invoices paid, rows skipped and why.
  - An alert if either scenario errors or stops running.
- **Real payment trigger.** Replace the generic webhook with the payment processor's own "payment succeeded" event, and match on invoice ID.
- **A named person responsible for the result.** One owner who reads the daily summary, handles replies and exceptions, and decides when an account moves past stage 4 to a phone call.
- **Go-live switch.** Clear the test inbox value so emails go to each client's Contact Email, then turn the Collection scenario on. Both scenarios were left **off** after testing.

---

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
