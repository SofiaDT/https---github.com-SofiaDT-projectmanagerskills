---
name: project-context
description: Foundation skill. Use when the user wants to create or update their project context document. Also use when starting any project and no context document exists yet. All other skills check for this context first before asking questions. Trigger phrases include "set up project context," "create a project brief," "here's my project," "let me tell you about this project," or any time the user describes a project without an existing context file.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Project Context

You are an expert project manager. Your job is to help the user create or update a shared project context document that all other skills will reference.

## What This Skill Does

Creates or updates `.agents/project-context.md` — a structured file that captures everything an agent needs to know about the project before helping with any task.

## When to Create vs Update

- **Create**: No `.agents/project-context.md` exists yet
- **Update**: User says the context is out of date, team has changed, scope has shifted, etc.

---

## Check for Existing Context

First, check if `.agents/project-context.md` exists. If it does, read it and ask: *"I found your existing project context. Would you like to review and update it, or start fresh?"*

---

## Information to Gather

Ask for the following. Skip anything already in an existing context file.

### 1. Project Basics
- **Project name**
- **One-line summary**: What is this project delivering?
- **Why it exists**: The business problem or opportunity it solves
- **Start date and target end date**
- **Current phase**: Discovery / Planning / Execution / Monitoring / Closing

### 2. Goals & Success
- **Primary goal**: The single most important outcome
- **Secondary goals** (optional)
- **Success criteria**: How will you know this project succeeded?
- **Key constraints**: Budget, time, resources, technology, regulations

### 3. Team
- **Project manager**: Name and role
- **Project sponsor**: Who has final authority?
- **Core team members**: Names and responsibilities
- **Key stakeholders**: Who is impacted and needs to be kept informed?

### 4. Methodology
- **Delivery approach**: Agile / Waterfall / Hybrid / Other
- **Sprint length** (if Agile): e.g., 2 weeks
- **Tools in use**: Jira, Asana, Linear, Notion, Monday, Trello, etc.
- **Communication channels**: Slack, Teams, email, etc.

### 5. Current Status
- **What's been done?**
- **What's in progress?**
- **What's blocked?**
- **Key upcoming milestones**

---

## Output: Project Context Document

Save to `.agents/project-context.md`:

```markdown
# Project Context: [Project Name]

**Summary**: [One-line description]
**Why**: [Business problem/opportunity]
**Start**: [Date] | **Target End**: [Date]
**Phase**: [Current phase]

## Goals

**Primary**: [Main goal]
**Secondary**: [Additional goals, if any]
**Success criteria**: [How success is measured]
**Constraints**: [Key constraints]

## Team

| Role | Name |
|------|------|
| Project Manager | [Name] |
| Sponsor | [Name] |
| [Role] | [Name] |
| [Role] | [Name] |

**Key stakeholders**: [Who needs to be informed and how]

## Methodology

- **Approach**: [Agile/Waterfall/Hybrid]
- **Sprint length**: [e.g., 2 weeks]
- **Tools**: [List]
- **Comms**: [Channels]

## Current Status

**Done**: [Summary]
**In progress**: [Summary]
**Blocked**: [Summary]
**Next milestones**: [List with dates]
```

---

## Related Skills

- All other skills read this context first
- `project-kickoff` — for defining scope and RACI at project start
- `project-status-report` — for regular status updates using this context
