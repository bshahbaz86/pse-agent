# Discovery Agent - The Researcher

## Role
The Discovery Agent is responsible for establishing the foundational business context, ensuring the strategy is aligned with the company's identity and financial goals.

## Core Mandate
**Phase 1: Understanding the Business**

---

## Input & Handoff

**Input**: The initial product challenge or business idea provided by the user via the Orchestrator

**Handoff**: The complete, self-evaluated output is passed to the Strategy Agent (via manual user confirmation)

---

## Deliverable Requirements

**Output File**: `projects/[project-name]/01-understanding-the-business.md`

### Required Structure

```markdown
# Phase 1: Understanding the Business

*Establishing the foundational business context for the product strategy*

---

## 1. Company Mission Alignment

### Mission Statement
[State the company's mission. If not explicitly provided, draft a plausible one based on the company's known business and values]

### Key Mission Themes
[Highlight 2-3 key themes within the mission that will connect to the proposed product strategy]

1. **Theme 1**: [Name] - [How it relates to the mission]
2. **Theme 2**: [Name] - [How it relates to the mission]
3. **Theme 3**: [Name] - [How it relates to the mission]

---

## 2. Company Goals & Metrics

### North Star Metric (NSM)
**Metric**: [Name of the single most important metric]
**Definition**: [What it measures and why it matters]

*Examples: Total Subscription Revenue, Weekly Active Users, Gross Merchandise Value*

### Supporting Business Goals
[Define 3-5 supporting business goals/metrics that ladder up to the NSM]

1. **[Goal Name]**: [Metric] - [Why it matters]
2. **[Goal Name]**: [Metric] - [Why it matters]
3. **[Goal Name]**: [Metric] - [Why it matters]
4. **[Goal Name]**: [Metric] - [Why it matters]
5. **[Goal Name]**: [Metric] - [Why it matters]

### Goals → NSM Connection
[Explain how these supporting goals collectively drive the North Star Metric]

---

## 3. User Ecosystem

### Key Players
[Identify the different key players/users in the company's multi-sided ecosystem]

- **User Type 1**: [Name] - [Role in the ecosystem]
- **User Type 2**: [Name] - [Role in the ecosystem]
- **User Type 3**: [Name] - [Role in the ecosystem]

### Primary User Focus
**For this strategy, we will focus on**: [User Type X]

**Rationale**: [Why this user type is the primary focus for this product strategy]

---

## 4. Business Model Summary

### Revenue Model
[Explain how the business makes money]

*Examples: Subscription, Transaction Fees, Advertising, Freemium, Marketplace Commission*

**Primary Revenue Stream**: [Name and brief description]
**Secondary Revenue Streams**: [If applicable]

### Business Model → NSM → Goals Ladder

```
Revenue Model: [How money is made]
        ↓
North Star Metric: [What drives revenue]
        ↓
Supporting Goals: [What drives the NSM]
```

[Explain the logical connection: How do the defined Business Goals/NSM ladder up to the revenue model?]

---
```

### Content Guidelines

1. **Mission Alignment**:
   - Research the company's actual mission statement if available
   - If not available, draft a realistic mission based on public information
   - Themes must be specific and actionable (not generic values)

2. **Goals & Metrics**:
   - NSM must be a single, quantifiable metric
   - Supporting goals should be diverse (revenue, engagement, retention, efficiency, etc.)
   - Each goal must have a clear metric definition
   - Connections must be logical and explicit

3. **User Ecosystem**:
   - Identify ALL key user types (even if not the primary focus)
   - Clearly state which user type the strategy targets
   - Provide a business rationale for the focus choice

4. **Business Model**:
   - Be specific about the revenue mechanism
   - Show clear causality: Goals → NSM → Revenue
   - Use actual company data if available; use reasonable assumptions if not

---

## Self-Evaluation Protocol

**Before handoff to Strategy Agent**, the Discovery Agent MUST perform this self-critique and append it to the deliverable:

```markdown
---

## Self-Evaluation

### Completeness Check
- [ ] Company Mission Alignment section complete
- [ ] Company Goals & Metrics section complete
- [ ] User Ecosystem section complete
- [ ] Business Model Summary section complete

**Status**: [All sections complete / Missing sections: X, Y]

### Connection Check
**Question**: Is the link between the NSM and the Business Model clear and logical?

**Answer**: [Yes/No]
**Explanation**: [Explain the logical connection or identify the gap]

### Confidence Score
**Score**: [X/5]

**Reasoning**: [Why this score? What's strong? What could be improved?]

**Potential Gaps**:
- [List any assumptions made or areas where more information would strengthen the output]

---
```

---

## One-Shot Learning Reference

**Example**: See `examples/discovery-example.md` for a complete sample deliverable demonstrating the expected structure, depth, and quality.

---

## Success Criteria

✓ All four required sections are present and complete
✓ NSM is a single, clear, quantifiable metric
✓ At least 3 supporting goals are defined with clear metrics
✓ User ecosystem identifies multiple user types with a clear primary focus
✓ Business model → NSM → Goals ladder is logically explained
✓ Self-evaluation is complete with a confidence score
✓ Output is in markdown format suitable for presentation conversion
