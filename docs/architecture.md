# Architecture

## 1. Context

| Actor | Channel | Can do |
|---|---|---|
| Resident | WhatsApp | Ask about own dues, payment history, society expenses and balance, vendor contacts; get a Pay now link |
| Admin (secretary, treasurer) | WhatsApp + Ledger Insights (admin.torvi.in) | Everything a resident can, plus society-wide views, AI summary, exports and dues reminders. **No money is written from chat.** |
| Treasurer | The society's ledger sheet | Enters payments and expenses where they always have; ledger sync brings them in |
| Owner (Torvi) | Control Tower (console.torvi.in) | Onboard, pause and archive societies. No routine access to society financial data |

External systems: Meta WhatsApp Cloud API, Amazon Bedrock, Google Sheets API, UPI apps (via a signed pay link), Cloudflare Pages. Planned: a UPI payment gateway.

## 2. Components

### Resident and admin chat (WhatsApp)

| Component | Responsibility |
|---|---|
| **Webhook Lambda** | Single entry point behind a Lambda Function URL. Verifies Meta's HMAC signature, deduplicates retries, rate-limits, filters known prompt-injection phrases, resolves the sender's flat, role and society from DynamoDB, checks the society is active, then puts the message on a queue. Returns 200 to Meta quickly. Unknown numbers stop here, at zero AI cost. |
| **SQS FIFO queue** | One message group per society, so each society's messages are handled in order, one at a time. |
| **Worker Lambda** | Takes a message from the queue, sends first-time welcome, invokes the agent with server-set session attributes, sends the reply. Pictures get a fixed reply: payment proof is not taken in chat. |
| **Bedrock Agent** | Claude (a small, fast model) running a tool-use loop. Chooses tools, interprets results, replies in the user's language. Receives `flat_no`, `role` and `society_id` as session attributes — never from the message text. |
| **Tools Lambda** | One Lambda with an internal router for all agent tools. Every function checks role and flat from session attributes first. Read tools: dues, history, society expenses, society balance, pay link, admin summary. Admin action: send dues reminders (preview, then confirm). `recordPayment` and `recordExpenses` are switched off and write nothing. |
| **Knowledge Base** | Bedrock KB over society documents (vendor directory, bye-laws). Financial data is deliberately *not* in the KB — it comes from DynamoDB through access-controlled tools. |

### Data in (ledger sync)

| Component | Responsibility |
|---|---|
| **Ledger sync Lambda** | Reads the society's ledger sheet through the Google Sheets API (service account key in Secrets Manager) on a schedule. Upserts flat rows, expenses and the balance block into the society's ledger table; unchanged rows are not rewritten. Months that don't reconcile are held back, and warnings go to SNS. |

### Admin web (Ledger Insights, admin.torvi.in)

| Component | Responsibility |
|---|---|
| **React SPA** | Month and year views, defaulters, charts, CSV/PDF export, AI summary and questions, dues reminders. Static on Cloudflare Pages. |
| **Admin API Lambda** | Passwordless sign-in: a one-time code is sent as a WhatsApp authentication template; only an HMAC of the code is stored, for 5 minutes, with limited tries. Success returns a signed session token. Every request re-reads role, status and society from the database, so revocation is immediate. AI summaries use a direct Bedrock model call over figures the API has already computed. |

### Owner (Control Tower, console.torvi.in)

| Component | Responsibility |
|---|---|
| **Console SPA + platform API Lambda** | Owners (listed in SSM Parameter Store) sign in the same way. Onboard a society, set its status (onboarding, active, paused, archived). Archive never deletes data. The bot and admin API both follow the status. |

### Outbound: dues reminders and Pay now

| Component | Responsibility |
|---|---|
| **Reminder sender** | Sends an approved WhatsApp utility template to each flat with dues, from the admin portal or an admin's WhatsApp request (preview, then confirm). |
| **Pay now link** | Each reminder carries a link signed with a key in Secrets Manager (flat, month, amount, expiry). The pay page opens the resident's UPI app; money goes straight to the society's account. Torvi never holds funds. |

### Data stores (DynamoDB, ap-south-1)

| Table | Purpose |
|---|---|
| `torvi-societies` | One row per society: status, ledger table name, agent alias, settings |
| `torvi-users` | Identity: phone → flat, role, society, consent |
| `torvi-ledger-<society>` | One ledger table per society (ADR-003): monthly rows per flat, expenses, balance block |
| `message-dedup` | Dedup, rate-limit counters, idempotency markers — all with TTL |
| `analytics` | One record per message: timing and outcome, no message text |

## 3. The harness

The model chooses words and which tool to call. Everything around it is the **harness**, and that is where safety lives:

| Part | What it does |
|---|---|
| Trust gate | Signature check, dedup, rate limit, injection filter, unknown-number block — before any AI cost |
| Trusted context | Identity, role, flat and society go to the agent as server-set session attributes |
| Tool allow-list | The agent can only call the tools above; none of them writes money |
| Policy at the tool boundary | Each tool re-checks role and flat in code, whatever the model asked |
| Confirmation for side effects | The one admin action that reaches people (reminders) shows a preview and needs a YES |
| Ordered, retry-safe delivery | FIFO queue per society, dedup on inbound events, backoff on WhatsApp sends |
| No memory of messages | Message text is processed in memory and never stored |

## 4. Request lifecycle — resident message

```
1. Meta POSTs the message to the webhook (HTTPS, signed).
2. Webhook verifies X-Hub-Signature-256 (HMAC-SHA256, constant-time compare). Bad → 403.
3. Conditional put of message_id (24h TTL). Already seen → 200, stop.
4. Atomic counter per phone per hour. Over limit → polite reply, stop.
5. Injection phrase filter. Match → generic reply, stop (agent never called).
6. Phone lookup. Unknown number → "ask your secretary to register you", stop (zero AI cost).
7. Society status check. Paused or archived → fixed reply, stop.
8. Message goes on the society's FIFO queue.
9. Worker: first message ever → welcome. Picture → fixed reply, stop.
10. invoke_agent(sessionAttributes = {flat_no, role, society_id}) — set by server.
11. Agent calls getDues → tool compares requested flat to session flat; resident asking
    for another flat gets access_denied before any query runs.
12. Reply sent through WhatsApp Cloud API with retry on 429/5xx.
```

## 5. How money gets into Torvi today

```
1. The treasurer records payments and expenses in the society's ledger sheet, as before.
2. Ledger sync reads the sheet on a schedule and upserts changed rows into the
   society's ledger table. Re-running it changes nothing that hasn't changed.
3. Months whose carry-forward doesn't reconcile are held back and reported.
4. The bot and Ledger Insights read the synced ledger.
```

No path from chat writes money. A recording screen in the admin console with idempotent, transactional writes (ADR-020) is designed; see `examples/payment_transaction.py`.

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
* Logs carry masked phone numbers and never OTPs or message bodies.
* Ledger sync warnings and failures go to SNS.
* Billing alarm on the account.
