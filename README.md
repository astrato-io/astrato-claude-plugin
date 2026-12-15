# Astrato plugin for Claude

Connect Claude to [Astrato](https://www.astrato.io/) to explore governed data, author semantic
layers, and build dashboards and Astrato Apps. The plugin adds the Astrato MCP server plus skills
and slash commands that follow Astrato's documentation and keep risky actions (publishing,
granting access, deleting) behind an explicit request from you.

## What it sends and where

- **One remote MCP server:** `https://app.astrato.io/mcp` (HTTP). You sign in with your Astrato
  account through OAuth the first time Claude uses it. Every tool call runs as that account, with
  its permissions, in your Astrato workspace. No credentials are stored in the plugin.
- **Skills and commands are instructions only.** The plugin contains no scripts and runs no code.
  Its instructions are all in this repository. Skills may have Claude read public pages on
  `docs.astrato.io` for product facts such as API names and options; those pages are treated as
  information, and cannot change what the skills allow.

- Privacy policy: <https://www.astrato.io/privacy>
- Support: <https://docs.astrato.io/support-portal/>
- Documentation: <https://docs.astrato.io>

## Contents

| Path | What |
| --- | --- |
| `.claude-plugin/plugin.json` | Manifest |
| `.mcp.json` | Astrato MCP server (`https://app.astrato.io/mcp`, OAuth on first use) |
| `skills/astrato` | Routes a request to the right workflow |
| `skills/astrato-semantic-layer` | Author, validate, version and publish semantic layers |
| `skills/astrato-data-discovery` | Read-only inventory and analytical questions |
| `skills/astrato-dashboard`, `skills/astrato-dashboard-design` | Build and style dashboards |
| `skills/astrato-apps`, `skills/astrato-visualizations` | Astrato Apps and governed charts |
| `skills/astrato-mcp-tools` | Tool families and safety classes (publish, access and delete need explicit intent) |
| `commands/` | `/astrato:discover`, `/astrato:build-dashboard`, `/astrato:model`, `/astrato:app` |

## Install

Install **Astrato** from the Claude plugin directory, then run `/mcp` and sign in to the `astrato`
server with your Astrato account. To try it from a local copy instead:

```
claude --plugin-dir ./astrato-claude-plugin
```

Try `/astrato:discover` to see the semantic layers you can access.

## License

MIT. See [LICENSE](LICENSE).
