---
name: architecture-refactoring
description: Use when existing code does not match the desired architecture, or after an architectural-review identifies structural issues to address
---

# Architecture Refactoring

## Overview

Move existing code toward a target architecture incrementally, without breaking functionality. Each step is small, safe, verifiable, and independently committable.

**Core principle:** Never break green. The system must work after every step, not just at the end.

**Hard gate:** Do NOT begin refactoring without a defined target architecture. If the target is unclear, run `superpowers:architectural-design` first.

**Announce at start:** "I'm using the architecture-refactoring skill to plan and execute structural improvements."

---

## The Process

### Step 1: Establish Baselines

Before changing anything:

1. **Run the full test suite.** Record the result. If tests are red, stop — fix them first. You cannot refactor safely from a broken baseline.
2. **Note current test coverage** for the areas being refactored (if measurable).
3. **Identify what has no tests.** Areas without tests must have characterisation tests written before they are touched.

```
Baseline established:
- Tests: <N passing, 0 failing>
- Coverage: <X%> (if measurable)
- Untested areas: <list>
```

---

### Step 2: Define Current and Target State

If an `superpowers:architectural-review` has already been run, use its findings. Otherwise, briefly document:

**Current state:**
- What architectural style (or lack of one) exists now
- The primary structural problems (dependency violations, layer leakage, coupling issues)
- Which areas are affected

**Target state:**
- The intended architectural style
- The key invariants that must hold when done (e.g. "domain layer has zero framework imports", "all database access goes through repository interfaces")
- What is explicitly out of scope for this refactoring

If current or target state is not clear, stop and clarify with the user before proceeding.

---

### Step 3: Write Characterisation Tests for Untested Code

For every area that will be modified and lacks tests:

1. Write tests that capture *current* behaviour, not desired behaviour
2. These tests may be ugly — that is fine. Their job is to detect regressions
3. Do not refactor yet — get tests green first

This is non-negotiable. Refactoring untested code without characterisation tests is rewriting, not refactoring.

---

### Step 4: Identify the Refactoring Sequence

Plan the order of changes to minimise risk:

**Principles for sequencing:**
- Work from the inside out (stabilise the core/domain layer before touching infrastructure)
- Introduce abstractions before removing concretions
- Never delete code before its replacement is proven to work
- Prefer many small steps to one large step

**Common safe sequences:**

| Goal | Sequence |
|---|---|
| Introduce a port/adapter | Extract interface → create adapter implementing interface → update callers to use interface → test → remove direct dependency |
| Fix layer violation | Extract domain logic to inner layer → create interface → wire through outer layer → test → delete leaked code |
| Break a God object | Identify responsibility clusters → extract each to a class → test each → update callers → test whole → remove from God object |
| Invert a dependency | Introduce interface in inner layer → implement in outer layer → inject into inner layer → test → remove direct instantiation |

---

### Step 5: Execute One Step at a Time

For each step:

1. **State what you are about to do** (one sentence)
2. **Make the change** — keep it as small as possible
3. **Run the full test suite** — if red, fix immediately before continuing
4. **Commit** with a message describing the structural change made

```
Step N: <what changed>
Tests: passing ✓
Committed: <hash>
```

Do not batch multiple steps into one commit. Small commits make it easy to revert a step if something goes wrong.

---

### Step 6: Verify Architectural Invariants

After completing all steps, verify the target invariants hold:

For each invariant defined in Step 2:
- State the invariant
- Show evidence it is satisfied (grep output, import analysis, test result)

```
Invariant: domain layer has zero framework imports
Evidence: grep -r 'express\|fastify\|@nestjs' src/domain/ → 0 matches ✓
```

Do not claim the refactoring is complete until all invariants are verified with evidence.

---

### Step 7: Update Documentation and Offer Follow-On

- Update any architecture diagrams or documents that described the old structure
- Offer `superpowers:writing-adrs` to record any significant decisions made during the refactoring
- Offer `superpowers:requesting-code-review` to verify the refactoring before merging

---

## Anti-Patterns to Avoid

- **Big bang refactoring** — rewriting the whole thing at once. Nobody can review it, nothing can be reverted cleanly, and it usually breaks something
- **Refactoring on a red baseline** — if tests were failing before you started, you can't tell what you broke
- **Touching untested code without characterisation tests** — you will break things silently
- **Renaming as refactoring** — renaming classes or moving files is not architectural improvement if the dependency structure doesn't change
- **Improving as you go** — do not fix unrelated issues mid-refactoring. Log them and address them in a separate pass
- **Committing untested steps** — every commit must be green. No "I'll fix the tests at the end"
