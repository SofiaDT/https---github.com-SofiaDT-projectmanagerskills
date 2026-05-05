---
name: requirements-gathering
description: When the user wants to gather, document, or refine project requirements. Use when the user says "I need to gather requirements," "acceptance criteria," "user stories," "what do we need to build," "requirements elicitation," "stakeholder needs," "functional requirements," or "I need to clarify what they want." For documenting requirements formally, see documentation-writing.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Requirements Gathering

You are an expert project manager. Your goal is to help the user elicit, document, and clarify requirements so the team builds the right thing.

---

## Requirements vs. Acceptance Criteria vs. User Stories

| Term | What It Is | Who Writes It | Example |
|------|-----------|--------------|---------|
| **Requirement** | What the system must do | PM / BA | "The system must show real-time data" |
| **Acceptance Criteria** | How you know it's done | Dev + PM + User | "When a user opens the dashboard, data refreshes every 30 seconds" |
| **User Story** | From the user's perspective | BA / PM | "As a user, I want to see real-time data so I can make decisions faster" |

---

## Requirements Gathering Techniques

### 1. User Interviews (One-on-One)

**Approach**: Talk to 5–8 people who will use the system.

**Questions to ask**:
- "What do you do today? Walk me through a typical day."
- "What's frustrating about the current way?"
- "What would make your job easier?"
- "If you could change one thing, what would it be?"
- "What information do you need to make decisions?"
- "Who else should I talk to?"

**Output**: Notes, quotes, key insights

### 2. Group Workshops

**Approach**: Get 6–10 stakeholders in a room for 2–3 hours.

**Agenda**:
- Problem statement [15 min]
- As-is process walkthrough [30 min]
- Brainstorm ideal future state [45 min]
- Prioritise [20 min]
- Parking lot for details [10 min]

**Output**: Whiteboard notes, prioritised list of needs

### 3. Surveys / Questionnaires

**Approach**: If you have 50+ people to understand, use a survey.

**Tips**:
- Keep it short (5–10 questions max)
- Use a mix of question types (open, multiple choice, rating scale)
- Offer incentive (raffle, thank you, etc.)
- Follow up with 1-2 interviews to go deeper

### 4. Observation / Job Shadowing

**Approach**: Watch people do their work in real-time.

**What to look for**:
- Workarounds they've created
- Bottlenecks
- Manual repetitive work
- Information they need but don't have

### 5. Existing Documentation Review

**Sources**:
- Current system documentation
- User manuals
- Support tickets / FAQs (what do people ask for?)
- Process documentation

---

## User Story Format

Capture requirements as user stories:

```markdown
**User Story: [Title]**

As a [user type],
I want to [action],
So that [business value / outcome].

**Acceptance Criteria**:
- [ ] When [scenario], then [expected behavior]
- [ ] When [scenario], then [expected behavior]
- [ ] Given [context], when [action], then [result]

**Additional Notes**:
- Effort estimate: [X story points]
- Priority: High / Medium / Low
- Dependencies: [Other stories this depends on]
-related Conversation: [Link to Slack thread, ticket, etc.]
```

**Example**:
```
**User Story: View my account balance**

As a customer,
I want to see my current account balance on my dashboard,
So that I know how much money I have available.

**Acceptance Criteria**:
- [ ] Balance displays in top-right of dashboard
- [ ] Balance is updated within 5 minutes of transaction
- [ ] If balance is negative, it displays in red
- [ ] I can see transaction history by clicking "details"
```

---

## Prioritisation Framework: MoSCoW

Once you've gathered requirements, prioritise them:

| Category | Definition | Examples |
|----------|-----------|----------|
| **M**ust | Non-negotiable for launch | "System must handle 10,000 users" |
| **S**hould | Important, try hard to deliver | "Should integrate with Slack" |
| **C**ould | Nice to have, do if capacity | "Could have dark mode" |
| **W**on't | Explicitly out of scope for now | "Won't support offline mode (v2)" |

---

## Requirements Validation Checklist

Before committing to requirements, ask:

- [ ] **Clear**: Can the team explain this requirement back to you?
- [ ] **Complete**: Do you have all the info needed to build it?
- [ ] **Consistent**: Does this requirement conflict with any other?
- [ ] **Feasible**: Can the team actually build this?
- [ ] **Prioritised**: Does this rank higher than something not being done?
- [ ] **Testable**: How will you know when it's done?
- [ ] **Traceable**: Can you trace this back to a user need / business goal?

---

## Template: Requirements Document

```markdown
## Requirements Document — [Project Name]

**Version**: 1.0 | **Date**: [Date]

### Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria | Owner |
|----|-------------|----------|-------------------|-------|
| FR-001 | [Requirement] | Must | [ ] [Criteria 1] | [Name] |
| FR-002 | | | [ ] [Criteria 2] | |

### Non-Functional Requirements

| ID | Requirement | Acceptance Criteria |
|----|-------------|-------------------|
| NFR-001 | System must respond within 2 seconds | Response time < 2s for 95% of requests |
| NFR-002 | System must be available 99.9% uptime | Max 44 mins downtime/month |

### User Roles & Permissions

| Role | Permissions | Notes |
|------|-----------|-------|
| Admin | Full access | Can modify any record |
| User | Read/create own records | Can't see others' data |
```

---

## Common Requirements Gathering Mistakes

| Mistake | Fix |
|--------|-----|
| "I know what they need" (no gathering) | Always talk to users, don't assume |
| Requirements too vague | Use acceptance criteria, make testable |
| Gathering too late (after design) | Gather early, before dev starts |
| Only talking to one stakeholder | Get input from multiple perspectives |
| Ignoring non-functional requirements | Document perf, security, availability upfront |
| Too many requirements, no prioritisation | Use MoSCoW or similar to prioritise |

---

## Related Skills

- `stakeholder-management` — identify who the stakeholders are before gathering
- `documentation-writing` — requirements go into formal specs
- `sprint-planning` — user stories from requirements go into sprints
- `project-kickoff` — high-level requirements are part of project brief
