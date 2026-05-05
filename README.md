# Project Manager Skills for AI Agents

A collection of AI agent skills focused on project management tasks. Built for project managers and team leads who want AI coding agents to help with planning, stakeholder management, delivery, documentation, and everything in between. Works with Claude Code, OpenAI Codex, Cursor, Windsurf, and any agent that supports the [Agent Skills spec](https://agentskills.io).

Built by [Sofia Torchia](https://github.com/SofiaDT).

**Contributions welcome!** Found a way to improve a skill or have a new one to add? [Open a PR](#contributing).

Run into a problem or have a question? [Open an issue](https://github.com/SofiaDT/projectmanagerskills/issues) — happy to help.

## What are Skills?

Skills are markdown files that give AI agents specialised knowledge and workflows for specific tasks. When you add these to your project, your agent can recognise when you're working on a PM task and apply the right frameworks and best practices.

## How Skills Work Together

Skills reference each other and build on shared context. The `project-context` skill is the foundation — every other skill checks it first to understand your project, team, and goals before doing anything.

```
                            ┌──────────────────────────────────────┐
                            │           project-context            │
                            │    (read by all other skills first)  │
                            └──────────────────┬───────────────────┘
                                               │
    ┌──────────────┬─────────────┬─────────────┼─────────────┬──────────────┐
    ▼              ▼             ▼             ▼             ▼              ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐ ┌──────────┐ ┌─────────────┐
│Planning &│ │Execution │ │Stakehold-│ │  Writing & │ │  Team &  │ │  Research   │
│Strategy  │ │& Delivery│ │  ers &   │ │   Docs     │ │  People  │ │             │
│          │ │          │ │  Comms   │ │            │ │          │ │             │
├──────────┤ ├──────────┤ ├──────────┤ ├────────────┤ ├──────────┤ ├─────────────┤
│project-  │ │risk-     │ │stakehold-│ │doc-writing │ │team-     │ │requirements │
│kickoff   │ │mgmt      │ │er-mgmt   │ │retrospec-  │ │onboarding│ │-gathering   │
│roadmap-  │ │scope-    │ │comms-    │ │tive        │ │change-   │ │             │
│planning  │ │mgmt      │ │plan      │ │            │ │mgmt      │ │             │
│sprint-   │ │dependency│ │meeting-  │ │            │ │vendor-   │ │             │
│planning  │ │-mapping  │ │facilitat │ │            │ │eval      │ │             │
│okr-      │ │project-  │ │stakehold │ │            │ │          │ │             │
│planning  │ │metrics   │ │er-pres   │ │            │ │          │ │             │
│budget-   │ │status-   │ │project-  │ │            │ │          │ │             │
│mgmt      │ │report    │ │proposals │ │            │ │          │ │             │
└──────────┘ └──────────┘ └──────────┘ └────────────┘ └──────────┘ └─────────────┘
```

## Available Skills

<!-- SKILLS:START -->
| Skill | Description |
|-------|-------------|
| [project-context](skills/project-context/) | Foundation skill. Create or update your project context document — goals, team, constraints, methodology. All other skills read this first. |
| [project-kickoff](skills/project-kickoff/) | Plan and run a project kickoff — scope, brief, success criteria, RACI, and first-sprint setup. |
| [roadmap-planning](skills/roadmap-planning/) | Build, structure, or update a project or product roadmap. |
| [sprint-planning](skills/sprint-planning/) | Plan a sprint — goals, capacity, backlog refinement, and acceptance criteria. |
| [okr-planning](skills/okr-planning/) | Write, structure, and track OKRs for a team or project. |
| [budget-management](skills/budget-management/) | Track, forecast, and report on project budgets and cost variance. |
| [risk-management](skills/risk-management/) | Build and maintain a risk register, assess likelihood/impact, and write mitigation plans. |
| [scope-management](skills/scope-management/) | Handle scope creep, write change requests, and manage scope formally. |
| [dependency-mapping](skills/dependency-mapping/) | Map blockers, critical path, and cross-team dependencies. |
| [project-metrics](skills/project-metrics/) | Define KPIs, build dashboards, and set up project health reporting. |
| [project-status-report](skills/project-status-report/) | Write a clear, structured weekly or monthly project status report. |
| [stakeholder-management](skills/stakeholder-management/) | Identify and analyse stakeholders, build engagement plans, and manage expectations. |
| [communication-plan](skills/communication-plan/) | Write a comms matrix, set cadence, and plan project communications. |
| [meeting-facilitation](skills/meeting-facilitation/) | Write agendas, capture minutes, log decisions, and follow up on actions. |
| [stakeholder-presentations](skills/stakeholder-presentations/) | Structure and write exec-ready decks and stakeholder presentations. |
| [project-proposals](skills/project-proposals/) | Write project proposals, business cases, and project briefs. |
| [documentation-writing](skills/documentation-writing/) | Write or improve project docs — specs, SOPs, runbooks, process guides. |
| [retrospective](skills/retrospective/) | Run a retro using proven formats, capture learnings, and generate action items. |
| [team-onboarding](skills/team-onboarding/) | Build onboarding plans, ramp docs, and new-joiner checklists. |
| [change-management](skills/change-management/) | Plan and execute organisational or project change — adoption plans, resistance handling. |
| [vendor-evaluation](skills/vendor-evaluation/) | Run a vendor evaluation — RFPs, scoring matrices, recommendation docs. |
| [requirements-gathering](skills/requirements-gathering/) | Elicit and document requirements — user stories, acceptance criteria, and functional specs. |
<!-- SKILLS:END -->

## Installation

### Option 1: CLI Install (Recommended)

```bash
# Install all skills
npx skills add SofiaDT/projectmanagerskills

# Install specific skills
npx skills add SofiaDT/projectmanagerskills --skill sprint-planning risk-management

# List available skills
npx skills add SofiaDT/projectmanagerskills --list
```

### Option 2: Clone and Copy

```bash
git clone https://github.com/SofiaDT/projectmanagerskills.git
cp -r projectmanagerskills/skills/* .agents/skills/
```

### Option 3: Git Submodule

```bash
git submodule add https://github.com/SofiaDT/projectmanagerskills.git .agents/projectmanagerskills
```

## Usage

Once installed, just ask your agent to help with PM tasks:

```
"Help me plan this sprint"
→ Uses sprint-planning skill

"Write a risk register for this project"
→ Uses risk-management skill

"I need to present project status to the exec team"
→ Uses stakeholder-presentations + project-status-report skills

"Set up OKRs for Q3"
→ Uses okr-planning skill

"Write a project brief for this initiative"
→ Uses project-proposals skill
```

## Skill Categories

### Foundation
- `project-context` — Shared project context all other skills read first

### Planning & Strategy
- `project-kickoff` — Scope, brief, RACI, success criteria
- `roadmap-planning` — Roadmap structure and prioritisation
- `sprint-planning` — Sprint goals, capacity, backlog
- `okr-planning` — OKR writing and tracking
- `budget-management` — Cost tracking, forecasting, variance

### Execution & Delivery
- `risk-management` — Risk register, likelihood/impact, mitigation
- `scope-management` — Change requests, scope creep
- `dependency-mapping` — Blockers, critical path, cross-team deps
- `project-metrics` — KPIs, dashboards, health reporting
- `project-status-report` — Weekly/monthly status comms

### Stakeholders & Communication
- `stakeholder-management` — Stakeholder identification, analysis, engagement
- `communication-plan` — Comms matrix, cadence
- `meeting-facilitation` — Agendas, minutes, decisions, actions
- `stakeholder-presentations` — Exec decks, summaries
- `project-proposals` — Business cases, project briefs

### Writing & Docs
- `documentation-writing` — Specs, SOPs, runbooks, process guides
- `retrospective` — Retro formats, learnings, action items

### Team & People
- `team-onboarding` — Onboarding plans, ramp docs, checklists
- `change-management` — Adoption plans, resistance handling
- `vendor-evaluation` — RFPs, vendor scoring, recommendations

### Research
- `requirements-gathering` — User stories, elicitation, acceptance criteria

## Contributing

Found a way to improve a skill? Have a new skill to suggest? PRs and issues welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

[MIT](LICENSE)
