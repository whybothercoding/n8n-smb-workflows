# Modular Social Content Publisher

Runs daily, pulls the next queued post from a Baserow Content Pool table, routes by platform (LinkedIn, X, or custom webhook), marks the row as Published, and posts a confirmation to Discord.

<!-- picker: Publish queued social posts across LinkedIn, X, or custom webhooks -->
<!-- production-mirror -->

## Use Case

Instead of hardcoding a separate workflow for every social network, keep one Baserow Content Pool table and route each queued post to the right publishing adapter via a Switch node. Add or swap platforms without touching your scheduling or status-tracking logic.

## Required Credentials

- **Baserow API Key** — read/write access to your Content Pool table
- **LinkedIn OAuth2** — required if publishing to `LinkedIn`
- **X (Twitter) OAuth2** — required if publishing to `X`
- **Discord Webhook** — post access to your marketing/ops channel

## Node Overview

| Node | Type | Purpose |
|------|------|---------|
| Daily 10am | `n8n-nodes-base.scheduleTrigger` | Triggers once per day at 10:00 |
| Fetch Queued Posts | `n8n-nodes-base.baserow` | Fetches 1 row with `Status = Queued` (`alwaysOutputData: true`) |
| Has Queued Post? | `n8n-nodes-base.if` | Stops cleanly when the queue is empty |
| Route by Platform | `n8n-nodes-base.switch` | Branches on `Platform` (`LinkedIn`, `X`, `Webhook`) |
| Publish to LinkedIn | `n8n-nodes-base.linkedIn` | Publishes the post body to LinkedIn |
| Publish to X | `n8n-nodes-base.twitter` | Publishes the post body to X (Twitter) |
| Publish via Webhook | `n8n-nodes-base.httpRequest` | Forwards the payload to any custom publishing endpoint |
| Mark Published in Baserow | `n8n-nodes-base.baserow` | Updates row `Status` to `Published` and sets `Published At` |
| Discord Publish Confirmation | `n8n-nodes-base.discord` | Posts a publish confirmation to Discord with retry-on-fail |

## Flow Diagram

<!-- FLOW_DIAGRAM:START -->
```mermaid
flowchart LR
    n0(["Daily 10am"])
    n1["Fetch Queued Posts"]
    n2{"Has Queued Post?"}
    n3{"Route by Platform"}
    n4["Publish to LinkedIn"]
    n5["Publish to X"]
    n6["Publish via Webhook"]
    n7["Mark Published in Baserow"]
    n8["Discord Publish Confirmation"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n4 --> n7
    n5 --> n7
    n6 --> n7
    n7 --> n8
```
<!-- FLOW_DIAGRAM:END -->

## Configuration

After importing:

1. **Fetch Queued Posts** and **Mark Published in Baserow** — replace `REPLACE_WITH_YOUR_BASEROW_TABLE_ID` with your Content Pool table ID; ensure columns exist: `Platform` (`LinkedIn`, `X`, or `Webhook`), `Body`, `Media URL`, `Status` (`Queued` / `Published`), `Published At`.
2. **Publish to LinkedIn** — replace `REPLACE_WITH_YOUR_LINKEDIN_PERSON_ID` with your LinkedIn person URN/ID.
3. **Publish via Webhook** — replace `REPLACE_WITH_YOUR_CUSTOM_WEBHOOK_URL` if using custom adapters (e.g. Mastodon, Bluesky, Buffer).
4. Connect credentials: Baserow account, LinkedIn account, X (Twitter) account, Discord Webhook.

## Example

**Input (Baserow row):**
```json
{
  "id": 42,
  "Platform": "LinkedIn",
  "Body": "Three lessons from automating 40+ SMB workflows with n8n and Baserow.",
  "Status": "Queued"
}
```

**Result:**
- Post published to LinkedIn
- Baserow row `42` updated to `Status: Published` with `Published At` timestamp
- Discord message posted: _"📣 **Published social post to LinkedIn**"_
