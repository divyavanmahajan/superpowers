---
name: writing-adrs
description: Use when making a significant architectural decision, evaluating competing technical approaches, or when a decision's rationale should be recorded for future reference
---

# Writing Architecture Decision Records (ADRs)

## Overview

An ADR captures a significant architectural decision: the context that forced it, the options considered, and the reasoning behind the choice. It is a record, not a proposal — write it when the decision has been made.

**Core principle:** Decisions without recorded rationale become mysteries. Future maintainers (including you) will re-debate settled questions without this record.

**Format:** MADR (Markdown Architecture Decision Records)

**Announce at start:** "I'm using the writing-adrs skill to document this decision."

---

## When to Write an ADR

Write an ADR when:
- Choosing between two or more technically viable approaches
- Adopting a new framework, library, database, or protocol
- Defining an architectural boundary or interface contract
- Deciding to NOT do something that seems obvious (reverse ADRs)
- Overriding a previous ADR

Do not write an ADR for:
- Implementation details that don't affect other components
- Decisions with only one viable option
- Purely stylistic choices (use a linter instead)

---

## The Process

### Step 1: Identify the Decision

Ask:
- What is the decision being made? (one sentence)
- What triggered it? (new requirement, discovered constraint, existing pain)
- Who is affected by it?
- Is this reversible or hard to undo?

---

### Step 2: Capture Context and Problem

Describe:
- The current situation
- The specific problem or need forcing a decision
- Any constraints (technical, organisational, timeline)
- What happens if no decision is made

Be specific. Vague context produces decisions that can't be evaluated later.

---

### Step 3: List Considered Options

List every option that was seriously considered. Include:
- The option being chosen
- Alternatives that were rejected
- The "do nothing" option (if applicable)

Minimum two options. If only one option exists, this probably isn't an ADR-worthy decision.

---

### Step 4: Evaluate Each Option

For each option, assess:

| Criterion | Questions to answer |
|---|---|
| **Fit** | Does it solve the stated problem? |
| **Pros** | What does it do well? |
| **Cons** | What does it do poorly or introduce? |
| **Risk** | What could go wrong? |
| **Reversibility** | How hard is it to undo? |

---

### Step 5: Write the ADR

Use this MADR template exactly:

```markdown
# <ADR number>: <Short imperative title — e.g. "Use PostgreSQL for persistent storage">

## Status

<Proposed | Accepted | Deprecated | Superseded by [ADR-NNN]>

## Date

<YYYY-MM-DD>

## Context and Problem Statement

<Describe the context and the specific problem or question being addressed.
What situation are we in? What forced this decision?>

## Decision Drivers

- <driver 1 — e.g. "Must support concurrent writes from multiple services">
- <driver 2>
- ...

## Considered Options

- <Option A>
- <Option B>
- <Option C>

## Decision Outcome

**Chosen option:** <Option X>

**Rationale:** <Why this option over the others. Reference decision drivers.>

### Consequences

**Positive:**
- <outcome>
- ...

**Negative:**
- <outcome — be honest about downsides>
- ...

**Neutral:**
- <outcome>
- ...

## Pros and Cons of the Options

### <Option A>

**Pros:**
- <pro>

**Cons:**
- <con>

### <Option B>

**Pros:**
- <pro>

**Cons:**
- <con>

## Links

- <Related ADR, issue, PR, or documentation>
```

---

### Step 6: Save the ADR

Default location: `docs/decisions/`

Filename format: `ADR-NNN-short-title.md`

To find the next number:
```bash
ls docs/decisions/ | grep -E '^ADR-[0-9]+' | sort | tail -1
```

If the directory does not exist, create it.

---

### Step 7: Link and Reference

- If this ADR supersedes a previous one, update the old ADR's status to `Superseded by ADR-NNN`
- If this decision was driven by or relates to a `superpowers:architectural-design` output, link to the design document
- If implementation work follows, reference this ADR in the implementation plan

---

## Anti-Patterns to Avoid

- **ADR as proposal** — write ADRs to record decisions, not to seek approval. Use `superpowers:brainstorming` or `superpowers:architectural-design` for the deliberation phase
- **Retroactive justification** — the cons section must be honest. An ADR with no downsides is a sales document, not a record
- **Missing "do nothing" option** — always consider it; sometimes it is the right choice
- **Vague problem statement** — if you can't state the problem in two sentences, you don't understand it yet. Clarify before writing
- **Over-documenting trivial choices** — ADRs for every library dependency create noise that buries the important decisions
