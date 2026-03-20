# n8n Automation Skill

> Automate content workflows end-to-end using n8n. Trigger from a single prompt — Claude drafts the content, pushes it to n8n via webhook, and n8n handles distribution, scheduling, and cross-posting.

## When to Use

Use this skill when the user wants to:
- Trigger an n8n workflow from Claude Code
- Automate content distribution across platforms
- Set up a webhook-driven content pipeline
- Repurpose a single piece of content into multiple formats via n8n
- Debug or build n8n workflow JSON

Trigger phrases: "automate this", "send to n8n", "trigger workflow", "n8n webhook", "distribute this content", "automate posting"

## Prerequisites

Before using this skill, ensure:

1. **n8n instance** is running (self-hosted or n8n.cloud)
2. **Webhook node** is active in your target workflow with a known URL
3. **Environment variable** `N8N_WEBHOOK_URL` is set in your shell or `.env`:
   ```bash
   export N8N_WEBHOOK_URL="https://your-n8n-instance.com/webhook/your-webhook-id"
   ```
4. (Optional) `N8N_API_KEY` if using the n8n API for workflow management

## Workflow

### Phase 1 — Understand the Content

1. Ask the user what content they want to automate:
   - A blog post to be cross-posted?
   - A social media blast (LinkedIn + Twitter + Instagram)?
   - A newsletter draft to be sent to an email tool?
   - A content repurposing pipeline (long-form → threads → carousels)?
2. Identify the **destination platforms** and **format requirements** for each.
3. Confirm the n8n webhook URL is available.

### Phase 2 — Prepare the Payload

Structure the webhook payload as JSON. Use this standard schema so n8n workflows can be built once and reused:

```json
{
  "content_type": "blog | social | newsletter | repurpose",
  "title": "The post title or subject line",
  "body": "The main content body (markdown supported)",
  "summary": "1-2 sentence summary for social previews",
  "hashtags": ["#tag1", "#tag2"],
  "platforms": ["linkedin", "twitter", "instagram", "newsletter"],
  "media": {
    "image_url": "https://...",
    "alt_text": "Description of the image"
  },
  "schedule": {
    "publish_at": "2025-01-15T09:00:00Z",
    "timezone": "America/Vancouver"
  },
  "metadata": {
    "author": "Your Name",
    "campaign": "optional-campaign-tag",
    "source": "claude-code"
  }
}
```

Adapt the payload based on what the user needs. Not all fields are required.

### Phase 3 — Send to n8n

Use `curl` to POST the payload to the webhook:

```bash
curl -X POST "$N8N_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d @payload.json
```

If the webhook requires authentication, include the header:
```bash
-H "Authorization: Bearer $N8N_API_KEY"
```

### Phase 4 — Confirm & Report

1. Check the HTTP response code:
   - `200` or `201` → Success. Report what was sent and where.
   - `4xx` → Client error. Check payload structure and webhook URL.
   - `5xx` → Server error. Check if n8n instance is running.
2. Summarize what was triggered and what the user should expect downstream.

## n8n Workflow Templates

### Template: Content Distribution Pipeline

Recommended n8n workflow structure for the receiving end:

```
Webhook (receive payload)
  → Switch (by content_type)
    → [blog] → WordPress/Ghost node → Slack notification
    → [social] → Split by platform
        → LinkedIn node
        → Twitter node
        → Buffer/Hootsuite node
    → [newsletter] → Mailchimp/ConvertKit node
    → [repurpose] → AI node (summarize) → Split → distribute
  → Log to Google Sheet / Notion
```

### Template: Repurposing Pipeline

```
Webhook (long-form content)
  → AI Text node: Generate Twitter thread
  → AI Text node: Generate LinkedIn post
  → AI Text node: Generate Instagram caption
  → AI Text node: Generate newsletter blurb
  → Merge node: Combine all outputs
  → Send to Buffer / schedule individually
  → Log results to Notion database
```

## Starter n8n Workflow JSON

Save this as `n8n-content-webhook.json` and import into n8n:

```json
{
  "name": "Content Webhook Pipeline",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "content-pipeline",
        "responseMode": "onReceived",
        "responseData": "allEntries"
      },
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "position": [250, 300]
    },
    {
      "parameters": {
        "rules": {
          "rules": [
            { "output": 0, "value": "social" },
            { "output": 1, "value": "blog" },
            { "output": 2, "value": "newsletter" }
          ]
        },
        "dataPropertyName": "content_type"
      },
      "name": "Route by Type",
      "type": "n8n-nodes-base.switch",
      "position": [500, 300]
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[{ "node": "Route by Type", "type": "main", "index": 0 }]]
    }
  }
}
```

## Customization Points

| Variable | Description | Where to Set |
|---|---|---|
| `N8N_WEBHOOK_URL` | Your n8n webhook endpoint | `.env` or shell export |
| `N8N_API_KEY` | API key for n8n management API | `.env` or shell export |
| `content_type` | Controls routing in n8n Switch node | Payload field |
| `platforms` | Which platforms to distribute to | Payload field |
| `schedule.publish_at` | ISO 8601 timestamp for scheduled posts | Payload field |
| `schedule.timezone` | IANA timezone string | Payload field |

## Troubleshooting

| Issue | Fix |
|---|---|
| Webhook returns 404 | Workflow is not active in n8n. Open n8n UI and toggle it on. |
| Webhook returns 401 | Check `N8N_API_KEY` or webhook authentication settings. |
| Content not appearing on platform | Check n8n execution log for the specific node that failed. |
| Payload too large | n8n has a default body size limit. Split content or increase `N8N_PAYLOAD_MAX_SIZE`. |
| Timeout on curl | n8n instance may be sleeping (cloud free tier). Wake it first. |
