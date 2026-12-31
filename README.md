# RealOrScam MCP

**Check a suspicious link or message before you tap it.**

[RealOrScam](https://realorscam.ai) is a scam-checking service by Maven Digital, LLC. Give it a link, text message, email, or social post, and it returns a risk score from **0 to 100** with the evidence behind it: domain age, redirects, brand impersonation, threat-feed listings, and matches with known scam patterns.

This repository contains user documentation for the hosted RealOrScam Model Context Protocol (MCP) server. Connect to the endpoint below; there is nothing to install or host.

> Scores are risk signals, not legal findings, and not legal or financial advice. A low score does not guarantee that something is safe.

## Endpoint

```text
https://realorscam.ai/api/mcp
```

- Transport: **Streamable HTTP**
- Free use: no account and no token
- Paid use: send your access token as a request header (see [Paid access](#paid-access))

## Setup

### Cursor

Create or edit `~/.cursor/mcp.json` to use RealOrScam in every project. If the file already lists other servers, add `realorscam` inside the existing `mcpServers` object.

```json
{
  "mcpServers": {
    "realorscam": {
      "url": "https://realorscam.ai/api/mcp"
    }
  }
}
```

Save the file and make sure RealOrScam is enabled in Cursor's MCP settings.

For a paid subscription, use your user-level file rather than a project's shared `.cursor/mcp.json`, and add the token header:

```json
{
  "mcpServers": {
    "realorscam": {
      "url": "https://realorscam.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_ACCESS_TOKEN"
      }
    }
  }
}
```

### Claude (web)

1. Open the [RealOrScam listing in the Claude Connectors Directory](https://claude.ai/directory/realorscam) and add the connector for free use.
2. Or add it yourself: open [Claude connectors](https://claude.ai/customize/connectors), choose **+ Add**, then **Add custom connector**, and enter `https://realorscam.ai/api/mcp`.
3. Click **Continue**. For free use, choose **No sign-in** under **Sign-in method**.
4. For paid use, choose **API key**, paste your RealOrScam access token, and under **Send as** choose **Authorization: Bearer**. Enter only the token; Claude adds the word "Bearer".
5. Click **Add**. In a conversation, turn RealOrScam on from **+** → **Connectors**.

On Claude Team and Enterprise plans, an Owner or Primary Owner adds custom connectors under **Organization settings → Connectors**. Claude's free plan allows one custom connector.

### Claude Desktop

Use the same connector. Connectors are tied to your Claude account, so a RealOrScam connector added on Claude works in Claude Desktop when you sign in with the same account.

1. In Claude Desktop, open **Customize → Connectors**, or open the [RealOrScam directory listing](https://claude.ai/directory/realorscam).
2. Add RealOrScam from the directory, or add a custom connector with `https://realorscam.ai/api/mcp` and follow the steps above.
3. Enable it in your conversation from **+** → **Connectors**.

### Claude Code

```bash
claude mcp add --transport http realorscam https://realorscam.ai/api/mcp
```

Paid subscription:

```bash
claude mcp add --transport http realorscam https://realorscam.ai/api/mcp \
  --header "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Check the connection with `claude mcp list`.

### Other MCP clients

Choose **Streamable HTTP** (sometimes labeled HTTP) and enter:

```text
https://realorscam.ai/api/mcp
```

Leave authentication off for free use. For paid use, add one of the headers described below. Use the Streamable HTTP option, not legacy SSE.

## Paid access

After checkout, RealOrScam emails you a private access token. Send that token in **one** of these headers:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

or

```http
X-RealOrScam-Access: YOUR_ACCESS_TOKEN
```

Treat the token like a password. Don't paste it into a chat, put it in a URL, or commit it to a repository.

If you lost your access link, go to **Already subscribed?** on [realorscam.ai/pricing](https://realorscam.ai/pricing) and enter the email address you used at checkout. RealOrScam will email you a new private access link.

## Tools

| Tool | What it does | Parameters |
|---|---|---|
| `check_url` | Checks a URL using domain age, redirects, brand impersonation, threat feeds, and cluster matches. | `url` (string, **required**): the URL to inspect. |
| `check_message` | Checks a suspicious SMS, email, or social post and any links in it. | `text` (string, **required**): the message. `sender` (string, optional): the sender's email address. |
| `check_email_batch` | Scores up to 50 unread emails from their metadata. It only flags emails to warn about or label; it never deletes mail. | `emails` (array, **required**): each object can contain `id`, `from`, `replyTo`, `subject`, `urls` (array of strings), and an optional short `snippet`. `flaggedOnly` (boolean, optional): default `true`, return flagged emails only. `threshold` (number, optional): flag threshold, default `75`. |
| `get_scam_cluster_stats` | Returns current statistics about scam clusters and recent threat patterns. | None. |

Input limits: URLs up to 2,048 characters and messages up to 20,000 characters. For emails, send metadata and short snippets only.

RealOrScam does not connect to your mailbox by itself. To use `check_email_batch`, your assistant needs a separate connection to your email and passes the metadata to RealOrScam. If the assistant labels or archives mail, it does that through its own email connection.

## Example

Ask your assistant in plain language:

> Use RealOrScam to check this text before I open anything: "USPS: Your package is on hold. Pay a $1.99 redelivery fee…"

The underlying tool call looks like this:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "check_message",
    "arguments": {
      "text": "USPS: Your package is on hold. Pay a $1.99 redelivery fee at https://usps-redelivery.example to avoid return.",
      "sender": "alerts@usps-redelivery.example"
    }
  }
}
```

Abridged response from a live check on December 30, 2026:

```json
{
  "score": 100,
  "band": "high",
  "headline": "High risk · 100",
  "summary": "Risk score 100: sender usps-redelivery.example; failed delivery / redelivery fee; names USPS; 1 link extracted; cluster match; Heuristic rules only.",
  "cards": [
    {
      "id": "domain_age",
      "title": "Sender",
      "value": "usps-redelivery.example",
      "detail": "Sender domain read as usps-redelivery.example. MX missing · SPF missing · DMARC missing.",
      "tone": "warn"
    },
    {
      "id": "redirect_chain",
      "title": "Message signals",
      "value": "2 findings",
      "detail": "usps-redelivery.example resembles a well-known brand or agency but is not the official mail domain.",
      "tone": "risk"
    }
  ]
}
```

The result is returned as JSON text in `content` and as an object in `structuredContent`. The full response also includes an `id`, `kind`, `input`, `disclaimer`, the remaining evidence `cards`, `signals`, and `checkedAt`. Results can change as new signals appear.

To list the available tools without using a check:

```bash
curl -s https://realorscam.ai/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"my-client","version":"1.0"}}}'

curl -s https://realorscam.ai/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-03-26' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

## Plans and limits

| Plan | Price | Included |
|---|---|---|
| Free | $0 | 10 checks per month per IP address |
| Individual | $2.99/month or $29/year | 500 checks per month, plus Forward-to-Check and Text-to-Check |
| Family | $4.99/month or $49/year | 1,500 checks per month, up to 5 family members, plus Forward-to-Check, Text-to-Check, and Family CTO alerts |

- `check_url`, `check_message`, and `check_email_batch` each use one check per call. One batch can contain up to 50 emails.
- Connecting, listing tools, and `get_scam_cluster_stats` do not use checks.
- The free allowance is shared by checks made from the same IP address, including checks on the website. People behind the same network share it.
- Monthly limits reset at the start of each calendar month (UTC).
- See [pricing](https://realorscam.ai/pricing) for current plans and availability.

## Privacy

- The contents of emails, messages, screenshots, and personal addresses are analyzed to return a verdict and are not stored afterward.
- URL checks may store the URL and its redirect chain. RealOrScam also keeps anonymized threat-pattern data, such as sender domains, URLs, redirect chains, and template hashes.
- Some messages are sent, in shortened form, to an AI classifier when the rule-based checks aren't conclusive.
- `check_email_batch` does not store raw email bodies, subjects, snippets, or personal email addresses.
- Access tokens are stored only as hashes.

Read the full [privacy policy](https://realorscam.ai/privacy) and [terms](https://realorscam.ai/terms). Your AI assistant handles the conversation under its own privacy policy.

## Troubleshooting

| Problem | What to do |
|---|---|
| HTTP 402: free or paid monthly limit reached | Wait for the monthly reset or see [pricing](https://realorscam.ai/pricing). |
| HTTP 402: invalid token or inactive subscription | Check the header, or get a new access link from **Already subscribed?** on [pricing](https://realorscam.ai/pricing). Requests with an invalid token do not fall back to the free plan. |
| Tools don't appear | Confirm the full URL ends in `/api/mcp`, the transport is Streamable HTTP, and the server is enabled for the conversation. |
| You disagree with a score | [Request a re-review](https://realorscam.ai/dispute). |

## Links

- [RealOrScam website](https://realorscam.ai)
- [Developer documentation](https://realorscam.ai/developers)
- [Scoring signals](https://realorscam.ai/signals)
- [RealOrScam on mcpservers.org](https://mcpservers.org/servers/realorscam-ai-developers)
- [RealOrScam in the Claude Connectors Directory](https://claude.ai/directory/realorscam)
- [Privacy](https://realorscam.ai/privacy) · [Terms](https://realorscam.ai/terms)
- Contact: [hello@realorscam.ai](mailto:hello@realorscam.ai)

---

Copyright © 2026 Maven Digital, LLC. All rights reserved.
