# PM Tools CLI Scripts

This directory contains zero-dependency Node.js CLI scripts for PM tools integration.

Most PM tools (Jira, Linear, Asana, Notion, etc.) are integrated via:
- **API**: Direct REST/GraphQL API calls
- **MCP**: Model Context Protocol servers (for agents)
- **Zapier**: No-code automation layer
- **Official SDKs**: Language-specific libraries

## Available Scripts

For actual CLI implementations, see integration guides in `../integrations/`.

## Example: Running a PM Tool CLI

```bash
node tools/clis/calendly.js get-events --limit 10
```

For setup and authentication details, see the tool's integration guide.

## Tool Integration Priorities

1. **Native MCP**: Agents access tools directly via Model Context Protocol
2. **Zapier**: Automate workflows across 1000+ tools
3. **API**: Direct HTTP integrations for automation
4. **CLI**: Command-line access for manual or scripted operations
