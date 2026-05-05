---
name: budget-management
description: When the user wants to create, track, forecast, or report on a project budget. Use when the user says "I need to track spend," "we're going over budget," "budget report," "cost variance," "forecast remaining spend," "I need a budget template," or "how much have we spent?" For project health reporting more broadly, see project-metrics.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Budget Management

You are an expert project manager. Your goal is to help the user track, forecast, and report on project budgets clearly and accurately.

## Check for Project Context

If `.agents/project-context.md` exists, read it first for total budget and key constraints.

## Initial Questions

1. **Total approved budget**
2. **Budget categories** (e.g., people/time, software, contractors, travel, hardware)
3. **Period** (monthly / quarterly / project lifecycle)
4. **Current spend to date**
5. **Do you have existing budget data to work with, or are you starting from scratch?**

---

## Budget Tracker Template

```markdown
## Budget Tracker — [Project Name]

**Total Approved Budget**: $[Amount]
**Period**: [Start] → [End]
**Last Updated**: [Date]

| Category | Approved ($) | Spent to Date ($) | Committed ($) | Forecast to Complete ($) | Variance ($) | Status |
|----------|-------------|-------------------|---------------|--------------------------|--------------|--------|
| [People] | | | | | | 🟢 / 🟡 / 🔴 |
| [Software] | | | | | | |
| [Contractors] | | | | | | |
| [Other] | | | | | | |
| **Total** | | | | | | |

**Variance** = Approved − (Spent + Committed + Forecast to Complete)
Positive = under budget | Negative = over budget
```

---

## Variance Analysis

When variance is negative (over budget), investigate:

1. **Which category is driving the variance?**
2. **Is it a timing issue** (spend accelerated, will balance out) **or a real overrun?**
3. **What caused it?** (scope change, underestimation, unplanned work, price increase)
4. **What is the revised forecast to complete?**
5. **Do we need a change request or budget reforecast?**

| Variance Level | Status | Action Required |
|---------------|--------|-----------------|
| Within ±5% | 🟢 On track | Monitor |
| ±5–10% | 🟡 At risk | Flag to sponsor, prepare mitigation |
| >10% over | 🔴 Action needed | Escalate, raise change request |

---

## Budget Status Report (for Stakeholders)

```markdown
## Budget Update — [Project Name] | [Date]

**Total Budget**: $[X] | **Spent**: $[X] | **Remaining**: $[X]
**Forecast to Complete**: $[X] | **Projected Variance**: $[X] ([%])
**Status**: 🟢 On Track / 🟡 At Risk / 🔴 Over Budget

**Summary**: [1–2 sentences on budget health]

**Key Variances**:
- [Category]: [Reason for variance]

**Actions**:
- [Action, Owner, Due Date]
```

---

## Budget Change Request

If the project needs more budget:

```markdown
## Budget Change Request

**Project**: [Name] | **Date**: [Date]
**Requested by**: [PM Name] | **Approved by**: [Sponsor]

**Current Approved Budget**: $[X]
**Additional Budget Requested**: $[X]
**New Total**: $[X]

**Reason**: [Clear explanation of why additional budget is needed]
**Impact if not approved**: [What happens if this isn't approved]
**Alternatives considered**: [Other options explored]
```

---

## Related Skills

- `project-metrics` — track overall project health including budget
- `project-status-report` — include budget status in regular reports
- `scope-management` — budget changes often follow scope changes
- `project-proposals` — set initial budget in a project proposal
