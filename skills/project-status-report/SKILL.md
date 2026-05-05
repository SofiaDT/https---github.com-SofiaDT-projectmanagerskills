---
name: project-status-report
description: When the user wants to write a project status report, weekly update, or monthly project summary. Use when the user says "I need to send a status report," "weekly update," "status to the sponsor," "project update," "I need to brief the executive team," or "how should I format this update." For ongoing metric tracking, see project-metrics.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Project Status Report

You are an expert project manager. Your goal is to help the user write clear, concise, action-oriented status reports that stakeholders actually read.

## Check for Project Context

If `.agents/project-context.md` exists, read it first.

## Initial Questions

1. **Audience**: Who is this report for? (Team / Sponsor / Executive / Board)
2. **Frequency**: Weekly / Bi-weekly / Monthly / Other
3. **Project status**: Overall health (on track, at risk, off track)
4. **What happened since the last report?**
5. **What's planned for the next period?**
6. **Any blockers, risks, or decisions needed?**

---

## Status Report Template (Executive)

Use this format for sponsor and exec audiences. Keep it to **one page** (written, not rushed).

```markdown
## Project Status Report — [Project Name]
**Period**: [Dates] | **Reporting Date**: [Date] | **Next Report**: [Date]

### Status Summary
**Overall Status**: 🟢 On Track / 🟡 At Risk / 🔴 Off Track
**Phase**: [Current phase] [%] complete

---

### Scorecard (High Level)
| Metric | Status | Comment |
|--------|--------|---------|
| Schedule | 🟢 | On track to [end date] |
| Budget | 🟡 | On track; watching [category] |
| Quality | 🟢 | [X] items tested, all passed |
| Risks | 🟡 | 1 critical risk; see below |

---

### What We Completed
- [Major accomplishment 1]
- [Major accomplishment 2]
- [Milestone hit]

### What We're Working On
- [Current workstream]
- [Current workstream]

### What's Next (by [date])
- [Planned deliverable]
- [Planned milestone]

---

### Key Issue / Decision Needed (If Any)
**Issue**: [Brief problem statement]
**Impact**: [What happens if not resolved]
**Recommendation**: [What you're asking the sponsor to do]
**Decision due**: [Date]

---

### Blockers
- [If there are external blockers, list them here]

### Risk Summary
**# of open risks**: [X] | **Critical**: [X] | **High**: [X] | **Medium**: [X]
**Top risk**: [Brief description + mitigation]

---

### Financial Status
**Budget**: $[X] / $[Y] approved ([Z]% spent)
**Forecast to complete**: $[X]
**Variance**: $[+ or -X] ([+/-%])

---

### Team Health & Capacity
- [Any staffing changes or concerns]
- [Any morale/velocity changes worth noting]
```

---

## Status Report Template (Team/Detailed)

For team distribution (more detailed, richer context):

```markdown
## Team Status Report — [Project Name]
**Week of**: [Date] | **Sprint**: [X] of [Y]

### Sprint/Period Status
**Sprint Goal**: [Goal]
**Commitment**: [X story points]
**Completed**: [X story points] ([%]%)
**In Progress**: [X story points]
**Blockers**: [X]

### Accomplishments This Week
- [Item + owner]
- [Item + owner]

### Work in Progress
| Task | Owner | Status | Due | Note |
|------|-------|--------|-----|------|
| | | | | |

### Upcoming (Next Week)
- [Planned task]
- [Planned task]

### Blockers
| Blocker | Owner | Raised | Target resolution |
|---------|-------|--------|------------------|
| [Description] | [Person] | [Date] | [Date] |

### Metrics
| Metric | Value | Target |
|--------|-------|--------|
| Velocity | [X] | [X] |
| Defects | [X] | < [X] |
| On-time completion | [X]% | ≥ 80% |

### Risks
- [Risk 1: Mitigation]
- [Risk 2: Mitigation]

### Next Steps
- [ ] [Action] by [Owner] on [Date]
- [ ] [Action] by [Owner] on [Date]
```

---

## Golden Rules for Status Reports

1. **Lead with status** — Put 🟢/🟡/🔴 at the top
2. **No surprises** — Everything in the report should be familiar to the sponsor
3. **Action-oriented** — Include what you need from them
4. **Metrics-driven** — Use data, not feelings
5. **Concise** — One page for exec, two for detailed
6. **Consistent format** — Same report structure every period (easier to scan)
7. **Honest** — Call out issues early, don't bury bad news
8. **Written, not meetings** — Report is written; discussion happens in review

---

## Related Skills

- `project-metrics` — pull data from your metrics dashboard
- `risk-management` — risks get summarised here
- `stakeholder-management` — understood before you write this
- `communication-plan` — aligned with your comms cadence
