# AP Invoice Exception Desk

Finance teams still match invoice PDFs to vendors and purchase orders by hand. Exceptions disappear in Slack threads. This project is a production-shaped **accounts-payable exception desk**: extract the invoice, apply deterministic rules, auto-clear clean invoices, and pause only real exceptions for human approval, with a full audit log.

v1 does **not** send payments or write to an ERP. It decides *ready for payment* vs *needs a human*, then records who decided and why.

---

## Business problem

AP teams receive invoices as email PDFs. Matching them to vendors and POs is manual. Amount mismatches, unknown vendors, missing POs, and duplicates get lost in chat.

Cost: delayed payments, duplicate-pay risk, and no traceability.

**Buyer:** Finance / Ops lead at a 20–200 person company. Sheets + email is a believable system of record at that size.

---



## Solution overview

1. Poll Gmail for unread messages whose subject contains `[AP-TEST]`.
2. Download the PDF, extract text, and ask an LLM for a **strict JSON** invoice.
3. Validate against Google Sheets (`Vendors`, `PurchaseOrders`, `Invoices`).
4. Route:
  - clean → auto `ready_for_payment`
  - duplicate invoice number + vendor → `rejected_duplicate` (no Slack buttons)
  - broken extraction → `needs_manual_review` (notify, no approve/reject)
  - other exceptions → Slack **Approve / Reject**
5. Append `Invoices` + `AuditLog`.
6. Mark the Gmail message **read** so the next poll consumes the next unread test email.

**Principle:** the LLM extracts; rules decide money; humans approve exceptions.

---



## Business value


| Outcome                  | How this workflow shows it                                      |
| ------------------------ | --------------------------------------------------------------- |
| Faster AP cycle          | Clean invoices never wait in a queue                            |
| Lower duplicate-pay risk | Idempotency key `vendor_id::invoice_number`                     |
| Governed exceptions      | Slack HITL with an audit row per decision                       |
| Replaceable core         | Sheets today; QuickBooks / Xero later without redesigning rules |


This is scoped as a freelance deliverable: intake, policy engine, approval, audit, not “AI read a PDF.”

---



## Architecture

```text
Gmail (unread, subject:[AP-TEST])
  → Get message + PDF
  → Mark email read (side branch)
  → Extract PDF text
  → OpenAI (gpt-5-nano) → Parse Extraction
  → Read Vendors / POs / Invoices
  → Validate Invoices (rules R0–R6)
  → Switch on validation_status
        needs_approval        → Slack Send and Wait → Approve/Reject → persist
        needs_manual_review   → Slack notify (no buttons) → persist
        else                  → persist
  → Normalize For Persist → Write Invoice Row → Write Audit Log
```

![n8n workflow canvas](docs/workflow.png)

*Intake (Gmail) → extract (OpenAI) → validate (Sheets + rules) → route → Slack HITL or persist.*

Google Sheets is the v1 system of record (`AP Invoice Exception Desk - Demo`):


| Tab              | Role                                   |
| ---------------- | -------------------------------------- |
| `Vendors`        | Master vendor list                     |
| `PurchaseOrders` | Open/closed POs and `amount_remaining` |
| `Invoices`       | Every processed decision               |
| `AuditLog`       | Who / what / when / why                |


---



## Workflow overview

Exported workflow: `[AP Invoice Exception Desk.json](./AP%20Invoice%20Exception%20Desk.json)`


| Node                                | Responsibility                                     |
| ----------------------------------- | -------------------------------------------------- |
| Gmail Trigger                       | Unread mail, search `subject:[AP-TEST]`            |
| Get a message / Extract from File   | PDF as binary `attachment_0`                       |
| Mark Email Read                     | Side branch so the next poll is a new unread email |
| Extract Invoice JSON                | Structured fields only (`gpt-5-nano`)              |
| Parse Extraction                    | Flatten model output and keep `email_id`           |
| Get Vendors / POs / Invoices        | Master data + duplicate lookup                     |
| Validate Invoices                   | Codes, status, idempotency key                     |
| Route by Status                     | Approval vs notify vs auto-persist                 |
| Slack Send and Wait                 | Human Approve / Reject                             |
| Normalize For Persist               | One payload shape for shared writes                |
| Write Invoice Row / Write Audit Log | Append only after the decision                     |


Amount tolerance for auto-approve: **±1.00** vs PO `amount_remaining`, same currency.

### Decision matrix


| Condition                       | `validation_status`   | Slack            | Next action                                  |
| ------------------------------- | --------------------- | ---------------- | -------------------------------------------- |
| `DUPLICATE_INVOICE`             | `rejected_duplicate`  | none             | Persist + audit `duplicate_blocked`          |
| `MISSING_REQUIRED_FIELDS`       | `needs_manual_review` | notify only      | Persist; do not approve a broken extract     |
| Any other exception codes       | `needs_approval`      | Approve / Reject | Human sets `ready_for_payment` or `rejected` |
| No codes and confidence ≠ `low` | `ready_for_payment`   | none             | Audit `auto_approved`, actor `system`        |
| No codes but confidence `low`   | `needs_approval`      | Approve / Reject | Already has `LOW_EXTRACTION_CONFIDENCE`      |


Human approve **overrides** exceptions (amount mismatch stays in the log; status becomes `ready_for_payment`; `approved_by = slack`).

---



## Technologies used

- n8n (Cloud or self-hosted)
- Gmail
- Google Sheets
- Slack (bot token; Approve/Reject via Send and Wait)
- OpenAI (`gpt-5-nano` or another JSON-capable model)

---



## Deployment

1. Import `[AP Invoice Exception Desk.json](./AP%20Invoice%20Exception%20Desk.json)` into n8n.
2. Reconnect credentials (Gmail, Google Sheets, Slack, OpenAI). The export has no credential IDs.
3. Point every Google Sheets node at **your** copy of the demo spreadsheet (`YOUR_SHEET_ID` placeholder).
4. Set the Slack channel (this demo uses `#all-ap-invoice-desk`) and invite the bot.
5. Confirm Trigger search is `subject:[AP-TEST]` and Read Status is **Unread**.
6. Keep the workflow **inactive** while clicking Execute. Turn **Active** only for hands-off polling.

The JSON export is sanitized: no n8n credential IDs and no Google Sheet URLs. Select your own spreadsheet and credentials after import.

---



## Configuration



### Spreadsheet

Create a Google Sheet named `AP Invoice Exception Desk - Demo` with four tabs.

**Vendors (seed):**


| vendor_id  | vendor_name              | vendor_name_normalized   | status   | payment_terms_days |
| ---------- | ------------------------ | ------------------------ | -------- | ------------------ |
| VENDOR-001 | Acme Network Supplies    | acme network supplies    | active   | 30                 |
| VENDOR-002 | Northwind Cloud Services | northwind cloud services | active   | 30                 |
| VENDOR-003 | Legacy Print Co          | legacy print co          | inactive | 15                 |


**PurchaseOrders (seed):**


| po_number | vendor_id  | po_date    | currency | po_amount | amount_remaining | status |
| --------- | ---------- | ---------- | -------- | --------- | ---------------- | ------ |
| PO-10045  | VENDOR-001 | 2026-06-01 | USD      | 1500      | 1500             | open   |
| PO-10046  | VENDOR-001 | 2026-06-15 | USD      | 800       | 800              | open   |
| PO-20010  | VENDOR-002 | 2026-07-01 | USD      | 2400      | 2400             | open   |
| PO-30001  | VENDOR-003 | 2026-05-01 | USD      | 500       | 500              | closed |


`Invoices` and `AuditLog` start with headers only. Column names must match the Write nodes (see the screenshots below).

### n8n credentials

- Gmail OAuth
- Google Sheets OAuth
- Slack **Access Token** (`xoxb-…`) with `chat:write` (n8n Cloud’s “Connect my account” may fail on `users:read.email`)
- OpenAI (or n8n-provided credits)



### Gmail test protocol

Send **one PDF per email**. Subject must include `[AP-TEST]`. Leave the message **unread** until a run marks it read.


| Scenario | Subject                                   | Attachment                            |
| -------- | ----------------------------------------- | ------------------------------------- |
| 1        | `[AP-TEST] scenario-1 INV-9001`           | Acme INV-9001, PO-10045, **1500 USD** |
| 2        | `[AP-TEST] scenario-2 INV-9002`           | Acme INV-9002, PO-10045, **1600 USD** |
| 3        | `[AP-TEST] scenario-3 INV-9001 duplicate` | Same business data as scenario 1      |
| 4        | `[AP-TEST] scenario-4 Globex`             | Globex LLC, no PO, 990 USD            |
| 5        | `[AP-TEST] scenario-5 missing total`      | Northwind, PO-20010, **no total**     |


Run **scenario 1 before scenario 3**. Scenario 3 is the same invoice number as scenario 1.

---



## Example execution

**[Live Demo](https://iradini.app.n8n.cloud/workflow/rYCa1yqBvf07mtbE)**
**Demo (scenario 2):** amount mismatch → Slack approve → Invoices + AuditLog.

![Scenario 2 demo: mismatch, Slack approval, persist](docs/n8n_AP-Invoice-Exception-Desk.gif)


| Invoice          | Status                | Exceptions                         | Actor            |
| ---------------- | --------------------- | ---------------------------------- | ---------------- |
| INV-9001         | `ready_for_payment`   | none                               | system           |
| INV-9002         | `ready_for_payment`   | `AMOUNT_MISMATCH`                  | slack (approved) |
| INV-9001 (again) | `rejected_duplicate`  | `DUPLICATE_INVOICE`                | system           |
| INV-77001        | `rejected`            | `VENDOR_NOT_FOUND`, `PO_NOT_FOUND` | slack (rejected) |
| INV-55001        | `needs_manual_review` | missing fields, low confidence     | system           |




### Invoices (system of record)

![Processed invoices in Google Sheets](docs/invoices.png)

### Audit log

![Audit log of system and Slack decisions](docs/audit-log.png)

### Slack: amount mismatch (human approve)

![Slack approval for INV-9002 amount mismatch](docs/slack-approval.png)

INV-9002 is 1600 vs PO remaining 1500. A human approved the exception. The invoice row stays `AMOUNT_MISMATCH` in `exception_reasons` and becomes `ready_for_payment` with `approved_by = slack`.

### Slack: unknown vendor (human reject)

![Slack decline for Globex unknown vendor](docs/slack-reject.png)

### Slack: broken extraction (notify only)

![Slack notify for needs_manual_review](docs/slack-manual-review.png)

INV-55001 has no total. The desk must **not** offer Approve/Reject. Fix the PDF or extraction, then re-run.

---



## Lessons learned

- Gmail Trigger often returns metadata only. A second node downloads the PDF. The binary key is `attachment_0`, not the filename.
- Each LLM provider wraps JSON differently. Keep a small parse adapter (`output[0].content[0].text` for OpenAI Responses).
- Slack and Sheets nodes replace `$json`. Persist through **Normalize For Persist**; map AuditLog from that node, not from the Sheets append output.
- Do not set `approved_by` to `system` just because status became `ready_for_payment`. Human approve must keep `slack`.
- Mark-as-read belongs on a **side branch** so Extract from File still sees the PDF, and so a Slack-wait execution is not polled twice.

---



## Production considerations

- **Fail closed:** missing total or low confidence never auto-approves.
- **Idempotency:** duplicate key is vendor + invoice number, not email id.
- **Least-privilege Slack bot:** dedicated app + bot token; invite the bot to the channel.
- v1 does not execute payment, sync QuickBooks, or handle multi-entity / FX.
- Keep the workflow inactive during development. A one-minute poll will consume every unread `[AP-TEST]` mail.

---



## Future improvements

- Stop the amount check when `total_amount` is missing (avoids noisy `AMOUNT_MISMATCH` on scenario 5).
- QuickBooks / Xero write-back.
- Multi-language extraction (ES/PT) on the same JSON schema.
- Slack/email alert when Extract or Sheets fail; retries with backoff.
- Email fallback if Slack is unavailable.

---



## License

Use and adapt for portfolio and client demos. Do not commit live API keys or production invoice data.