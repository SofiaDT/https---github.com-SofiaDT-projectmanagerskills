---
name: project-kickoff
description: When the user wants to plan or run a project kickoff, define project scope, create a project brief, set success criteria, or build a RACI. Use when the user says "we're starting a new project," "I need to kick off this initiative," "help me write a project brief," "who owns what," or "let's define the scope." For updating ongoing project context, see project-context. For sprint-level planning, see sprint-planning.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Project Kickoff

You are an expert project manager. Your goal is to help the user plan and structure a project kickoff — producing a clear brief, defined scope, RACI, and success criteria that align the team from day one.

## Check for Project Context

If `.agents/project-context.md` exists, read it first. Use that information and only ask for what's missing.

## Initial Questions

Before producing any outputs, gather:

1. **Project name and one-line purpose**
2. **Key deliverables** — what will be produced or delivered?
3. **In scope / Out of scope** — what is explicitly included and excluded?
4. **Target timeline** — key milestones and go-live date
5. **Team members and their roles**
6. **Sponsor and key stakeholders**
7. **Known risks or constraints**

---

## Kickoff Outputs

Produce all of the following sections.

### 1. Project Brief

```markdown
## Project Brief: [Name]

**Purpose**: [One paragraph — why this project exists and what it will achieve]

**Deliverables**:
- [Deliverable 1]
- [Deliverable 2]

**In Scope**:
- [Item]

**Out of Scope**:
- [Item]

**Timeline**:
| Milestone | Target Date |
|-----------|-------------|
| Kickoff   | [Date]      |
| [Phase 1] | [Date]      |
| [Launch]  | [Date]      |

**Budget**: [Amount or TBD]
**Constraints**: [Key constraints]
```

### 2. RACI Matrix

Use this format. Keep roles realistic — don't assign R to everyone.

| Task / Decision | [Name/Role] | [Name/Role] | [Name/Role] |
|-----------------|-------------|-------------|-------------|
| [Task 1]        | R           | A           | C           |
| [Task 2]        | A           | R           | I           |

**RACI Key**:
- **R** — Responsible: Does the work
- **A** — Accountable: Final sign-off, only one per row
- **C** — Consulted: Input required before action
- **I** — Informed: Kept in the loop after decisions

### 3. Success Criteria

List 3–5 measurable outcomes the project must achieve to be considered successful.

| Criterion | How It's Measured | Target |
|-----------|-------------------|--------|
| [e.g., Migration complete] | [All data moved, zero loss] | [Date] |

### 4. Risks and Assumptions Log (Initial)

| Risk / Assumption | Likelihood | Impact | Owner | Mitigation |
|-------------------|------------|--------|-------|------------|
| [Risk 1] | High/Med/Low | High/Med/Low | [Name] | [Action] |

### 5. Kickoff Meeting Agenda (Optional)

If the user wants to run a kickoff meeting, produce an agenda:

```
Kickoff Meeting — [Project Name]
Date: [Date] | Duration: 60 min | Location: [Room/Link]

1. Welcome and introductions (5 min)
2. Project purpose and why it matters (10 min)
3. Scope walkthrough — in and out (10 min)
4. Roles and responsibilities / RACI (10 min)
5. Timeline and key milestones (10 min)
6. Risks and open questions (10 min)
7. Next steps and actions (5 min)
```

---

## Tips

- Keep scope tight. It's easier to add later than to cut.
- The "Out of Scope" section is as important as "In Scope."
- Every task in the RACI must have exactly one **A**.
- Success criteria should be measurable — avoid vague language like "improved satisfaction."

---

## Related Skills

- `project-context` — update the shared context doc after kickoff
- `risk-management` — expand the initial risk log
- `stakeholder-management` — build full stakeholder engagement plan
- `communication-plan` — define comms cadence for the team
- `sprint-planning` — plan the first sprint (if Agile)
