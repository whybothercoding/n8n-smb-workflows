# Voice AI Call & Booking Logger

Receives post-call webhooks from a voice AI agent (ElevenLabs, Vapi, or Retell), logs every call to Baserow, posts a Discord summary, and emails an SMTP confirmation when a booking was made.

<!-- picker: Log voice AI calls and send booking confirmations -->
<!-- production-mirror -->

## Use Case

Service businesses running an AI receptionist or outbound voice agent need every call captured in a CRM and surfaced to the team immediately. This workflow normalizes post-call webhook payloads across common voice AI platforms, stores the transcript summary and outcome in Baserow, posts a resilient Discord alert, and automatically emails a confirmation when `outcome` is `booked`.

## Required Credentials

- **Baserow API Key** — write access to your call log table
- **Discord Webhook** — post access to your ops/bookings channel
- **SMTP** — outgoing mail server for booking confirmations

## Node Overview

| Node | Type | Purpose |
|------|------|---------|
| Webhook | `n8n-nodes-base.webhook` | Receives post-call JSON payload from your voice AI platform |
| Normalize Call Payload | `n8n-nodes-base.set` | Maps caller details, intent, outcome, summary, and booking time across platform schemas |
| Log Call to Baserow | `n8n-nodes-base.baserow` | Inserts a call record into your Baserow table |
| Discord Call Summary | `n8n-nodes-base.discord` | Posts a call summary to Discord with retry-on-fail |
| Is Booked? | `n8n-nodes-base.if` | Checks whether `outcome` equals `booked` |
| Send Booking Confirmation | `n8n-nodes-base.emailSend` | Sends an appointment confirmation email via SMTP when booked |

## Flow Diagram

<!-- FLOW_DIAGRAM:START -->
```mermaid
flowchart LR
    n0(["Webhook"])
    n1["Normalize Call Payload"]
    n2["Log Call to Baserow"]
    n3["Discord Call Summary"]
    n4{"Is Booked?"}
    n5["Send Booking Confirmation"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n2 --> n4
    n4 --> n5
```
<!-- FLOW_DIAGRAM:END -->

## Configuration

After importing:

1. **Webhook** — copy the webhook URL and paste it as the post-call webhook in ElevenLabs, Vapi, or Retell.
2. **Normalize Call Payload** — adjust the fallback property paths if your voice AI provider nests fields differently.
3. **Log Call to Baserow** — replace `REPLACE_WITH_YOUR_BASEROW_TABLE_ID` with your call log table ID; ensure columns exist: `Caller Name`, `Caller Phone`, `Caller Email`, `Intent`, `Outcome`, `Summary`, `Booking Time`, `Logged At`.
4. **Send Booking Confirmation** — update `fromEmail` (`bookings@yourcompany.com`) and your company sign-off.
5. Connect credentials: Baserow account, Discord Webhook, SMTP account.

## Example

**Input:**
```json
{
  "caller_name": "Maria Kosta",
  "caller_phone": "+30 694 0000000",
  "caller_email": "maria@example.com",
  "intent": "consultation",
  "outcome": "booked",
  "booking_time": "2026-05-14 11:00",
  "summary": "Caller booked a 30-minute automation discovery call for Thursday at 11:00."
}
```

**Result:**
- Call logged to Baserow with `Outcome: booked` and `Booking Time: 2026-05-14 11:00`
- Discord alert posted to your channel
- Confirmation email sent to `maria@example.com`
