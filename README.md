# Dialfar MCP server

[![MCP Badge](https://lobehub.com/badge/mcp/dialfar-dialfar-mcp)](https://lobehub.com/mcp/dialfar-dialfar-mcp)

[Dialfar](https://dialfar.com) lets you call mobiles and landlines abroad from your browser, paid from prepaid credit. Its MCP server gives Claude, ChatGPT, Cursor, Codex and any other MCP client what they need to prepare a call: the price of any number, whether it can be reached from abroad, the number a bank or an airline publishes for callers abroad, and your Dialfar account. It has [16 tools](https://docs.dialfar.com/mcp/tools).

This repository holds the setup guide and the server's [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.dialfar) entry. Dialfar hosts the server itself, so there is nothing to install or run.

- Address: `https://dialfar.com/api/mcp` (streamable HTTP)
- Docs: [docs.dialfar.com/mcp](https://docs.dialfar.com/mcp)
- Sign-in: OAuth in the browser, or an API key as a Bearer header
- Registry name: `com.dialfar/mcp`

## Connect

You need a [Dialfar](https://dialfar.com) account with a confirmed email address. Clients with MCP authorization sign in through the browser, so the address is all they need. For CI, servers and clients without sign-in, use [an API key](#with-an-api-key).

### Claude Code

```bash
claude mcp add --transport http dialfar https://dialfar.com/api/mcp
```

Then run `/mcp`, choose `dialfar` and **Authenticate**. Add `--scope user` to the command to use Dialfar in every project.

### Claude on the web and Claude Desktop

Open **Customize → Connectors**, click **+** and **Add custom connector**. Enter `https://dialfar.com/api/mcp`, click **Connect** and sign in.

### ChatGPT

Dialfar is not in ChatGPT's public directory yet. You add it in Developer mode, with the steps in the [docs](https://docs.dialfar.com/mcp#chatgpt).

### Cursor

Add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project). Cursor then asks you to sign in. If no browser window opens, use [an API key](#with-an-api-key).

```json
{
  "mcpServers": {
    "dialfar": { "url": "https://dialfar.com/api/mcp" }
  }
}
```

### VS Code

Run **MCP: Add Server**, choose **HTTP**, enter `https://dialfar.com/api/mcp` and name it `dialfar`.

### Codex

```bash
codex mcp add dialfar --url https://dialfar.com/api/mcp
codex mcp login dialfar   # only if the sign-in didn't open
```

### OpenClaw

```bash
openclaw mcp add dialfar --url https://dialfar.com/api/mcp --transport streamable-http --auth oauth
openclaw mcp login dialfar
```

To use an API key instead, install the [Dialfar skill](https://github.com/Dialfar/openclaw-skill).

Gemini CLI, Windsurf and other clients are in the [docs](https://docs.dialfar.com/mcp#other-clients).

## With an API key

Create a key on [dialfar.com](https://dialfar.com) in **Settings** under **AI & MCP API keys** and export it as `DIALFAR_API_KEY`.

```bash
# Claude Code
claude mcp add --transport http dialfar https://dialfar.com/api/mcp \
  --header "Authorization: Bearer $DIALFAR_API_KEY"

# Codex
codex mcp add dialfar --url https://dialfar.com/api/mcp \
  --bearer-token-env-var DIALFAR_API_KEY
```

For Cursor, copy [`cursor.mcp.json`](cursor.mcp.json) and put your key in it. Keep that file out of version control.

## Try it

Once connected, ask your assistant something like:

- "What does it cost to call +44 20 7946 0958, and what time is it there?"
- "My Chase card is frozen and I'm abroad. Which number can I call from here?"
- "I need 20 minutes with an office in Germany and 5 with a hotel in Japan. Do I have enough credit?"
- "Why did my last call fail?"

## You start every call

No tool places a call. In Claude and ChatGPT, the Dialfar phone opens in the chat with the number and its price, and you press **Call**. Claude Code, Cursor and other clients that can't show it give you a link that opens the call on dialfar.com.

A call from a chat spends credit you already have and never charges your card. Dialfar can't call emergency numbers.

## Documentation server

A second, read-only server lets an assistant search and read the Dialfar docs. It needs no account and no key. Its registry name is `com.dialfar/docs`.

```bash
claude mcp add --transport http dialfar-docs https://docs.dialfar.com/api/mcp
```

## Pricing

The server is free. You pay for calls, with no subscription and no connection fee. Credit starts at $5 and does not expire. See [Prices and Billing](https://docs.dialfar.com/pricing).

## More

- [Every tool, with its parameters](https://docs.dialfar.com/mcp/tools)
- [Troubleshooting](https://docs.dialfar.com/mcp#troubleshooting)
- [TypeScript SDK](https://github.com/Dialfar/sdk), [Python SDK](https://github.com/Dialfar/sdk-python) and [CLI](https://github.com/Dialfar/cli)

## Support

If the server won't connect or a tool behaves unexpectedly, open an issue here or write to [support@dialfar.com](mailto:support@dialfar.com).

## Licence

The setup guide and the registry entry are released under the [MIT License](LICENSE). Dialfar itself is covered by its [terms](https://dialfar.com/terms).
