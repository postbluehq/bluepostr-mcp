<p align="center"><img src="logo.png" width="96" alt="BluePostr logo"></p>

# BluePostr MCP server

[![BluePostr MCP connector](https://glama.ai/mcp/connectors/com.bluepostr/bluepostr/badges/score.svg)](https://glama.ai/mcp/connectors/com.bluepostr/bluepostr)

Let Claude, ChatGPT or any MCP client write, schedule and post to 9 social networks for you, through [BluePostr](https://bluepostr.com).

BluePostr is a social media scheduler for small businesses. Its remote MCP server lets your AI assistant post to Facebook, Instagram, LinkedIn, TikTok, YouTube, X, Threads, Pinterest and Bluesky, check results and answer comments.

| | |
| --- | --- |
| **Server URL** | `https://bluepostr.com/mcp` |
| **Transport** | Streamable HTTP (remote, nothing to install) |
| **Sign-in** | OAuth 2.1 with PKCE and dynamic client registration, or an API key |
| **Registry name** | `com.bluepostr/bluepostr` on the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=bluepostr) |
| **Account** | Free [BluePostr](https://bluepostr.com) account (Free plan covers 2 social accounts) |

This repo holds documentation only. The server is hosted by BluePostr.

## Connect

**Claude (web or desktop)**
1. Settings, Connectors, **Add custom connector**.
2. Name it `BluePostr`, paste `https://bluepostr.com/mcp`.
3. Click Connect, sign in to BluePostr, click **Allow**.

**ChatGPT**
1. Settings, Apps, Advanced settings: turn on **Developer mode**.
2. Press Create, name it `BluePostr`, paste `https://bluepostr.com/mcp`.
3. Tick the box, press Create, then **Allow**.

**Claude Code**
```bash
claude mcp add --transport http bluepostr https://bluepostr.com/mcp
```
Then run `/mcp` to sign in.

Or install the BluePostr plugin, which adds the server and a posting skill:
```bash
/plugin marketplace add postbluehq/bluepostr-mcp
/plugin install bluepostr@bluepostr
```

**Clients without OAuth (scripts, other assistants)**
Create a key in BluePostr under **Connect AI / MCP** and send it as `Authorization: Bearer <key>` to `https://bluepostr.com/mcp`.

Video guides: [Connect Claude](https://bluepostr.com/help/how-claude) · [Connect ChatGPT](https://bluepostr.com/help/how-chatgpt) · [Claude Code](https://bluepostr.com/help/how-claude-code)

## Tools

| Tool | What it does | Type |
| --- | --- | --- |
| `list_accounts` | Your connected social accounts and groups | read |
| `create_post` | Write a post, post now or schedule it | write |
| `update_post` | Edit a scheduled post | write |
| `delete_post` | Delete a post | destructive |
| `retry_post` | Retry a post that failed | write |
| `list_posts` | Scheduled, posted and failed posts | read |
| `get_post` | One post's results per network | read |
| `upload_media` | Add a photo or video from a link | write |
| `request_upload_link` | A private page to drop files from your device | write |
| `preview_media` | Lets the assistant look at your photos | read |
| `list_media` | Your media library | read |
| `delete_media` | Delete media | destructive |
| `get_analytics` | Results for the last 7, 30 or 90 days | read |
| `list_inbox` | Comments and messages | read |
| `get_inbox_thread` | One conversation | read |
| `reply_inbox` | Reply to a comment or message | write |

Every tool has a title and read-only or destructive hints, so your assistant can ask before it changes anything.

## Example prompts

- "Write a post about our Saturday sale and schedule it for Friday 9am on Facebook and Instagram."
- "What were my best posts this month?"
- "Answer the new comments on yesterday's LinkedIn post."

## Links

- Website: [bluepostr.com](https://bluepostr.com)
- Help: [bluepostr.com/help/topic/claude-chatgpt](https://bluepostr.com/help/topic/claude-chatgpt)
- Privacy: [bluepostr.com/privacy](https://bluepostr.com/privacy)
- Support: support@bluepostr.com

© 2026 Post Blue, LLC
