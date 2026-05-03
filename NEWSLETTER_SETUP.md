# IdeaBro.ai Newsletter Automation — Setup Guide

## Overview

This n8n workflow automates your weekly newsletter for **ideabro.ai**. It:

1. Triggers weekly (every Monday 9 AM) or on-demand via webhook
2. Fetches your 5 latest blog posts from ideabro.ai
3. Uses Claude AI to generate an engaging newsletter
4. Creates and sends a Mailchimp campaign to all subscribers
5. Sends a Slack success notification

---

## Prerequisites

- [n8n](https://n8n.io) instance (self-hosted or n8n Cloud)
- Anthropic API key (for Claude AI content generation)
- Mailchimp account with an audience list
- Slack workspace (optional, for notifications)
- ideabro.ai running WordPress (for the REST API posts endpoint)

---

## Step 1: Import the Workflow

1. Open your n8n instance
2. Go to **Workflows → Import from File**
3. Upload `ideabro-newsletter-automation.json`

---

## Step 2: Configure Credentials

### Anthropic (Claude AI)
1. Go to **Credentials → New → Anthropic**
2. Add your Anthropic API key from [console.anthropic.com](https://console.anthropic.com)
3. Name it `Anthropic API`

### Mailchimp
1. Go to **Credentials → New → Mailchimp**
2. Add your Mailchimp API key from **Account → Extras → API Keys**
3. Name it `Mailchimp API`

### Slack (optional)
1. Go to **Credentials → New → Slack**
2. Create a Slack app with `chat:write` permission at [api.slack.com/apps](https://api.slack.com/apps)
3. Install to workspace and copy the Bot Token
4. Name it `Slack API`

### SMTP (for error alerts)
1. Go to **Credentials → New → SMTP**
2. Configure with your email provider (Gmail, SendGrid, etc.)

---

## Step 3: Set Workflow Variables

In n8n, go to **Settings → Variables** and add:

| Variable | Value | Description |
|---|---|---|
| `MAILCHIMP_LIST_ID` | `abc123xyz` | Your Mailchimp Audience ID |
| `SLACK_CHANNEL_ID` | `C0XXXXXXX` | Slack channel for notifications |
| `ADMIN_EMAIL` | `you@ideabro.ai` | Email for error alerts |

**Finding your Mailchimp List ID:**
- Mailchimp → Audience → Manage Audience → Settings → Audience name and defaults → Audience ID

**Finding your Slack Channel ID:**
- Right-click on the channel → View channel details → Copy Channel ID

---

## Step 4: Configure the Schedule

The default trigger is **every Monday at 9:00 AM (Eastern Time)**.

To change it:
1. Click on **Weekly Schedule Trigger**
2. Modify `triggerAtDay` (0=Sun, 1=Mon, ..., 6=Sat)
3. Modify `triggerAtHour` (24-hour format)
4. Change timezone in **Workflow Settings → Timezone**

---

## Step 5: Verify the Blog Posts API

The workflow fetches posts from:
```
https://ideabro.ai/wp-json/wp/v2/posts
```

Test it in your browser — you should see a JSON array of posts.

If ideabro.ai uses a different CMS or headless setup, update the **Fetch Latest Blog Posts** HTTP Request node with the correct API endpoint.

---

## Step 6: Test the Workflow

1. Activate the workflow (toggle at the top)
2. Use the **Manual Webhook Trigger** to test:
   ```bash
   curl -X POST https://your-n8n-instance.com/webhook/newsletter-trigger
   ```
3. Check execution logs for any errors
4. Verify the Mailchimp campaign was created (it will be in **Campaigns → All Campaigns**)

---

## Workflow Architecture

```
[Schedule Trigger] ─┐
                    ├─→ [Merge] → [Fetch Posts] → [Format for AI]
[Webhook Trigger]  ─┘                                    │
                                                         ↓
                                              [Generate with Claude]
                                                         │
                                                         ↓
                                             [Parse AI Content]
                                                    │         │
                                                    ↓         ↓
                                         [Create Campaign]  [Get Subscribers]
                                                    │
                                                    ↓
                                          [Send Campaign]
                                                    │
                                                    ↓
                                       [Build Notification]
                                              │         │
                                              ↓         ↓
                                    [Slack Alert]  [Webhook Response]
```

---

## Customization

### Change Newsletter Frequency
- **Daily**: Change schedule to `days`, interval `1`
- **Bi-weekly**: Change interval to `2` weeks
- **Monthly**: Change field to `months`, interval `1`

### Change Number of Featured Posts
In **Fetch Latest Blog Posts** node, change `per_page` from `5` to any number.

### Customize AI Prompt
Edit the **Generate Newsletter with Claude AI** node's message to adjust:
- Brand voice and tone
- Newsletter structure
- Content focus areas

### Use Different Email Provider
Replace the Mailchimp nodes with SendGrid, ConvertKit, Brevo (Sendinblue), or any other ESP supported by n8n.

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Posts not fetching | Check if `ideabro.ai/wp-json/wp/v2/posts` is publicly accessible |
| AI content not generating | Verify Anthropic API key and account credits |
| Campaign not sending | Check Mailchimp API permissions include `campaigns` scope |
| Slack notification failing | Ensure bot is invited to the channel with `/invite @botname` |
