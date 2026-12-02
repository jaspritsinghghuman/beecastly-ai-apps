# Beecastly for AI apps

Use your Beecastly workspace (WhatsApp, CRM, bookings, shop, campaigns, funnels, social posts, image and video studio) from the AI app you already use.

Server URL: `https://beecastly.com/api/mcp`. You sign in with your Beecastly account the first time, and the app only sees your own workspace. Owners, Admins and Managers get read and write tools; other roles get read-only tools.

## Claude (claude.ai, Claude Desktop)
Settings → Connectors → Add custom connector → paste the server URL → Connect.

Or install the plugin: Plugins → Add → Add marketplace → `jaspritsinghghuman/beecastly-ai-apps` → install **beecastly**.

## Claude Code
```bash
claude plugin marketplace add jaspritsinghghuman/beecastly-ai-apps
```
```bash
claude plugin install beecastly@beecastly
```
Or just the server:
```bash
claude mcp add --transport http beecastly https://beecastly.com/api/mcp
```

## ChatGPT
Settings → Apps & Connectors → Advanced → turn on Developer mode → Create → paste the server URL, authentication OAuth → Create, then sign in.

## Gemini
- **Gemini CLI:**
  ```bash
  gemini extensions install https://github.com/jaspritsinghghuman/beecastly-ai-apps
  ```
- **Gemini app:** Settings → Connected apps → add a custom app with the server URL (where Google offers it).
- **Gemini Enterprise:** an admin adds it under Manage team → Connected apps → Add MCP server.

## Kimi Code
```bash
kimi mcp add --transport http beecastly https://beecastly.com/api/mcp --auth oauth
```
```bash
kimi mcp auth beecastly
```

## Cursor, VS Code, Windsurf, Codex, Le Chat and others
Add a remote (HTTP / streamable-http) MCP server with the URL above. The app opens Beecastly to sign in.
