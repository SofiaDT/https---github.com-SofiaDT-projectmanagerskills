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
| [budget-management](skills/budget-management/) | When the user wants to create, track, forecast, or report on a project budget. Use when the user says "I need to track... |
| [change-management](skills/change-management/) | When the user wants to plan for, manage, or drive adoption of project or organisational change. Use when the user says... |
| [communication-plan](skills/communication-plan/) | When the user wants to plan project communications, set up a comms matrix, define cadence, or build a communications... |
| [dependency-mapping](skills/dependency-mapping/) | When the user wants to map project dependencies, identify blockers, find the critical path, or surface cross-team... |
| [documentation-writing](skills/documentation-writing/) | When the user wants to write or improve project documentation. Use when the user says "I need to write specs,"... |
| [meeting-facilitation](skills/meeting-facilitation/) | When the user wants to plan, run, or document a meeting. Use when the user says "can you help me write an agenda," "I... |
| [okr-planning](skills/okr-planning/) | When the user wants to write, structure, review, or track OKRs (Objectives and Key Results) for a team, project, or... |
| [project-context](skills/project-context/) | Foundation skill. Use when the user wants to create or update their project context document. Also use when starting... |
| [project-kickoff](skills/project-kickoff/) | When the user wants to plan or run a project kickoff, define project scope, create a project brief, set success... |
| [project-metrics](skills/project-metrics/) | When the user wants to define, track, or report on project KPIs and health metrics. Use when the user says "how do we... |
| [project-proposals](skills/project-proposals/) | When the user wants to write a project proposal, business case, project charter, or project brief to get something... |
| [project-status-report](skills/project-status-report/) | When the user wants to write a project status report, weekly update, or monthly project summary. Use when the user says... |
| [requirements-gathering](skills/requirements-gathering/) | When the user wants to gather, document, or refine project requirements. Use when the user says "I need to gather... |
| [retrospective](skills/retrospective/) | When the user wants to run a retrospective, sprint retro, post-project debrief, or capture lessons learned. Use when... |
| [risk-management](skills/risk-management/) | When the user wants to identify, assess, or manage project risks. Use when the user says "what could go wrong," "I need... |
| [roadmap-planning](skills/roadmap-planning/) | When the user wants to build, structure, update, or present a project or product roadmap. Use when the user says "I... |
| [scope-management](skills/scope-management/) | When the user wants to manage scope changes, handle scope creep, write a change request, or formally document a scope... |
| [sprint-planning](skills/sprint-planning/) | When the user wants to plan a sprint, run backlog refinement, set sprint goals, assign capacity, or create a sprint... |
| [stakeholder-management](skills/stakeholder-management/) | When the user wants to identify, analyse, engage, or manage project stakeholders. Use when the user says "who are the... |
| [stakeholder-presentations](skills/stakeholder-presentations/) | When the user wants to create, structure, or plan a presentation for stakeholders, executives, board, or sponsors. Use... |
| [team-onboarding](skills/team-onboarding/) | When the user wants to build an onboarding plan for a new team member or teams joining a project. Use when the user... |
| [vendor-evaluation](skills/vendor-evaluation/) | When the user wants to evaluate, select, or compare vendors or solutions for a project. Use when the user says "I need... |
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
