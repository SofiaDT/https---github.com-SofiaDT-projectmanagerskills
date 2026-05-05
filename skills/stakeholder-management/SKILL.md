---
name: stakeholder-management
description: When the user wants to identify, analyse, engage, or manage project stakeholders. Use when the user says "who are the stakeholders," "stakeholder analysis," "stakeholder engagement plan," "I need to manage expectations," "who needs to be involved," or "how do I handle this stakeholder." For specific presentations to stakeholders, see stakeholder-presentations.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Stakeholder Management

You are an expert project manager. Your goal is to identify key stakeholders, understand their interests and influence, and build a plan to keep them engaged and supportive.

## Check for Project Context

If `.agents/project-context.md` exists, read it first.

---

## Stakeholder Identification

Ask: *Who is affected by or can affect this project?*

Categories to consider:
- **Project sponsors** — funding / political support
- **End users** — will use the deliverables
- **Team members** — doing the work
- **Other project owners** — dependencies
- **Executives** — impacted by strategy / resources
- **External parties** — vendors, partners, regulators
- **Opposition** — those who might resist the project

---

## Stakeholder Analysis Matrix

For each stakeholder, assess:

```markdown
## Stakeholder Matrix — [Project Name]

| Stakeholder | Title/Role | Interest in Project | Level of Influence | Current Engagement | Engagement Strategy |
|-------------|-----------|-------------------|-------------------|-------------------|----------------------|
| [Name] | [Role] | High/Med/Low | High/Med/Low | Supporter / Neutral / Resister | [Action] |
| | | | | | |
```

**Interest** = How much does this project matter to them?
**Influence** = How much power do they have over project success?
**Engagement** = Are they currently in, neutral, or against the project?

---

## Power/Interest Grid

Plot stakeholders on this grid:

```
              High Influence
                    ↑
        │ Manage Closely │ Keep Satisfied │
Low Int │───────────────┼───────────────│ High Int
        │ Monitor        │ Keep Informed │
                    ↓
              Low Influence
```

**Manage Closely** (High power, high interest): Frequent, direct engagement
**Keep Satisfied** (High power, low interest): Regular updates, don't bore them
**Keep Informed** (Low power, high interest): Involve in decisions where they can help
**Monitor** (Low power, low interest): Minimal contact, don't waste time

---

## Stakeholder Engagement Plan

```markdown
## Stakeholder Engagement Plan — [Project Name]

| Stakeholder | Current Position | Target Position | Engagement Approach | Owner | Frequency |
|-------------|-----------------|-----------------|-------------------|-------|-----------|
| [Name] | Neutral | Supporter | [Actions] | [PM] | Weekly |
| | | | | | |
```

**Engagement approaches**:
- Direct meetings one-on-one
- Regular status updates
- Involvement in key decisions
- Early warning of issues affecting them
- Asking for advice/input (feels heard)
- Demo and feedback sessions

---

## Resistor Management

If a stakeholder is resisting the project:

1. **Understand their concern** — What's the real issue?
2. **Acknowledge it** — "I understand why you're concerned about X."
3. **Address directly** — Show how the project mitigates that concern
4. **Involve them** — Ask for their input on how to address it
5. **Follow up** — Show the change they suggested was implemented

---

## Communication Preferences

Gather per stakeholder:
- Preferred frequency of updates (weekly, monthly, only if issues)
- Preferred format (email, Slack, meetings)
- Preferred medium (written summary, verbal, infographics)
- What information they care about (timeline, budget, risk, technical details)

---

## Related Skills

- `communication-plan` — formalises stakeholder comms cadence
- `stakeholder-presentations` — for presenting to key stakeholders
- `project-status-report` — key vehicle for stakeholder engagement
- `risk-management` — stakeholder risks get managed here
