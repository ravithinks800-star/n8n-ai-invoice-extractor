# AI Invoice Extractor for n8n — Local AI + Auto-Validation

Extract invoice data from **PDFs and images** into **Google Sheets** using a **local AI model (Ollama)**, and automatically flag invoices when the numbers don't add up.

Most n8n invoice templates stop at "AI reads the PDF." This one **checks the AI's work**.

> ✅ **Approved on the official n8n template library:** [view on n8n.io](https://n8n.io/workflows/22646)<br>
> 📘 **Step-by-step setup guide + sample invoices (free):** [get it on Gumroad](https://ravithink.gumroad.com/l/btfgi?ref=github)<br>
> 🛠️ **Want it running on your own invoices?** [Get the Pack with email setup help](https://ravithink.gumroad.com/l/ksyze?ref=github): I'll answer your setup questions by email<br>
> ▶️ **Demo video:** [watch on YouTube](https://youtu.be/AujksOMsM08)

**Videos:** [Watch the 7-min walkthrough (workflow 1)](<https://youtu.be/bW4k9qEZYXs>) · [Approved invoices → QuickBooks bills (workflow 2)](<https://youtu.be/lHlkoGMJMWw>)

<img width="2048" height="1152" alt="FinOps (1)" src="https://github.com/user-attachments/assets/6cd98ece-6c3e-4681-8959-f1941e3f9f0f" />


> **Want the next step?** The paid **Finance Ops Pack (Early Access)** adds workflow 2: approved invoices → QuickBooks bills, with duplicate checks, currency/discount blocking and error logging back to your Sheet, plus workflow 3: overdue invoice reminders with escalation. Setup guides and test data for each.
> 👉 https://ravithink.gumroad.com/l/ksyze?ref=github

---

## What it does

- 📄 Upload a PDF or image invoice through a simple n8n form
- 🤖 A local AI model extracts **vendor, invoice number, date, currency, line items, subtotal, tax and total**
- 🔧 Repairs common AI mistakes: swapped price/amount columns, missed line items, missing tax, stripped leading zeros
- ✅ Checks the math:
  - quantity × unit price = amount (per row)
  - line items = subtotal
  - subtotal + tax = total
- 🚩 Flags invoices where the "vendor" looks like the customer (Bill To)
- 📊 Writes every invoice to Google Sheets as **OK** or **Needs review**, with the reason in a `notes` column
- 📧 Emails you only when something needs review

## Why local AI?

- **Private:** invoice data never leaves your machine
- **Free to run:** no OpenAI/Gemini API costs per invoice
- Uses `qwen2.5:3b` (PDF text) and `qwen2.5vl:3b` (images) via Ollama

## Requirements

- Self-hosted **n8n** (Desktop, npm or Docker)
- **Ollama** with two models:
  ```bash
  ollama pull qwen2.5:3b
  ollama pull qwen2.5vl:3b
  ```
- A Google account (Sheets + Gmail)

> ⚠️ **n8n Cloud:** Cloud can't reach a model running on your computer, so this won't work out of the box. The [setup guide](https://ravithink.gumroad.com/l/btfgi?ref=github) explains the options.

## Quick start

1. Install Ollama and pull the two models (above)
2. In n8n: **Workflows → Import from File** → `workflow-1-invoice-extractor.json`
3. **Running n8n in Docker?** Change both Ollama URLs to `http://host.docker.internal:11434/api/chat`
4. Create a Google Sheet with these headers in row 1:
   ```
   processed_at | vendor_name | invoice_number | invoice_date | currency | subtotal | tax | total | line_items | status | notes
   ```
5. Connect Google Sheets + Gmail credentials, then replace `YOUR_SHEET_ID` and `YOUR_EMAIL@example.com` in the workflow
6. Upload one of the sample invoices in this repo (e.g. `WrongSUb.pdf` should come out as Needs review) and check your Sheet

The full step-by-step guide (Docker, remote Ollama, troubleshooting, customisation) is free on [Gumroad](https://ravithink.gumroad.com/l/btfgi?ref=github).

## How it works

```
Form upload → Route by file type (PDF or image?)
   PDF   → Extract text → qwen2.5:3b ───────┐
   Image → Base64 → qwen2.5vl:3b ───────────┤
                                            ▼
           Parse & repair AI output → Validate invoice → Google Sheets → Needs review? → Email
```

## Finance Ops Pack

This is workflow 1 of the **Finance Ops Pack** for n8n builders:

- ✅ AI Invoice Extractor (this repo)
- ✅ Approved invoices → bills in QuickBooks Online, with vendor matching and duplicate protection
- ✅ Overdue invoice reminders with escalation

All three are available now in the **Finance Ops Pack (Early Access)**: [Workflow Pack](https://ravithink.gumroad.com/l/ksyze?ref=github)

## Next step: post to QuickBooks

This free workflow extracts and validates invoices. To post approved ones to QuickBooks as bills automatically, get the [Finance Ops Pack (Early Access)](https://ravithink.gumroad.com/l/ksyze?ref=github)

## Practice: catch a duplicate bill

A small free workflow that shows how a QuickBooks duplicate check can miss a bill, and how to fix it: [n8n-quickbooks-duplicate-check](https://github.com/ravithinks800-star/n8n-quickbooks-duplicate-check)

## Need help setting it up?

Choose the email setup help option on the [Finance Ops Pack page](https://ravithink.gumroad.com/l/ksyze?ref=github): for 14 days, I'll answer your setup questions by email within 2 working days. Questions before you buy: ravithinks800@gmail.com

## License

Free for personal and client use. You may not resell or redistribute the workflow file itself. See [LICENSE.txt](LICENSE.txt).

> AI can misread documents. Always review extracted data before using it for payments or tax filings.
