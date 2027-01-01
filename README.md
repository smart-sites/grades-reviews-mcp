<p align="center">
  <img src="assets/icon-512.png" alt="Grades.com" width="96" height="96">
</p>

# Grades.com Reviews MCP

Connect Claude, ChatGPT, Cursor and other AI clients to your Grades.com account. Your assistant reads and searches
your reviews from every site and location, drafts replies in your voice and posts the ones you confirm.

The server is hosted by Grades.com. There is nothing to install or run: add one address to your AI client and sign in.

| | |
|---|---|
| Server URL | `https://mcp.grades.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE and dynamic client registration, or a secret API key as a Bearer token |
| MCP Registry name | `com.grades/review-management` |
| Documentation | https://www.grades.com/product/reviews-mcp and https://www.grades.com/developers#mcp |

This repository holds the connection guide, client examples and directory manifests. It contains no server source
code.

## What your assistant can do

Everything you do in the Grades.com dashboard, your assistant can do in the chat, for every location and every client
you manage:

- **Read and search reviews.** Every review from every site, by rating, location, topic or service, quoted with its
  site and date. Ask which reviews still need a reply, or how all your locations did last month.
- **Replies.** Drafts in your voice; your assistant posts a reply only after you confirm it. Posting works where the
  review site has a reply interface (Google today).
- **Grades.com AI drafts.** See what is waiting, change a line and approve the drafts you like.
- **Review Disputes (Premium).** Rule checks and a report for a review that breaks a site's rules, which waits for your approval.
  The review site decides.
- **AI Reputation and Competitor Map.** What ChatGPT, Gemini, Perplexity and Claude say about your business, and where
  you stand against competitors.
- **Review pages and widgets.** Your review page and QR code, website widgets and showcases.
- **Agencies.** Ask across all the businesses you manage, or one at a time.

The tool list is shown to signed-in users only. The full catalog, grouped by job, is at
https://www.grades.com/developers/mcp.

Example questions:

- "Which reviews from this week still need a reply?"
- "Draft a reply to the newest 3-star review and show it to me first."
- "What do customers say about wait times?"
- "What does ChatGPT say about us?"
- "Which clients got a 1-star review this week?" (agencies)

## Connect your AI client

### Claude (web and Claude Desktop)

1. Open **Settings > Connectors** and choose **Add custom connector**.
2. Name it `Grades.com` and paste `https://mcp.grades.com/mcp`.
3. Click **Connect**, sign in to Grades.com and pick which businesses Claude may see.

### Claude Code

```sh
claude mcp add --transport http grades https://mcp.grades.com/mcp
```

Then type `/mcp`, pick `grades` and choose **Authenticate**. A project-scoped config is in [`.mcp.json`](.mcp.json).

Or install this repository as a Claude Code plugin, which adds the same server plus a `review-management` skill
([`skills/review-management/SKILL.md`](skills/review-management/SKILL.md)) for replies, review requests, reports and
AI Reputation:

```
/plugin install grades-reviews --marketplace smart-sites/grades-reviews-mcp
```

On older versions: `/plugin marketplace add smart-sites/grades-reviews-mcp`, then `/plugin install grades-reviews@grades`.
Then `/mcp` > `grades` > **Authenticate**.

### ChatGPT (web)

1. Open `chatgpt.com/plugins`, click **Add** at the top right and choose **Add custom MCP server**.
2. Name it `Grades.com`, paste `https://mcp.grades.com/mcp`, choose **OAuth** (no client ID or secret), tick
   **I understand and want to continue** and click **Create as a plugin**.
3. Click **Connect**, sign in to Grades.com, choose your businesses and click **Authorize**. Then pick Grades.com from
   the **+** menu in a chat.

Tested on ChatGPT Plus on the web for reading and drafting. ChatGPT asks before anything that changes something.
Setup and FAQ: https://www.grades.com/integrations/chatgpt

### Cursor

Add the server under **Cursor Settings > MCP**, or put this in `~/.cursor/mcp.json`, then click the server to sign in
([`examples/cursor-mcp.json`](examples/cursor-mcp.json)):

```json
{
  "mcpServers": {
    "grades": { "url": "https://mcp.grades.com/mcp" }
  }
}
```

The repository also carries a Cursor plugin manifest ([`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json)) with
the same server in [`mcp.json`](mcp.json).

### Gemini CLI

Gemini CLI uses a secret API key. Create one in your dashboard under **Reviews MCP & API**
(https://my.grades.com/connect) with the `reviews:read`, `reviews:write` and `companies:read` scopes for all your
businesses, put it in the `GRADES_API_KEY` environment variable and add this under `mcpServers` in
`~/.gemini/settings.json` ([`examples/gemini-settings.json`](examples/gemini-settings.json)):

```json
"grades": {
  "httpUrl": "https://mcp.grades.com/mcp",
  "headers": { "Authorization": "Bearer $GRADES_API_KEY" }
}
```

Start `gemini` in a folder you trust and check that `/mcp list` shows `grades` connected. Setup and FAQ:
https://www.grades.com/integrations/gemini

This repository is also a Gemini CLI extension ([`gemini-extension.json`](gemini-extension.json)):
`gemini extensions install https://github.com/smart-sites/grades-reviews-mcp` adds the server with OAuth sign-in
(`/mcp auth grades`). The API-key setup above is the path we have tested end to end.

### Agent skill (Claude Code, Codex, Cursor, Gemini CLI and other agents)

The `review-management` skill in [`skills/`](skills/review-management/SKILL.md) follows the open Agent Skills format. Install
it into any agent that reads skills, then connect the server as described for your client:

```sh
npx skills add smart-sites/grades-reviews-mcp
```

### Agent Foundation (a13n)

Connect over Streamable HTTP with OAuth 2.1 dynamic client registration via the
[Grades.com Reviews listing on Agent Foundation](https://a13n.dev/integrations/#grades-com), or add this Harness UI
configuration:

```yaml
schema_version: "2"
kind: mcp_server
id: mcp-grades-com
name: Grades.com Reviews
transport:
  url: https://mcp.grades.com/mcp
  oauth:
    registration: dcr
```

### Any other MCP client or agent

Any client that connects to a remote MCP server over Streamable HTTP with OAuth 2.1 uses the same sign-in. An agent that
cannot open a browser sends a secret API key instead
([`examples/api-key-client.json`](examples/api-key-client.json)):

```json
{
  "mcpServers": {
    "grades": {
      "url": "https://mcp.grades.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_GRADES_API_KEY" }
    }
  }
}
```

Keep secret keys out of source control. A key acts as you, reaches only the businesses you gave it and shows once when
you create it.

## Sign-in details

- Protected resource metadata: https://mcp.grades.com/.well-known/oauth-protected-resource
- Authorization server: `https://app.grades.com/mcp/oauth` (metadata at
  https://app.grades.com/.well-known/oauth-authorization-server)
- Scopes: `reviews:read`, `reviews:write`, `companies:read`, `companies:write`, `directory:read`
- Access tokens last one hour and renew with a rotating refresh token. The same token works on the
  [Reviews API](https://www.grades.com/developers).
- A call without a sign-in answers `401` with a `WWW-Authenticate` header that points to the metadata above, so clients
  that support MCP authorization start the sign-in by themselves.
- Disconnect a client any time in Grades.com under **Your account > Apps & keys**.

## Trust and limits

- Your assistant signs in through Grades.com, so it never gets your password, and you choose the businesses it may see.
- Tools that only read are marked read-only, and tools that change something are marked so your AI client can ask you
  first.
- Yelp reviews arrive with their rating, date and link, without their words.
- For healthcare businesses, drafts are checked for clinical details.
- Every approval, edit and posted reply is recorded with who made it.
- Up to 240 tool calls every 10 minutes per connection, and up to 960 per user across all connections.

More: https://www.grades.com/security

## Plans

The Reviews MCP is included on every plan: Starter $29 per location a month, Pro $149 a month and Premium $399 a month.
New accounts get a 14-day free trial of Pro, no card needed. Some features depend on the plan (for example, Competitor
Map is part of Premium). Details: https://www.grades.com/pricing

## Links

- Reviews MCP: https://www.grades.com/product/reviews-mcp
- Developers (Reviews API, webhooks, feeds): https://www.grades.com/developers
- Reviews MCP tools: https://www.grades.com/developers/mcp
- Authentication: https://www.grades.com/developers/authentication
- OpenAPI description: https://www.grades.com/openapi.json
- Status: https://status.grades.com
- Privacy Policy: https://www.grades.com/privacy-policy
- Terms of Service: https://www.grades.com/terms

## Support

Questions and connection problems: support@grades.com. Security reports: see [SECURITY.md](SECURITY.md).

Issues in this repository are for the connection guide and the manifests here. Please do not post review text,
customer details or API keys in an issue.

## License

The files in this repository are licensed under the Apache License 2.0 ([LICENSE](LICENSE)). The Grades.com name and
logo are not covered by the license.
