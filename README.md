# Overdue Invoice Chaser

Two connected Make scenarios that chase unpaid invoices for you: reminders that get firmer the longer an invoice goes unpaid, that never repeat themselves — and that stop on their own the moment the invoice is paid.

## The problem it solves

Most late payment is an attention problem, not a refusal. But chasing by hand is awkward and inconsistent, so it slides — and the one time it doesn't slide, it risks reminding a client who paid yesterday. Both failures cost money: one in cash flow, one in goodwill.

## What it does

- **The collection run** checks the invoice sheet every morning. For each outstanding invoice it works out how many days past due it is and which reminder stage that means — from a friendly heads-up, through a polite follow-up, to a firm request for a payment date, to a final courteous reminder offering a call.
- The AI drafts each reminder from the invoice record only. It never invents fees, penalties, interest, new deadlines, or consequences, and it never threatens.
- After sending, the stage is written back to the sheet, so the same reminder never goes out twice and tomorrow's run picks up exactly where today's left off.
- **The payment run** listens for a payment report. When one arrives, it marks that invoice Paid with the date and reference — and since the collection run only ever reads outstanding invoices, the chasing stops by itself.

## Evidence it works

One final run, start to finish, on a seeded sheet of five fictional invoices (December 1, 2026) — full record in `TEST-RECORD.md`, canvases in `screenshots/`:

- Of four outstanding invoices, exactly two were chased: one due that day (stage 1) and one 16 days past due (stage 3). A not-yet-due invoice was skipped, and an invoice whose stage 2 had already been sent was not repeated.
- Both reminder emails are reproduced verbatim in the test record — amounts, invoice numbers, and due dates match the sheet exactly; the tone visibly escalates from stage 1 to stage 3; no invented fees or deadlines.
- A dummy payment then marked the 16-days-past-due invoice Paid, with date and reference recorded — removing it from every future run.

## Stack

Make · Google Sheets · Gmail · Anthropic Claude

## What a client version looks like

The same two scenarios wired to your invoicing or payment processor, so real payment events — not a manual report — stop the chasing. Your wording at each stage, a daily summary of what was sent and what got paid, and a named person who handles replies and decides when an account moves past the final reminder to a phone call.

---

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
