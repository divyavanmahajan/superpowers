---
name: architectural-design
description: Use when designing a new system, service, or major component from scratch — before any implementation begins
---

# Architectural Design

## Overview

Design the structure of a system before writing code. Produces an architectural blueprint that defines components, boundaries, responsibilities, and interfaces.

**Core principle:** Structure follows purpose. Understand the forces acting on the system before choosing how to organise it.

**Hard gate:** Do NOT proceed to implementation until an architecture has been presented and the user has approved it.

**Announce at start:** "I'm using the architectural-design skill to define the system structure."

**Prerequisite:** If a feature idea has not yet been explored and a spec agreed, run `superpowers:brainstorming` first. This skill assumes you already know *what* you are building and focuses on *how* to structure it.

---

## The Process

### Step 1: Gather Architectural Drivers

Ask questions one at a time. Do not ask all at once.

**Functional scope:**
- What are the primary responsibilities of this system/component?
- What does it consume (inputs) and produce (outputs)?
- What are the main user-facing or API-facing operations?

**Quality attributes (pick the most relevant to ask about):**
- What are the performance requirements? (throughput, latency)
- What are the scalability expectations? (users, data volume, traffic growth)
- What are the reliability/availability requirements?
- How important is testability? (isolated unit tests, integration tests, contract tests)
- Are there security or compliance constraints?

**Constraints:**
- What technologies, languages, or frameworks are already chosen?
- What existing systems must this integrate with?
- What must NOT be changed?

Stop asking once you have enough to propose a structure. Do not over-interview.

---

### Step 2: Identify Boundaries

Before naming components, identify the boundaries of the system:

- **External actors** — who/what calls this system?
- **External dependencies** — what does this system call?
- **Data stores** — what does it own vs. read from others?
- **Deployment boundary** — is this one process, multiple services, a library?

Draw these as a context diagram in your mind before proceeding.

---

### Step 3: Choose an Architectural Style

Select the most appropriate style given the drivers. Explain your reasoning.

| Style | Best for |
|---|---|
| **Layered (N-tier)** | Standard CRUD apps, clear separation of presentation/logic/data |
| **Hexagonal (Ports & Adapters)** | High testability, multiple interfaces, swappable infrastructure |
| **Clean Architecture** | Domain-heavy systems, strict dependency inversion, long-lived codebases |
| **Event-driven** | Decoupled producers/consumers, async workflows, audit trails |
| **Modular monolith** | Team wants boundaries without distributed system complexity |
| **Microservices** | Independent deployability, independent scaling, separate teams |
| **Pipe and filter** | Data transformation pipelines, ETL, compilers |

If multiple styles apply, say so and explain the trade-off.

---

### Step 4: Define Components

For each major component:
- **Name** — clear, noun-based, says what it is
- **Responsibility** — one sentence, what it owns
- **Interface** — what operations it exposes (not implementation)
- **Dependencies** — what it depends on (by name, not by implementation)

Present components in dependency order (least dependent first).

---

### Step 5: Define Key Interfaces

For each boundary between components:
- What is the contract? (method signatures, message schema, REST resource)
- Who owns the contract? (producer or consumer)
- How is it versioned?

Do not design implementation. Design the interface.

---

### Step 6: Produce the Architecture Document

```
## Architecture: <system name>

### Architectural Style
<chosen style and rationale>

### Context Diagram
<dot/graphviz diagram showing system, external actors, and external dependencies>

### Components

#### <ComponentName>
- **Responsibility:** ...
- **Exposes:** ...
- **Depends on:** ...

### Key Interfaces
<table or description of cross-boundary contracts>

### Architectural Decisions
<list of significant choices made and why — candidates for ADRs>

### Open Questions
<anything still to be decided before implementation>
```

Use graphviz dot notation for diagrams.

---

### Step 7: Present and Get Approval

Present the architecture in sections. Ask for feedback. Iterate.

**Do not proceed to implementation until the user explicitly approves the architecture.**

After approval, offer:
- **`superpowers:writing-adrs`** — to record significant decisions made during design
- **`superpowers:writing-plans`** — to break the approved architecture into an implementation plan
- **`superpowers:using-git-worktrees`** — to set up an isolated workspace before implementation begins

---

## Anti-Patterns to Avoid

- **Jumping to components before understanding forces** — name the quality attributes and constraints first
- **Over-engineering** — do not propose microservices for a three-person side project
- **Under-engineering** — do not propose a single-file script for a system with five external integrations
- **Skipping the interfaces** — components without defined interfaces are just folders
- **Presenting implementation as architecture** — class names and method signatures are not architecture; components, responsibilities, and boundaries are
