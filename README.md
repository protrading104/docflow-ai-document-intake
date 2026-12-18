# 📄 DocFlow — AI Document Intake (Invoices → ERP)

AI-powered accounts-payable automation built with **n8n + Google Gemini**. Vendors email PDF invoices to an inbox — the workflow extracts every field and line item with AI, **verifies the math**, posts the document to an ERP (Google Sheets demo), and pings the ops team in Telegram. Zero manual retyping.

> 💼 **Available for hire** — [my Fiverr profile](https://www.fiverr.com/protrading104)

## 🎬 Live demo

Vendor email arrives → AI reads the PDF → math verified → posted to ERP → team notified. One run, ~15 seconds:

https://github.com/user-attachments/assets/cd487f04-4411-4be3-b01a-21fb6edac2c9

| The workflow | One run, live |
|---|---|
| ![n8n canvas](media/workflow-canvas.png) | ![4-pane live demo](media/live-demo.png) |

*Right: the moment one execution fills both ERP tabs and pings Telegram — invoice SW-7741, 3 line items, VERIFIED.*

## How it works

```
Gmail inbox (PDF attachment)
   └─► Collect PDFs ─► Gemini: extract vendor, dates, line items, totals (strict JSON)
          └─► Validate: Σ(line items) ≈ subtotal, subtotal + tax ≈ total → VERIFIED / NEEDS_REVIEW
                ├─► ERP: Documents row (Google Sheets)
                ├─► ERP: one row per line item
                ├─► Telegram: ✅ / ⚠️ summary to ops
                └─► Gmail: mark email processed
```

- **Math verification** — totals are re-computed; a mismatch flags `NEEDS_REVIEW` instead of silently posting bad numbers.
- Handles invoices **and** RFQs (doc_type detection), multiple currencies and tax rates.
- Works with any LLM (Gemini free tier, Claude, OpenAI) — swap one node.

## Repo contents

| Path | What it is |
|---|---|
| `workflows/docflow-setup.json` | Run once — creates the ERP spreadsheet (Documents + Line Items tabs) |
| `workflows/docflow-document-intake.json` | The main intake workflow (Gmail trigger + manual test path) |
| `workflows/docflow-test-sender.json` | Demo helper — emails a sample invoice to the intake inbox |
| `sample-invoices/` | 4 sample PDFs: 3 invoices (USD/EUR/GBP, different tax rates) + 1 RFQ |

## Quick start

1. Import the three JSONs into n8n, attach your **Gmail**, **Google Sheets**, **Telegram** and **Google Gemini** credentials.
2. Run **Setup** once, then pick the created spreadsheet in both "Post to ERP" nodes.
3. Put your Telegram chat id into "Notify ops in Telegram".
4. Activate the main workflow (or use its **Manual test run** entry) and email yourself a PDF from `sample-invoices/`.

## Stack

n8n · Google Gemini (document understanding) · Gmail API · Google Sheets · Telegram Bot API

---
*Need invoice/document automation like this for your business? → [Hire me on Fiverr](https://www.fiverr.com/protrading104)*
