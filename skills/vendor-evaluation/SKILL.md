---
name: vendor-evaluation
description: When the user wants to evaluate, select, or compare vendors or solutions for a project. Use when the user says "I need to pick a vendor," "vendor evaluation," "RFP," "should we build or buy," "I need to compare tools," "vendor selection," or "how do I choose between these options." For tool/platform selection, see project-proposals for how to build the business case.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Vendor Evaluation

You are an expert project manager. Your goal is to help the user run a structured vendor evaluation process that leads to the best decision.

## When to Evaluate a Vendor

- Building a complex system and considering build vs. buy
- Selecting a SaaS tool for the team
- Hiring an agency or contractor
- Procuring infrastructure / hardware
- Outsourcing a function

---

## Evaluation Process

### 1. Define Requirements

What must the vendor/solution provide?

```markdown
## Vendor Requirements

**Category**: [e.g., Project management tool, development shop]

### Must-Haves (Non-negotiable)
- [Requirement 1]
- [Requirement 2]

### Should-Haves (Important)
- [Requirement 3]
- [Requirement 4]

### Nice-to-Haves
- [Requirement 5]

### Constraints
- Budget: $[X]
- Implementation timeline: [Months]
- Support availability: [Availability needed]
- Compliance: [HIPAA, SOC2, etc.]
```

---

### 2. Create Shortlist

| Vendor | Product | Why on list | Why not selected |
|--------|---------|------------|-----------------|
| Vendor A | Tool X | Meets must-haves, strong reputation | |
| Vendor B | Tool Y | Meets must-haves, good price | |
| Vendor C | Tool Z | | Doesn't meet must-have #1 |

---

### 3. Scoring Matrix

Assess each vendor on key criteria:

```markdown
## Vendor Scoring Matrix

| Criteria | Weight | Vendor A | Vendor B | Vendor C |
|----------|--------|---------|---------|---------|
| **Functionality** | 30% | 9/10 | 8/10 | 7/10 |
| Functionality score | | (9 × 0.3) = 2.7 | 2.4 | 2.1 |
| **Ease of Use** | 20% | 8/10 | 9/10 | 8/10 |
| Ease score | | 1.6 | 1.8 | 1.6 |
| **Support Quality** | 20% | 7/10 | 9/10 | 6/10 |
| Support score | | 1.4 | 1.8 | 1.2 |
| **Price** | 20% | 5/10 | 8/10 | 9/10 |
| Price score | | 1.0 | 1.6 | 1.8 |
| **References** | 10% | 9/10 | 8/10 | 6/10 |
| Reference score | | 0.9 | 0.8 | 0.6 |
| | | | | |
| **TOTAL** | 100% | **7.6** | **8.4** | **7.3** |
```

---

### 4. RFP / Discovery Questions

If evaluating professional services (agency, contractor):

```markdown
## RFP Questions for [Vendor]

### Company Background
1. How long have you been in business?
2. How many similar projects have you completed?
3. What's your team composition?

### Service Delivery
1. Who will be on my project team?
2. What's your typical project timeline for [our scope]?
3. How do you manage scope and change requests?
4. What dependencies do you need from us?

### Methodology & Quality
1. What methodology or framework do you use?
2. How do you ensure quality?
3. What's your rework policy?
4. How do you handle risks / blockers?

### Support & Transition
1. How long is the engagement?
2. What handoff / knowledge transfer do you provide?
3. How long after launch is post-go-live support?
4. Who is the primary contact?

### References & Pricing
1. Can you provide 3 references for similar projects?
2. What's the estimated cost for [scope]?
3. Are there any other costs or contingencies?
```

---

### 5. Interview & Demo

Schedule with top 2–3 vendors:

**Demo Agenda** (60 min):
- Overview: What it does [10 min]
- Walk-through: How you'd use it for [your use case] [20 min]
- Q&A [15 min]
- Pricing & process [10 min]
- Next steps [5 min]

**Questions to Ask**:
- "Have you worked with companies like ours?"
- "How do you handle [key scenario]?"
- "What's the typical learning curve for our team?"
- "What support is included?"

---

### 6. Reference Calls

Before selecting, talk to 2–3 current customers:

**Questions**:
- Overall experience with the vendor/product?
- Any surprises (good or bad)?
- How long was implementation?
- Would you recommend them?
- What would you do differently?

---

### 7. Decision & Contract

```markdown
## Vendor Selection Recommendation

**Recommendation**: [Vendor Name]
**Decision date**: [Date]
**Decided by**: [Committee/PM]

**Rationale**:
- Scored highest on functionality and support
- Met all must-haves and most should-haves
- Positive references from similar companies
- Cost within budget

**Contract next steps**:
- [ ] Negotiate contract terms
- [ ] Insurance / NDA signed
- [ ] Kick-off meeting scheduled
- [ ] Success criteria defined
```

---

## Build vs. Buy Decision

If deciding whether to build a solution or buy/use existing:

| Factor | Build | Buy |
|--------|-------|-----|
| Timeline | Longer | Shorter |
| Customization | Unlimited | Limited |
| Cost (upfront) | Lower | Higher |
| Cost (long-term) | Maintenance | Licensing |
| Expertise | Requires | Not needed |
| Time to value | Longer | Immediate |

---

## Related Skills

- `project-proposals` — vendor selection is often part of proposal
- `risk-management` — vendor risk is a project risk
- `budget-management` — procurement is a budget line item
- `documentation-writing` — RFP is key documentation
