# BlooTrue MCP Server

Connect your BlooTrue account to an AI assistant. It lists your review widgets, gets the embed code for your site, shows where each widget is live and starts a new widget in the BlooTrue app for you.

BlooTrue shows a business's real reviews from Google and 37 other platforms on any website, in a widget that stays up to date: [blootrue.com](https://www.blootrue.com).

This is a hosted, remote MCP server. There is nothing to install or run: add the URL to your assistant and sign in to BlooTrue with OAuth. No API key is needed. Every tool is read-only.

## Servers

| Server | URL | Sign-in |
|---|---|---|
| Account server | `https://api.blootrue.com/mcp` | OAuth with your BlooTrue login |
| Directory server | `https://api.blootrue.com/mcp/directory` | None |

## Add to Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=BlooTrue&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.blootrue.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Click the button: Kiro opens and asks you to approve the BlooTrue server. Approve it, then sign in to BlooTrue when Kiro asks. Sign-in works in the Kiro IDE and CLI.

Or add it to `~/.kiro/settings/mcp.json` yourself:

```json
{
  "mcpServers": {
    "BlooTrue": {
      "url": "https://api.blootrue.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Steps for Claude, ChatGPT, Gemini, Cursor, VS Code, Windsurf, Zed, Replit, Lovable, Bolt and more: [blootrue.com/mcp](https://www.blootrue.com/mcp).

## Tools

Account server:

- `list_my_widgets`: lists the widgets in your account, each with its id, so the assistant knows which one you mean.
- `get_embed_code`: returns a widget's embed code and the install steps for your site's platform: HTML, React, Next.js, WordPress, Wix, Shopify, Webflow, Squarespace, Framer, Google Sites or Canva.
- `get_widget_status`: shows where a widget is live and how many views it had this month and in the last 30 days.
- `start_widget`: hands back a link into the BlooTrue app with your business filled in. You finish the widget there; the tool creates nothing.

Directory server:

- `find_businesses`: finds businesses from a request in plain words, with each one's BlooTrue page and every review platform's own rating and count.

## Example prompts

- "List my BlooTrue widgets."
- "Add my Google reviews widget to this Next.js site."
- "Is my reviews widget live on my homepage?"

## Documentation

- MCP server page: [blootrue.com/mcp](https://www.blootrue.com/mcp)
- Docs for AI agents: [blootrue.com/docs/agents](https://www.blootrue.com/docs/agents)

## Privacy Policy

[blootrue.com/legal/privacy](https://www.blootrue.com/legal/privacy)

## Support

Email [info@blootrue.com](mailto:info@blootrue.com) or use [blootrue.com/contact](https://www.blootrue.com/contact).

BlooTrue is made by BlooLab Technologies Inc.
