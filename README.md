# AI Lead Enrichment & Qualification Engine (n8n)

An end-to-end, production-ready **n8n** workflow that turns raw website form submissions into researched, ICP-scored, and routed sales leads in **under 15 seconds** — complete with deduplication, safe website scraping fallbacks, defensive LLM JSON parsing, and a dedicated Global Error Handler.

![AI Lead Enrichment & Qualification Engine Architecture](./architecture_diagram.jpg)

---

## Why This Exists

Most sales teams lose high-intent inbound leads because form submissions sit untouched for hours while reps manually research company websites, check if the lead already exists in the CRM, and decide whether to book a call.

This automation eliminates manual triage while handling real production edge cases that usually break demo workflows.

---

## Key Engineering Highlights

- **Non-blocking Webhook (`200 OK`):** Immediately acknowledges the incoming form submission so the user's browser never hangs during scraping or LLM calls.
- **Email Validation & CRM Deduplication:** Normalizes fields, rejects invalid emails, checks Google Sheets (`Leads_CRM`) to skip duplicates, and separates corporate domains from personal email providers (`gmail.com`, `yahoo.com`, `outlook.com`, etc.).
- **Safe Website Enrichment & Token Budgeting:** Scrapes only corporate websites, strips `<script>`, `<style>`, and `<svg>` noise, caps copy at 5,500 characters to control LLM costs, and falls back gracefully (`continueRegularOutput`) if a site blocks requests or times out.
- **Structured AI Scoring + Defensive JSON Parser:** Scores leads `0–100` against clear ICP criteria (company fit, decision-maker role, budget, pain point), summarizes the company, and drafts a tailored 3–4 sentence intro email. A defensive parser strips markdown fences and enforces valid tiers even on malformed model output.
- **Tier-Based Routing:**
  - **HOT (`75–100`):** Upsert to CRM + instant Slack alert to `#sales-hot-leads` + automated personalized VIP email with booking link.
  - **WARM (`45–74`):** Upsert to CRM + save personalized Gmail Draft for one-click sales review.
  - **COLD (`<45`):** Log quietly to CRM (`Disqualified - Cold`) with zero team distraction.
- **Global Error Handler (`02_error_handler_alerts.json`):** Independent `Error Trigger` workflow that catches unhandled failures, logs them to `Error_Log`, and alerts `#ops-alerts` on Slack with the failed node name and direct execution URL.

---

## Repository Contents

| File | Description |
| --- | --- |
| `01_ai_lead_enrichment_qualification.json` | Main 22-node n8n workflow with organized Sticky Notes and `executionOrder: v1` |
| `02_error_handler_alerts.json` | Companion Global Error Workflow (`Error Trigger` -> Slack + Google Sheets) |
| `lead_form_demo.html` | Interactive demo contact form with Hot / Warm / Cold quick-fill presets |
| `test_payloads.json` | Sample JSON payloads for testing all 3 lead tiers |
| `architecture_diagram.jpg` | High-resolution system architecture diagram |

---

## Quick Start (5 Minutes)

### 1. Create the Google Sheet
Create a Google Sheet with two tabs:

**Tab 1: `Leads_CRM`** (Row 1 headers)
```text
lead_id	received_at	full_name	email	company	role	team_size	budget	website_url	ai_score	ai_tier	ai_industry	ai_company_summary	ai_pain_points	ai_score_reason	crm_status	source
```

**Tab 2: `Error_Log`** (Row 1 headers)
```text
timestamp	workflow_name	failed_node	error_message	execution_id	execution_url
```

### 2. Import Workflows into n8n
1. Import `01_ai_lead_enrichment_qualification.json` into n8n.
2. Import `02_error_handler_alerts.json` into n8n.
3. In the main workflow, open **Settings -> Error Workflow** and select `Ops | Global Error Alert & Logger`.

### 3. Connect Your Credentials
Update the placeholder credentials (`REPLACE_...`) in n8n:
- **Google Sheets:** Connect your account and set your Spreadsheet ID.
- **OpenAI:** Connect your API key (uses `gpt-4o-mini` by default; easily swappable for Gemini or Claude).
- **Slack:** Select `#sales-hot-leads` and `#ops-alerts`.
- **Gmail:** Connect your sales inbox and update the Cal.com booking link.

### 4. Test Locally
1. Click **Test Workflow** (or activate it) in n8n and copy your Webhook URL (`.../webhook-test/inbound-lead-v1`).
2. Open `lead_form_demo.html` in your browser, paste the Webhook URL, click **Fill Hot Lead**, and hit **Send Request**.

---

## License

MIT License — feel free to use, adapt, and customize for your own CRM stack (HubSpot, Pipedrive, Airtable, WhatsApp, etc.).
