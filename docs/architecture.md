# Architecture

## 1. Context

| Actor | Channel | Can do |
|---|---|---|
| Resident | WhatsApp | Ask about own dues, payment history, society expenses and balance, vendor contacts; get a Pay now link; send a payment screenshot |
| Admin (secretary, treasurer) | WhatsApp + Ledger Insights (admin.torvi.in) | Everything a resident can, plus society-wide views, AI summary, exports, dues reminders, and recording or confirming payments. **The AI never writes money.** |
| Treasurer | The society's ledger sheet, WhatsApp, admin.torvi.in | Enters payments and expenses in the sheet as before, or confirms residents' payments with a button |
| Owner (Torvi) | Control Tower (console.torvi.in) | Onboard, pause and archive societies, manage their people, see each society's totals and export its records. Changes are logged |

External systems: Meta WhatsApp Cloud API, Amazon Bedrock, Google Sheets API, UPI apps (via a signed pay link), Cloudflare Pages. Planned: a UPI payment gateway.

## 2. Components

### Resident and admin chat (WhatsApp)

| Component | Responsibility |
|---|---|
| **Webhook Lambda** | Single entry point behind a Lambda Function URL. Verifies Meta's HMAC signature, deduplicates retries, rate-limits, notes known prompt-injection phrases in the log, resolves the sender's flat, role and society from DynamoDB, checks the society is active, then puts the message on a queue. Returns 200 to Meta quickly. Unknown numbers stop here, at zero AI cost. |
| **SQS FIFO queue** | One message group per person, so each person's messages are answered in order and a slow answer holds up nobody else. |
| **Worker Lambda** | Takes a message from the queue, sends the first-time welcome and privacy message, invokes the agent with server-set session attributes, sends the reply. A payment screenshot is read by an AI model in India and passed to the treasurer to confirm. |
| **Bedrock Agent** | Claude (a small, fast model) running a tool-use loop. Chooses tools, interprets results, replies in the user's language. Receives `flat_no`, `role` and `society_id` as session attributes — never from the message text. |
| **Tools Lambda** | One Lambda with an internal router for all agent tools. Every function checks role and flat from session attributes first. Read tools: dues, history, receipts, society expenses, society balance, pay link, and committee figures for admins. Admin action: send dues reminders (preview, then confirm). `recordPayment` and `recordExpenses` are switched off and write nothing. |
| **Knowledge Base** | Bedrock KB over society documents (vendor directory, old society totals), stored in Amazon S3 Vectors in Mumbai. Each search is limited to the asker's own society. No flat's dues or payments are in the KB; they come from DynamoDB through access-controlled tools. |

### Data in (ledger sync)

| Component | Responsibility |
|---|---|
| **Ledger sync Lambda** | Reads the society's ledger sheet through the Google Sheets API (service account key in Secrets Manager) on a schedule. Upserts flat rows, expenses and the balance block into the society's ledger table; unchanged rows are not rewritten. Months that don't reconcile are held back, and warnings go to SNS. |

### Admin web (Ledger Insights, admin.torvi.in)

| Component | Responsibility |
|---|---|
| **Web app** | Month and year views, defaulters, charts, CSV/PDF export, AI summary and questions, dues reminders, payments. Plain JavaScript, static on Cloudflare Pages. |
| **Admin API Lambda** | Passwordless sign-in: a one-time code is sent as a WhatsApp authentication template; only an HMAC of the code is stored, for 5 minutes, with limited tries. Success returns a signed session token. Every request re-reads role, status and society from the database, so revocation is immediate. AI summaries use a direct Bedrock model call over figures the API has already computed. |

### Owner (Control Tower, console.torvi.in)

| Component | Responsibility |
|---|---|
| **Console SPA + platform API Lambda** | Owners (listed in SSM Parameter Store) sign in the same way. Onboard a society, set its status (onboarding, active, paused, archived). Archive never deletes data. The bot and admin API both follow the status. |

### Outbound: dues reminders and Pay now

| Component | Responsibility |
|---|---|
| **Reminder sender** | Sends an approved WhatsApp utility template to each flat with dues, from the admin portal or an admin's WhatsApp request (preview, then confirm). |
| **Pay now link** | Each reminder carries a link signed with a key in Secrets Manager (flat, month, amount, expiry). The pay page shows the UPI ID and a QR code; money goes straight to the society's account. Torvi never holds funds. |

### Data stores (DynamoDB, ap-south-1)

| Table | Purpose |
|---|---|
| `torvi-societies` | One row per society: status, ledger table name, agent alias, settings |
| `torvi-users` | Identity: phone → name, flat, role, society |
| `torvi-ledger-<society>` | One ledger table per society (ADR-003): monthly rows per flat |
| `torvi-society-expenses` | Each month's expenses and balance block, keyed by society |
| `torvi-payments` | Payments, screenshots' details, receipts, keyed by society |
| `torvi-audit-log` | Who changed what |
| `message-dedup` | Dedup, rate-limit counters, idempotency markers — all with TTL |
| `analytics` | One record per message: number, flat and time, no message text; deleted after 90 days |

## 3. The harness

The model chooses words and which tool to call. Everything around it is the **harness**, and that is where safety lives:

| Part | What it does |
|---|---|
| Trust gate | Signature check, dedup, rate limit, unknown-number block — before any AI cost |
| Trusted context | Identity, role, flat and society go to the agent as server-set session attributes |
| Tool allow-list | The agent can only call the tools above; none of them writes money |
| Policy at the tool boundary | Each tool re-checks role and flat in code, whatever the model asked |
| Confirmation for side effects | The one admin action that reaches people (reminders) shows a preview and needs a YES |
| Ordered, retry-safe delivery | FIFO queue with a line per person, dedup on inbound events, backoff on WhatsApp sends |
| Last look at the reply | Code puts the real names back and removes payment details and links Torvi didn't make |
| No saved messages | Message text waits in a queue only until it's answered (a day at most if it keeps failing), and isn't saved |

## 4. Request lifecycle — resident message

```
1. Meta POSTs the message to the webhook (HTTPS, signed).
2. Webhook verifies X-Hub-Signature-256 (HMAC-SHA256, constant-time compare). Bad → 403.
3. Conditional put of message_id (24h TTL). Already seen → 200, stop.
4. Atomic counter per phone per hour. Over limit → polite reply, stop.
5. Known injection phrases are noted in the log. The message goes on: access is decided at step 11.
6. Phone lookup. Unknown number → "ask your secretary to register you", stop (zero AI cost).
7. Society status check. Paused or archived → fixed reply, stop.
8. Message goes on the FIFO queue, in that person's own line.
9. Worker: first message ever → welcome, guide and privacy message. Payment screenshot →
    read by AI, then a treasurer or admin confirms it.
10. invoke_agent(sessionAttributes = {flat_no, role, society_id}) — set by server.
11. Agent calls getDues → tool compares requested flat to session flat; resident asking
    for another flat gets access_denied before any query runs.
12. Reply sent through WhatsApp Cloud API with retry on 429/5xx.
```

## 5. How money gets into Torvi today

```
1. The treasurer types payments and expenses in the society's ledger sheet, as before,
   or records a payment in the admin portal,
   or confirms a resident's payment screenshot with a button.
2. A payment recorded or confirmed in Torvi gets a receipt number and is added to the
   flat's cell in the sheet, with a note. The sheet stays the one record.
3. Ledger sync reads the sheet on a schedule and upserts changed rows into the
   society's ledger table. Re-running it changes nothing that hasn't changed.
4. Problems found in the sheet are reported.
5. The bot and Ledger Insights read the synced ledger.
```

The AI never writes money; a person records or confirms every payment. `examples/payment_transaction.py` shows the first design (ADR-020), which was replaced by writing to the sheet.

## 6. Ledger model

```
balance = opening_balance + total_expenses − amount_received + adjustment
```

* Positive balance means the flat owes; negative means paid in advance.
* Next month's `opening_balance` = this month's `balance`.
* Migrating five years of hand-kept Excel surfaced rows where carry-forward didn't reconcile. Instead of rewriting history, the difference is stored explicitly in `adjustment` (ADR-021).

## 7. Multi-tenancy

* `society_id` comes only from the server-side identity lookup — never from request input or token claims.
* Each society has its own ledger table, found through `torvi-societies` (ADR-003). An unknown society gets 403, never a default.
* Outbound notifications are filtered by society as well as flat.

## 8. Operations

* Admin and platform APIs are defined in AWS SAM.
* Logs carry masked phone numbers and never OTPs or message bodies, and are deleted after 30 days.
* Ledger sync warnings and failures go to SNS.
* A monthly bill alert on the account.
