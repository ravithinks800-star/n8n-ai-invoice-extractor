# AI Invoice Extractor for n8n — Local AI + Auto-Validation

Extract invoice data from **PDFs and images** into **Google Sheets** using a **local AI model (Ollama)**, and automatically flag invoices when the numbers don't add up.

Most n8n invoice templates stop at "AI reads the PDF." This one **checks the AI's work**.

▶️ **Demo video:** [Watch on YouTube](https://youtu.be/AujksOMsM08)
⬇️ **Download (free):** [Get it on Gumroad](https://ravithink.gumroad.com/l/btfgi): includes the workflow, setup guide (PDF) and sample invoices
> ✅ **Approved on the official n8n template library:** [view on n8n.io]((https://creators.n8n.io/workflows/22646))
> 📘 **Step-by-step setup guide + sample invoices (free):** [get it on Gumroad](https://ravithink.gumroad.com/l/btfgi?ref=github)
> 🛠️ **Want it running on your own invoices?** [I'll set it up for you](https://www.fiverr.com/s/7jXK8NE)

![Workflow and Google Sheets output](cover.png)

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

> ⚠️ **n8n Cloud:** Cloud can't reach a model running on your computer, so this won't work out of the box. See the setup guide for options.

## Quick start

1. Install Ollama and pull the two models (above)
2. In n8n: **Workflows → Import from File** → `invoice-extractor.json`
3. **Running n8n in Docker?** Change both HTTP Request URLs to `http://host.docker.internal:11434/api/chat`
4. Create a Google Sheet with these headers in row 1:
   ```
   processed_at | vendor_name | invoice_number | invoice_date | currency | subtotal | tax | total | line_items | status | notes
   ```
5. Connect Google Sheets + Gmail credentials, then replace `YOUR_SHEET_ID` and `YOUR_EMAIL@example.com`
6. Upload a file from `sample-invoices/` and check your Sheet

The full step-by-step guide (Docker, remote Ollama, troubleshooting, customisation) is included in the [Gumroad download](https://ravithink.gumroad.com/l/btfgi).

## How it works

```
Form upload → Switch (PDF or image?)
   PDF   → Extract text → qwen2.5:3b ───────┐
   Image → Base64 → qwen2.5vl:3b ───────────┤
                                            ▼
           Parse JSON (clean + repair) → Validate → Google Sheets → Needs review? → Email
```

## Coming soon: Finance Ops Pack

This is workflow 1 of the **Finance Ops Pack** for n8n builders:

- ✅ AI Invoice Extractor (this repo)
- ⏳ Approved invoices → draft bills in QuickBooks / Xero
- ⏳ Overdue invoice reminders with escalation
- ⏳ Stripe payout reconciliation
- ⏳ Month-end close summary

⭐ **Star this repo** or grab the free version on [Gumroad](https://ravithink.gumroad.com/l/btfgi) to get notified at launch.

## Need it set up for you?

I'll install and tune it for your invoices: [Hire me on Fiverr](https://www.fiverr.com/notripped/automate-invoice-and-document-data-extraction-with-ai-and-n8n)

## License

Free for personal and client use. You may not resell or redistribute the workflow file itself. See [LICENSE.txt](LICENSE.txt).

> AI can misread documents. Always review extracted data before using it for payments or tax filings.
