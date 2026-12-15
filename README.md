# Descope MCP Server

The official [Descope](https://www.descope.com) remote MCP server. Manage Descope authentication projects, flows, users and tenants from your AI assistant.

- Endpoint: `https://mcp.descope.com` (streamable HTTP, OAuth)
- Docs: https://docs.descope.com/mcp
- MCP Registry: [`com.descope/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=com.descope/mcp)

The server is hosted by Descope. This repository holds its MCP Registry record ([`server.json`](server.json)).

## Connect

Add the server to any MCP client that supports remote servers:

```json
{
  "mcpServers": {
    "descope": {
      "url": "https://mcp.descope.com"
    }
  }
}
```

Claude Code:

```sh
claude mcp add --transport http descope https://mcp.descope.com
```

Sign in with your Descope account when the client prompts you.

## Releasing

Changes to `server.json` merged with [Conventional Commits](https://www.conventionalcommits.org) open a release PR via release-please. Merging it bumps the version and publishes the record to the MCP Registry, authenticated by DNS for `descope.com` with the `MCP_REGISTRY_PRIVATE_KEY` secret of the `mcp-registry` environment.
