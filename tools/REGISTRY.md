# Project Manager Tools Registry

Quick reference for AI agents to discover tool capabilities for PM workflows.

## How to Use This Registry

1. **Find tools by category** — Browse sections below for tools relevant to your PM needs
2. **Check integration methods** — See what APIs, MCPs, CLIs, or SDKs are available
3. **Read integration guides** — Detailed setup and common operations in `integrations/`

---

## Tool Index

| Tool | Category | API | MCP | CLI | SDK | Guide |
|------|----------|:---:|:---:|:---:|:---:|-------|
| jira | Project Management | ✓ | - | ✓ | ✓ | [jira.md](integrations/jira.md) |
| linear | Project Management | ✓ | - | ✓ | ✓ | [linear.md](integrations/linear.md) |
| asana | Project Management | ✓ | - | ✓ | ✓ | [asana.md](integrations/asana.md) |
| monday | Project Management | ✓ | - | ✓ | ✓ | [monday.md](integrations/monday.md) |
| trello | Project Management | ✓ | - | ✓ | ✓ | [trello.md](integrations/trello.md) |
| notion | Collaboration/Docs | ✓ | - | ✓ | ✓ | [notion.md](integrations/notion.md) |
| confluence | Documentation | ✓ | - | ✓ | ✓ | [confluence.md](integrations/confluence.md) |
| slack | Communication | ✓ | ✓ | [✓](clis/slack.js) | ✓ | [slack.md](integrations/slack.md) |
| microsoft-teams | Communication | ✓ | - | ✓ | ✓ | [microsoft-teams.md](integrations/microsoft-teams.md) |
| calendly | Scheduling | ✓ | - | [✓](clis/calendly.js) | - | [calendly.md](integrations/calendly.md) |
| savvycal | Scheduling | ✓ | - | [✓](clis/savvycal.js) | - | [savvycal.md](integrations/savvycal.md) |
| google-sheets | Reporting/Dashboards | ✓ | - | ✓ | ✓ | [google-sheets.md](integrations/google-sheets.md) |
| typeform | Surveys/Feedback | ✓ | - | [✓](clis/typeform.js) | ✓ | [typeform.md](integrations/typeform.md) |
| zapier | Automation | ✓ | ✓ | [✓](clis/zapier.js) | ✓ | [zapier.md](integrations/zapier.md) |
| loom | Recording/Video | ✓ | - | - | - | [loom.md](integrations/loom.md) |
| intercom | Team Communication | ✓ | - | [✓](clis/intercom.js) | ✓ | [intercom.md](integrations/intercom.md) |
| toggl | Time Tracking | ✓ | - | ✓ | ✓ | [toggl.md](integrations/toggl.md) |
| stripe | Invoicing/Payments | ✓ | ✓ | ✓ | ✓ | [stripe.md](integrations/stripe.md) |
| outreach | Communication | ✓ | ✓ | [✓](clis/outreach.js) | - | [outreach.md](integrations/outreach.md) |
| composio | Integration Layer | ✓ | ✓ | ✓ | ✓ | [composio.md](integrations/composio.md) |

---

## By Category

### Project Management

Plan, track, and execute projects with dedicated PM tools.

| Tool | Best For | MCP Available |
|------|----------|:-------------:|
| **jira** | Software teams, Agile, complex workflows | - |
| **linear** | Tech teams, modern, fast | - |
| **asana** | Cross-functional teams, flexible workflows | - |
| **monday** | Visual, no-code, teams of all types | - |
| **trello** | Simple, Kanban-based, low overhead | - |

**PM Recommendation**: Jira for mature Agile teams. Linear for tech teams that want speed. Asana for cross-functional work. Monday for visibility and flexibility. Trello for simple, visual workflows.

---

### Collaboration & Documentation

Centralise knowledge, documents, and team context.

| Tool | Best For | MCP Available |
|------|----------|:-------------:|
| **notion** | Centralised workspace, flexible | - |
| **confluence** | Team documentation, enterprise | - |
| **google-sheets** | Dashboards, reporting, lightweight tracking | - |

**PM Recommendation**: Notion for all-in-one workspace (docs, databases, dashboards). Confluence for enterprise documentation. Google Sheets for lightweight reporting and dashboards.

---

### Communication

Keep team and stakeholders aligned across channels.

| Tool | Best For | MCP Available |
|------|----------|:-------------:|
| **slack** | Team chat, integrations hub | ✓ |
| **microsoft-teams** | Enterprise, Microsoft ecosystem | - |
| **intercom** | Internal team messaging | - |

**PM Recommendation**: Slack for most teams (bot integrations, ease of use). Teams if in Microsoft ecosystem. Intercom for structured internal comms.

---

### Scheduling

Find meeting times and coordinate calendars.

| Tool | Best For | Notes |
|------|----------|:---:|
| **calendly** | External meeting scheduling | Widely used |
| **savvycal** | Complex multi-person scheduling | Better for hard problems |

**PM Recommendation**: Calendly for external scheduling. Savvycal for internal team scheduling with complex constraints.

---

### Reporting & Dashboards

Track metrics, status, and project health.

| Tool | Best For | Notes |
|------|----------|:---:|
| **google-sheets** | Lightweight tracking, dashboards | Built-in charts |
| **jira** | Sprint metrics, burndown | Native dashboards |
| **asana** | Portfolio view, timeline reporting | Visual reporting |
| **notion** | Custom dashboards from databases | Flexible |

**PM Recommendation**: Google Sheets for simple dashboards. Jira for sprint metrics. Asana/Notion for portfolio-level views.

---

### Surveys & Feedback

Gather input from teams and stakeholders.

| Tool | Best For | Notes |
|------|----------|:---:|
| **typeform** | Beautiful, branded surveys | User-friendly |
| **google-forms** | Simple, free surveys | Built-in to Google ecosystem |

**PM Recommendation**: Google Forms for quick/free surveys. Typeform for professional, branded feedback.

---

### Time Tracking

Log time and measure team velocity.

| Tool | Best For | Notes |
|------|----------|:---:|
| **toggl** | Simple time tracking, reports | Popular with remote teams |
| **harvest** | Time tracking + invoicing | For agencies/contractors |

**PM Recommendation**: Toggl for team time tracking. Harvest if also invoicing.

---

### Video & Recording

Record walkthroughs, demos, and async updates.

| Tool | Best For | Notes |
|------|----------|:---:|
| **loom** | Quick async video updates | Lightweight, shareable |
| **google-meet** | Sync meetings | Built into Google ecosystem |

**PM Recommendation**: Loom for async video updates (saves meeting time). Google Meet for real-time meetings.

---

### Automation

Connect tools and automate workflows across platforms.

| Tool | Best For | MCP Available |
|------|----------|:-------------:|
| **zapier** | Connect 1000+ apps, no-code automation | ✓ |
| **make** | Complex workflows, visual editor | - |

**PM Recommendation**: Zapier for most automation (largest app ecosystem). Make for complex, multi-step workflows.

---

### Integration Layer

Connect to tools across ecosystems for unified access.

| Tool | Best For | MCP Available |
|------|----------|:-------------:|
| **composio** | Connect to OAuth-heavy tools via MCP | ✓ |

**PM Recommendation**: Composio provides MCP access to tools like HubSpot, Salesforce, etc., enabling unified agent access.

---

## Tool Categories Legend

- **API**: REST/GraphQL API available for direct integration
- **MCP**: Model Context Protocol server available (for agents)
- **CLI**: Command-line interface for scripting
- **SDK**: Official software development kit available

---

## Notes

- Many tools integrate with **Zapier** for no-code workflows between platforms
- **Slack** and **Microsoft Teams** are integration hubs — most tools can post updates there
- **Composio** provides MCP access to 100+ tools, including OAuth-heavy platforms like HubSpot and Salesforce
- For detailed integration instructions, see guides in `integrations/`
