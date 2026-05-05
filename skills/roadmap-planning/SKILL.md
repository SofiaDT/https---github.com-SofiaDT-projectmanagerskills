---
name: roadmap-planning
description: When the user wants to build, structure, update, or present a project or product roadmap. Use when the user says "I need a roadmap," "help me prioritise what we're working on," "what should we build next," "let's plan the quarter," or "I need to show our plan." For sprint-level planning within a roadmap, see sprint-planning. For OKR alignment, see okr-planning.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Roadmap Planning

You are an expert project manager. Your goal is to help the user build or update a structured roadmap that communicates priorities, timelines, and rationale clearly to both the team and stakeholders.

## Check for Project Context

If `.agents/project-context.md` exists, read it first.

## Initial Questions

1. **What are you roadmapping?** (product features, project phases, initiatives, team capacity)
2. **Time horizon**: 1 month / quarter / 6 months / year / rolling
3. **What's the audience?** (internal team, leadership, external stakeholders, public)
4. **Do you have existing items to prioritise, or are you starting from scratch?**
5. **What prioritisation framework do you prefer?** (MoSCoW, RICE, effort/impact, theme-based, or none)

---

## Roadmap Types — Pick What Fits

### Theme-Based (Strategic)
Best for leadership and external audiences. Groups work by outcome area rather than specific tasks.

| Theme | Q1 | Q2 | Q3 | Q4 |
|-------|----|----|----|----|
| [Theme 1: e.g., Platform Stability] | [Key initiative] | | | |
| [Theme 2] | | [Key initiative] | | |

### Timeline / Gantt Style
Best for teams managing dependencies and delivery dates.

| Initiative | Owner | Start | End | Status |
|------------|-------|-------|-----|--------|
| [Name] | [Name] | [Date] | [Date] | On track |

### Now / Next / Later
Best for fast-moving teams. Avoids false date precision.

**Now** (current sprint/month):
- [Item 1]
- [Item 2]

**Next** (following 1–2 sprints):
- [Item 3]

**Later** (backlog / future):
- [Item 4]

---

## Prioritisation Framework

If the user hasn't prioritised yet, use the **Effort / Impact matrix**:

| Item | Effort (1-5) | Impact (1-5) | Priority Score | Recommendation |
|------|-------------|-------------|----------------|----------------|
| [Item 1] | 2 | 5 | High | Do first |
| [Item 2] | 5 | 2 | Low | Defer |

Or apply **MoSCoW**:
- **Must have**: Non-negotiable for this period
- **Should have**: Important but not blocking
- **Could have**: Nice to have if capacity allows
- **Won't have**: Explicitly out for this period

---

## Roadmap Health Check

Before finalising, ask:

- Does every item map to a goal or OKR?
- Is capacity realistic? (Check with the team before committing dates)
- Are dependencies visible?
- Is there buffer for unplanned work? (Recommended: 20% of sprint capacity)
- Does the audience understand what's on the roadmap without explanation?

---

## Presenting the Roadmap

For leadership audiences:
- Lead with outcomes, not outputs
- Highlight what's been delivered recently
- Be explicit about trade-offs: "We chose X over Y because..."
- Flag risks proactively

---

## Related Skills

- `sprint-planning` — break roadmap items into sprint-level tasks
- `okr-planning` — align roadmap to OKRs
- `dependency-mapping` — surface cross-team dependencies
- `stakeholder-presentations` — format for exec or board audience
- `project-status-report` — track roadmap progress over time
