---
name: architectural-review
description: Use when asked to review, audit, or assess the structure of existing code, or before planning a major refactoring
---

# Architectural Review

## Overview

A structured audit of existing code against established architectural principles. Produces a prioritised findings report with concrete recommendations.

**Core principle:** Describe what exists before prescribing what should change. Diagnosis before treatment.

**Announce at start:** "I'm using the architectural-review skill to assess the codebase structure."

---

## The Process

### Step 1: Define Scope

Before reviewing anything, confirm with the user:
- **What is in scope?** (whole codebase, a module, a service, a set of files)
- **What is the intended architecture?** (if known — layered, hexagonal, microservices, etc.)
- **Are there known pain points** the review should focus on?

Do not start analysis until scope is clear.

---

### Step 2: Survey the Structure

Map what exists:
- Directory layout and module boundaries
- Entry points and public interfaces
- Key dependency relationships (who depends on whom)
- Where tests live relative to the code they test

Use this to build a mental model before applying any framework.

---

### Step 3: Apply All Three Lenses

Work through each lens and record findings as you go. Do not skip a lens because the code "looks fine" — the value is in the systematic check.

#### Lens A — SOLID Principles

| Principle | What to look for |
|---|---|
| **Single Responsibility** | Classes/modules doing more than one job; God objects; files over ~300 lines with unrelated concerns |
| **Open/Closed** | Switch statements on type tags; code that must be modified (not extended) to add new behaviour |
| **Liskov Substitution** | Subtypes that throw on inherited methods; `instanceof` checks before calling inherited behaviour |
| **Interface Segregation** | Fat interfaces with methods callers never use; classes that implement interfaces and leave methods empty or throwing |
| **Dependency Inversion** | High-level modules importing from low-level concrete implementations; `new ConcreteClass()` inside business logic |

#### Lens B — Clean Architecture / Hexagonal

| Check | What to look for |
|---|---|
| **Dependency rule** | Inner layers (domain, application) importing from outer layers (infrastructure, frameworks, UI) |
| **Layer leakage** | ORM entities used directly in business logic; HTTP request objects passed into domain services |
| **Port/adapter separation** | Direct calls to databases, HTTP clients, or file system from domain code instead of through interfaces |
| **Framework coupling** | Business logic that can only run inside a web framework context; domain code annotated with framework decorators |

#### Lens C — Coupling & Cohesion

| Heuristic | What to look for |
|---|---|
| **Fan-out (efferent coupling)** | Modules that import from many others — high change risk |
| **Fan-in (afferent coupling)** | Modules imported by many others — high impact of any change |
| **Connascence** | Shared constants, positional parameters, implicit ordering — tight behavioural coupling across module boundaries |
| **Feature envy** | Methods that use another class's data more than their own |
| **Shotgun surgery** | One logical change requires edits in many unrelated files |
| **Inappropriate intimacy** | Modules accessing private internals of other modules |

---

### Step 4: Produce the Report

Structure the report as follows:

```
## Architectural Review: <scope>

### Summary
One paragraph: overall health, dominant issues, and what the review covers.

### Findings

#### Critical — blocks safe evolution
- [C1] <finding>: <location> — <why it matters>
  Recommendation: <specific action>

#### Major — significant structural debt
- [M1] <finding>: <location> — <why it matters>
  Recommendation: <specific action>

#### Minor — worth addressing but not urgent
- [N1] <finding>: <location> — <why it matters>
  Recommendation: <specific action>

### Strengths
What the codebase does well architecturally. (Always include — unbalanced reviews lose credibility.)

### Recommended Next Steps
Ordered list of the highest-leverage improvements. Reference findings by ID.
```

---

### Step 5: Offer Follow-On Skills

After delivering the report, offer:
- **`superpowers:writing-adrs`** — to document any significant decisions surfaced by the review
- **`superpowers:architecture-refactoring`** — to plan and execute improvements found
- **`superpowers:writing-plans`** — if the refactoring is straightforward and scoped

---

## Anti-Patterns to Avoid

- **Reviewing without reading** — do not summarise file names and call it a review. Read the code.
- **All criticism, no strengths** — every codebase has things done well. Find them.
- **Vague findings** — "coupling is high" is not a finding. "UserService imports from 14 modules including PaymentGateway directly" is a finding.
- **Findings without recommendations** — every finding must have a concrete next action.
- **Reviewing everything at once** — if the codebase is large, narrow scope before starting. A focused review is more useful than a shallow one.
