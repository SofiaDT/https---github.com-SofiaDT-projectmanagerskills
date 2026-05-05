# Project Manager Tools

Integration guides and utilities for PM tools and workflows.

## Structure

- **REGISTRY.md** — Master index of available PM tools
- **clis/** — Zero-dependency CLI scripts for tools
- **integrations/** — Detailed integration guides and setup instructions
- **composio/** — Composio integration layer for OAuth tools

## Quick Start

1. **Pick your tools** — See [REGISTRY.md](REGISTRY.md) for recommendations by use case
2. **Read integration guides** — Find your tool in `integrations/` for setup steps
3. **Consider Zapier** — Most PM tool workflows can be automated via [Zapier](https://zapier.com)
4. **Use MCP** — Agents have native MCP access to many tools

## PM Tool Categories

- **Project Management**: Jira, Linear, Asana, Monday, Trello
- **Collaboration**: Notion, Confluence, Slack, Teams
- **Scheduling**: Calendly, Savvycal
- **Reporting**: Google Sheets, Notion, native dashboards
- **Communication**: Slack, Teams, Intercom
- **Automation**: Zapier, Make
- **Time Tracking**: Toggl, Harvest
- **Surveys**: Typeform, Google Forms

## Popular Workflows

### Project Status Reporting
Jira/Linear (track progress) → Google Sheets (dashboard) → Slack (post update)

### Team Scheduling
Calendly (external meetings) + Notion (internal availability) → Zapier (sync to Slack)

### Retrospective Capture
Typeform (team feedback) → Google Sheets (analysis) → Notion (documentation)

### Time Tracking & Budget
Toggl (track hours) → Zapier → Google Sheets (budget tracking)

## For Agents

Most tools integrate via:
- **MCP** — Native agent access (composio, zapier)
- **API** — For advanced automation
- **Zapier** — For connecting tools without code

See individual integration guides for setup.
