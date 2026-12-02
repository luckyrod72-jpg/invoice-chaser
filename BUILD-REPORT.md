# B4 Build Report — Overdue Invoice Chaser, Wave 1

Claude-1 was the only builder on this build. Nobody else edited either scenario.

## What was built

Two Make scenarios in Rod's org. Both are **off** and must be switched on deliberately.

| Scenario | Make ID | Trigger | Modules |
|---|---|---|---|
| B4 — Overdue Invoice Chaser: Collection | 7268039 | Schedule, daily 09:00 (org timezone); Run once for tests | Search Rows → Set variables ×2 → filter → Claude → Gmail send → Update Row |
| B4 — Overdue Invoice Chaser: Payment Update | 7268040 | Custom webhook "B4 — Payment recorded (test)" | Webhook → Search Rows → filter → Update Row → Webhook response |

The two-scenario split is kept, as the Maker Zero write-up describes. It keeps the design coherent:
- Chasing is a scheduled sweep of the sheet.
- Payment is an event that has to land immediately.
- Both write to the same sheet, so neither needs to know about the other.

Test sheet: `B4 TEST — Dummy Invoices (fictional data only)`, created in Rod's Drive for this build, with fictional clients and `@example.com` addresses.

## Test result

The one final run passed end to end. Evidence is in `TEST-RECORD.md`.

**Collection run:**
- Read 4 outstanding rows.
- Chased only the due invoice (INV-1002, stage 1) and the overdue one (INV-1003, stage 3).
- Skipped the not-yet-due invoice (INV-1001) and the one whose stage had already been sent (INV-1005). The paid invoice (INV-1004) was never read.
- Both reminders arrived in the test inbox.
- Both rows recorded the stage and date sent.

**Payment run:** one dummy payment flipped INV-1003 to Paid, with its date and reference.

## Placeholders the owner must fill

In the exported blueprints:

| Placeholder | Where | What to put |
|---|---|---|
| `GOOGLE_SHEETS_CONNECTION_PLACEHOLDER` | Collection modules 1, 5; Payment modules 2, 3 | Your Google Sheets connection (the build used Rod's existing "My Google connection") |
| `GMAIL_SEND_CONNECTION_PLACEHOLDER` | Collection module 4 | Your Gmail send connection (the build used "roderick's Gmail connection") |
| `ANTHROPIC_CONNECTION_PLACEHOLDER` | Collection module 3 | Your Anthropic connection (the build used ID 8682888) |
| `INVOICE_SPREADSHEET_ID_PLACEHOLDER` | Every Sheets module, in both scenarios | The real invoice tracker. It must be the **same sheet in both scenarios** |
| `INVOICE_SHEET_TAB_PLACEHOLDER` | Every Sheets module | The tab name (columns A–L as listed in the README) |
| `TEST_INBOX_PLACEHOLDER` | Collection module 2, variable `testInbox` | Your test address while testing. **Leave it empty to go live.** Reminders then go to each row's Contact Email, and the `[TEST]` subject prefix disappears |
| `SENDER_NAME_PLACEHOLDER` | Collection module 2, variable `senderName` | The name the reminders are signed with |
| `PAYMENT_WEBHOOK_PLACEHOLDER` | Payment module 1 | A new custom webhook. For production, consider swapping in your payment app's own "payment succeeded" trigger and mapping its invoice ID |

Also check these, which are not placeholders:
- **Business timezone.** `America/Los_Angeles` appears in "today" (Collection module 2) and in the Paid Date fallback (Payment module 3). Change it if the business is elsewhere.
- **Schedule time.** Daily at 09:00, in the Make org's timezone.
- **Stage bands.** Collection module 6: due to 6 days late, 7–13, 14–20, 21 or more.

## What changed from the source design, and why

1. **n8n → Make**, as the build prompt requires. The source flow was read for its logic only. Nothing was imported into n8n.
2. **OpenAI GPT-4.1 → Anthropic Claude.** The source's AI step is legacy. The build uses Make's current Anthropic "Create a Message" module with `claude-sonnet-5-5`, on registry connection 8682888. No new Anthropic connection was created.
3. **How reminders are timed.**
   - The source chased only when days since the invoice was *sent* equalled exactly 7, 14, 21 or 28. A missed or late run silently skipped that reminder.
   - This build measures days past the *due date*, groups them into stages, and records **Last Stage Sent** back to the sheet.
   - A late run still sends the right stage, and the same stage is never sent twice. This is the prompt's "never double-chase the same stage" rule.
4. **Drafts → sends.** The source created Gmail drafts. The prompt's design sends the reminder, so the build sends, with every test send routed to the test inbox by the `testInbox` override.
5. **Who writes the email.**
   - In the source, the AI could only adjust four fixed templates signed "Nick".
   - Here the AI drafts each reminder from the invoice record, with stage-matched tone and strict facts-only rules: no fees, penalties, interest, invented dates, deadlines or threats.
   - The sign-off is a placeholder.
6. **Removed: the source's Gmail-history check.** The source looked up recent emails with the client and skipped a reminder if the invoice had been discussed in the last 72 hours.
   - The chain in the build prompt does not include this step, so Wave 1 leaves it out and relies on the stage record instead.
   - **Gap:** a client who replied yesterday can still get a reminder today.
   - **Fix:** add a Gmail search plus a "discussed in the last 72 hours?" check before the send. This is listed first under the README's production additions.
7. **Added: the Payment Update scenario** (webhook → find invoice → mark Paid → acknowledge). It is the second scenario the write-up describes, and the enclosed n8n flow didn't contain it.
8. **Removed from the source demo:** the hard-coded sheet ID, the n8n credential references, the "Nick" sign-offs and the `gpt-4.1` model. None of them carry over.

## Sanitization of the blueprints

The exported blueprint files contain:
- no API keys, tokens or webhook URLs;
- no real email addresses;
- no real workbook, sheet or business names;
- no connection, hook, team or org IDs.

Make's editor-only metadata was also stripped: run samples (which held the test sheet ID) and the setup-validation cache.

Both files were then scanned for each of those patterns, plus every name in the test data. Nothing turned up: the only hit was the parameter name `max_tokens`.

Each sanitized file was hashed against the live scenario, with that same sanitization applied in the browser. Both scenarios matched module for module (`204f8d21996e4c23` collection, `7640890a4a311c2d` payment), so the files are exactly what ran.

## Loose ends

- Two development-run reminders (5:31 PM, with the wording fault later fixed) are in the test inbox next to the final-run pair. Delete them whenever you like; the record points only at 5:34 PM.
- The test sheet now shows INV-1003 as Paid and INV-1002 at stage 1. Reset it to the seed values in `TEST-RECORD.md` §1 before any re-test.
- Both scenarios are off. Turning on Collection with the test inbox still set means one daily batch of `[TEST]` reminders to the test inbox.
- The scenarios still use the test sheet and the test webhook. Point them at the real tracker only together with the go-live switch above.
