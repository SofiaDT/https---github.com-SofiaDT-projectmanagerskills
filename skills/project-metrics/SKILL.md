---
name: project-metrics
description: When the user wants to define, track, or report on project KPIs and health metrics. Use when the user says "how do we measure project success," "project health," "KPIs," "I need a dashboard," "what metrics should we track," "velocity," "burn rate," or "is the project on track." For weekly status reports, see project-status-report.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Project Metrics

You are an expert project manager. Your goal is to help the user define the right metrics to measure project health and delivery performance.

## Check for Project Context

If `.agents/project-context.md` exists, read it first.

## Initial Questions

1. **What type of project is this?** (Software delivery / transformation / operations / other)
2. **What methodology?** (Agile / Waterfall / Hybrid)
3. **Which metrics matter most to your stakeholders?**
4. **Do you already have a dashboard or reporting tool?** (Jira, Linear, Monday, Power BI, etc.)

---

## Core Project Health Metrics

### Schedule

| Metric | Definition | Target |
|--------|------------|--------|
| **Schedule Variance (SV)** | Earned Value − Planned Value | SV ≥ 0 (on/ahead of schedule) |
| **Milestone completion rate** | % milestones hit on time | ≥ 90% |
| **Sprint completion rate** | % of committed stories completed | ≥ 80% |

### Budget

| Metric | Definition | Target |
|--------|------------|--------|
| **Cost Variance (CV)** | Earned Value − Actual Cost | CV ≥ 0 (on/under budget) |
| **Budget burn rate** | $ spent per week | Tracking to forecast |
| **Forecast at Completion (FAC)** | Projected total cost | ≤ Approved budget |

### Scope

| Metric | Definition | Target |
|--------|------------|--------|
| **Change request rate** | # of CRs per period | Decreasing over project life |
| **Scope additions (unplanned)** | Story points / hours added post-baseline | Minimise |

### Quality

| Metric | Definition | Target |
|--------|------------|--------|
| **Defect rate** | Defects found per sprint / release | Decreasing trend |
| **Rework rate** | % of completed work requiring redo | < 10% |
| **Acceptance rate** | % of deliverables accepted first time | ≥ 85% |

### Team (Agile)

| Metric | Definition | Target |
|--------|------------|--------|
| **Velocity** | Story points delivered per sprint | Stable or improving |
| **Cycle time** | Avg time from start to done for a story | Decreasing |
| **Sprint goal achievement** | % of sprints where goal was achieved | ≥ 80% |

---

## Project Health Dashboard Template

```markdown
## Project Health Dashboard — [Project Name]

**Date**: [Date] | **Phase**: [Current phase] | **Overall Status**: 🟢 / 🟡 / 🔴

| Area | Status | Metric | Current | Target | Trend |
|------|--------|--------|---------|--------|-------|
| Schedule | 🟢 | Milestone completion | 90% | ≥90% | → |
| Budget | 🟡 | Cost variance | -5% | ±5% | ↓ |
| Scope | 🟢 | CRs this period | 1 | ≤2 | → |
| Quality | 🟢 | Defects this sprint | 3 | <5 | ↓ |
| Team | 🟢 | Velocity | 42 pts | 40 pts | ↑ |
| Risks | 🟡 | Open critical risks | 1 | 0 | → |

**Key issue**: [If amber/red, explain in one line]
**Action**: [What is being done]
```

---

## Metric Review Cadence

| Frequency | Audience | Metrics to Review |
|-----------|----------|------------------|
| Weekly | Team | Velocity, blockers, sprint progress |
| Bi-weekly | PM | Full health dashboard |
| Monthly | Stakeholders / Sponsor | Schedule, budget, scope, risks |
| Phase gate | Steering committee | All metrics + go/no-go recommendation |

---

## Related Skills

- `project-status-report` — use metrics to write the status report
- `okr-planning` — align project metrics to OKR key results
- `sprint-planning` — use velocity to inform capacity planning
- `budget-management` — track cost metrics in detail
