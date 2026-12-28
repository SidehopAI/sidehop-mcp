# Sidehop MCP server

Ask open and uncensored AI models from Claude, Cursor, VS Code, Codex or any other app that speaks MCP. Get a second opinion, compare several models on one prompt, or hand over a question your usual model refuses.

- **Address:** `https://api.sidehop.com/mcp` (Streamable HTTP, nothing to install)
- **Key:** your own [Sidehop key](https://sidehop.com/dashboard/settings/keys/), sent as `Authorization: Bearer your-key`. Models and prices work without one.
- **Docs:** [sidehop.com/docs/mcp](https://sidehop.com/docs/mcp/)

## Tools

| Tool | What it does | Needs a key |
| --- | --- | --- |
| `list_models` | Models with their context length and price. Can show only the uncensored ones. | No |
| `get_model` | Everything about one model, with all its prices | No |
| `estimate_cost` | What a number of requests would cost on each model | No |
| `list_gpus` | GPUs and their hourly price. With a key, also which ones are free now. | No |
| `ask_model` | Sends a prompt to one model | Yes |
| `compare_models` | Sends the same prompt to 2 to 5 models | Yes |

Only the last two spend credit, and every answer ends with its tokens and cost. The server stores no prompts, answers or keys.

## Add it

**Claude Code**

```bash
claude mcp add --transport http --scope user sidehop https://api.sidehop.com/mcp \
  --header "Authorization: Bearer your-key"
```

**Cursor**, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sidehop": {
      "url": "https://api.sidehop.com/mcp",
      "headers": { "Authorization": "Bearer your-key" }
    }
  }
}
```

**Codex**, in `~/.codex/config.toml`, with `SIDEHOP_API_KEY` in your environment:

```toml
[mcp_servers.sidehop]
url = "https://api.sidehop.com/mcp"
bearer_token_env_var = "SIDEHOP_API_KEY"
```

[Claude on the web, VS Code and help with errors](https://sidehop.com/docs/mcp/)

## About this repository

The server runs on Sidehop's side, so this repository holds its setup guide and its entry in the [official MCP registry](https://registry.modelcontextprotocol.io) (`server.json`). Found a problem or want a tool added? Open an issue.
