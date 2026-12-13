# GDPR-Safe AI Lead Triage

Receives an inbound lead via webhook, classifies intent and urgency using OpenRouter's EU Zero Data Retention endpoint, logs the scored lead to Baserow, alerts your team on Discord, and sends an SMTP auto-reply.

<!-- picker: Score and triage leads with EU Zero Data Retention AI -->

## Use Case

Built for EU/GDPR-conscious teams that want AI-powered lead scoring and routing without sending customer PII to providers that retain or train on prompt data. It pairs OpenRouter's `eu.openrouter.ai` endpoint (`zdr: true`, `data_collection: "deny"`) with Baserow CRM logging, instant Discord team alerts, and a customer-facing SMTP confirmation.

## Required Credentials

- **OpenRouter EU API Key** — set in the `Classify Lead (OpenRouter EU)` HTTP Request header (`Authorization: Bearer REPLACE_WITH_YOUR_OPENROUTER_API_KEY`)
- **Baserow API Key** — write access to your leads table
- **Discord Webhook** — post access to your sales/triage channel
- **SMTP** — outgoing mail server for the customer auto-reply

## Node Overview

| Node | Type | Purpose |
|------|------|---------|
| Webhook | `n8n-nodes-base.webhook` | Receives POST from your contact or lead form |
| Normalize Fields | `n8n-nodes-base.set` | Standardizes `name`, `email`, `company`, `message`, and `source` |
| Classify Lead (OpenRouter EU) | `n8n-nodes-base.httpRequest` | Calls `eu.openrouter.ai` with ZDR enabled to return JSON intent, urgency, score, and summary |
| Save Lead to Baserow | `n8n-nodes-base.baserow` | Creates a lead row with contact details and AI triage fields |
| Discord Triage Alert | `n8n-nodes-base.discord` | Posts the scored lead summary to Discord with retry-on-fail |
| Send Auto-Reply | `n8n-nodes-base.emailSend` | Sends an acknowledgement email to the submitter via SMTP |

## Flow Diagram

<!-- FLOW_DIAGRAM:START -->
```mermaid
flowchart LR
    n0(["Webhook"])
    n1["Normalize Fields"]
    n2["Classify Lead (OpenRouter EU)"]
    n3["Save Lead to Baserow"]
    n4["Discord Triage Alert"]
    n5["Send Auto-Reply"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
```
<!-- FLOW_DIAGRAM:END -->

## Configuration

After importing:

1. **Webhook** — copy the webhook URL and point your form or landing page to it.
2. **Classify Lead (OpenRouter EU)** — replace `REPLACE_WITH_YOUR_OPENROUTER_API_KEY` in the `Authorization` header with your OpenRouter key (see [OpenRouter EU setup](../../../docs/credentials-setup.md#openrouter-eu--zero-data-retention)).
3. **Save Lead to Baserow** — replace `REPLACE_WITH_YOUR_BASEROW_TABLE_ID` with your table ID; ensure columns exist: `Name`, `Email`, `Company`, `Source`, `Message`, `Intent`, `Urgency`, `Score`, `AI Summary`, `Created At`.
4. **Send Auto-Reply** — update `fromEmail` (`hello@yourcompany.com`) and the signature in `message`.
5. Connect credentials: Baserow account, Discord Webhook, SMTP account.

## Example

**Input:**
```json
{
  "name": "Elena Papadopoulou",
  "email": "elena@acme-logistics.eu",
  "company": "Acme Logistics",
  "message": "We need to automate 300+ weekly customs invoices across 4 warehouses."
}
```

**Result:**
- OpenRouter EU returns `{"intent":"sales","urgency":"high","score":92,"summary":"High-volume B2B inquiry for automating 300+ weekly customs invoices."}`
- New row created in Baserow with score `92`, urgency `high`, and summary
- Discord alert posted to your triage channel and auto-reply emailed to `elena@acme-logistics.eu`
