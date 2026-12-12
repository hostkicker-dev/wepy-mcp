# Wepy MCP

Review audiences, saved templates, campaign activity, and aggregate delivery
reports from the Wepy workspaces you authorize. The hosted MCP endpoint is
`https://api.wepy.ai/mcp`. You need an approved Wepy account with access to an
existing workspace. Sign in to Wepy and choose the workspaces and read
permissions to share.

## Google Antigravity

Install the plugin from GitHub with [Antigravity CLI](https://antigravity.google/docs/plugins/#cli-shell-subcommands-agy-plugin).

```sh
agy plugin install https://github.com/hostkicker-dev/wepy-mcp
```

Open the Wepy plugin's MCP settings and select **Authenticate**. The
configuration uses a public OAuth client for Antigravity's local surfaces and
Remote Agents. The partner marketplace application is pending review.

## Cursor Web and Grok Build Agents

Use the Wepy entry in [mcp.json](mcp.json) with the static OAuth client
configuration. Sign in from a surface using the
`https://www.cursor.com/agents/mcp/oauth/callback` redirect. This configuration
covers the web callback. It requires an approved Wepy account.
[Static OAuth guide](https://docs.grok.com/build/agents-window/mcp#static-oauth-for-remote-servers)

## ChatGPT and MCP Registry

Install [Wepy from the ChatGPT directory](https://chatgpt.com/plugins/plugin_asdk_app_6b0447af2b1c8191ae36734a050aa27d)
or find the hosted server under [ai.wepy/wepy in the official MCP Registry](https://registry.modelcontextprotocol.io/?q=ai.wepy%2Fwepy).

To revoke access, disconnect the app under **Settings → MCP connections** in Wepy.

[Wepy MCP](https://www.wepy.ai/mcp) · [Support](https://www.wepy.ai/support) · [Privacy](https://www.wepy.ai/privacy) · [Terms](https://www.wepy.ai/terms)
