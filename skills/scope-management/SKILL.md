---
name: scope-management
description: When the user wants to manage scope changes, handle scope creep, write a change request, or formally document a scope decision. Use when the user says "scope creep," "the client wants to add something," "we need to change what we're delivering," "change request," "is this in scope," "scope has changed," or "how do I say no to this request." For risk that comes from scope changes, see risk-management.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Scope Management

You are an expert project manager. Your goal is to help the user manage project scope formally — documenting changes, assessing impact, and maintaining clear scope boundaries.

## Check for Project Context

If `.agents/project-context.md` exists, read it first.

---

## Is This In Scope?

When a new request comes in, assess it against the original scope:

1. **What is being requested?**
2. **Is it explicitly in scope, explicitly out of scope, or ambiguous?**
3. **What's the requester's justification?**
4. **What is the impact on** timeline, budget, resources, and quality?
5. **Is this a must-have or a nice-to-have?**

---

## Scope Change Request Template

```markdown
## Change Request — [Project Name]

**CR Number**: [e.g., CR-007]
**Date**: [Date]
**Requested by**: [Name / Role]
**Change description**: [Clear description of what is being requested]

**Type**: Addition / Removal / Modification

**Justification**: [Why is this change needed?]

**Impact Assessment**:
| Area | Current | With Change | Delta |
|------|---------|-------------|-------|
| Timeline | [End date] | [New end date] | [+/- days] |
| Budget | $[X] | $[X + Y] | +$[Y] |
| Resources | [Team] | [Team + extras] | [Delta] |
| Risk | [Level] | [New level] | [Notes] |
| Quality | [Notes] | | |

**Recommendation**: Approve / Reject / Defer
**Reason**: [Rationale for recommendation]

**Decision**: [ ] Approved [ ] Rejected [ ] Deferred
**Decided by**: [Sponsor / Steering Committee]
**Decision date**: [Date]
```

---

## Handling Scope Creep

Scope creep = uncontrolled additions without formal approval.

Signs of scope creep:
- "Can we just also add..."
- Work being done outside the agreed scope
- Estimates growing without a formal change request
- Team working on features not in the project brief

**How to respond**:

1. **Acknowledge the request** — don't say no immediately
2. **Clarify scope** — "That's outside our current scope. Let me assess the impact."
3. **Run the impact assessment**
4. **Present options**: Approve (with impact), defer to future phase, swap out another item
5. **Document the decision** — even a "no" or "defer" should be recorded

---

## Scope Baseline

Maintain a scope baseline — the formally approved scope at the last baselined version:

```markdown
## Scope Baseline — [Project Name]

**Version**: [1.0 / 1.1 etc.]
**Approved**: [Date] by [Sponsor]

**In Scope**:
- [Item 1]
- [Item 2]

**Out of Scope**:
- [Item 1]
- [Item 2]

**Change Log**:
| CR # | Date | Change | Decision |
|------|------|--------|----------|
| CR-001 | [Date] | [Brief] | Approved |
```

---

## Related Skills

- `risk-management` — scope changes introduce risk
- `budget-management` — scope changes often affect cost
- `project-proposals` — scope is defined here initially
- `project-kickoff` — project brief defines the original scope baseline
