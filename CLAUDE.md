# Superpowers — Claude Code Guide

This repo is a **skills library** for AI coding agents. Skills are structured prompts that teach agents how to work, not just what to do. They are loaded automatically by Claude Code (and other supported platforms) and triggered based on context.

## Skills

Skills live in `skills/<name>/SKILL.md`. Each skill has a YAML frontmatter `description` that controls when it triggers.

### using-superpowers
**Triggers:** At the start of any conversation.

Establishes the skill discovery and priority system. Requires invoking skills via the Skill tool before ANY response — including clarifying questions. If there is even a 1% chance a skill applies, it must be invoked. User instructions always take precedence over skill instructions.

---

### brainstorming
**Triggers:** Before any creative work — new features, components, behavior changes, or modifications.

Turns ideas into fully formed designs through collaborative Socratic dialogue. Asks one question at a time to understand intent and constraints, then presents design options for approval. **Hard gate:** no implementation may begin until the user has approved a design, regardless of perceived simplicity.

---

### writing-plans
**Triggers:** When you have a spec or requirements for a multi-step task, before touching code.

Creates comprehensive, bite-sized implementation plans with exact file paths, complete code snippets, testing steps, and verification commands. Assumes the implementer has zero codebase context. Applies DRY, YAGNI, and TDD principles. Plans are saved to `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`.

---

### subagent-driven-development
**Triggers:** When executing an implementation plan with independent tasks in the current session.

Executes each plan task by dispatching a fresh subagent, then runs a two-stage review: (1) spec compliance review, then (2) code quality review. Fresh subagent per task + two-stage review = high quality, fast iteration.

---

### executing-plans
**Triggers:** When you have a written plan to execute in a separate session with human review checkpoints.

Loads the plan, reviews it critically, executes all tasks sequentially, and reports on completion. Intended for platforms without subagent support; prefers `subagent-driven-development` when subagents are available.

---

### test-driven-development
**Triggers:** When implementing any feature or bugfix, before writing implementation code.

Enforces the RED-GREEN-REFACTOR cycle: write a failing test → confirm it fails → write the minimal code to pass → confirm it passes → refactor. Violating the letter of the rules violates the spirit of the rules.

---

### systematic-debugging
**Triggers:** When encountering any bug, test failure, or unexpected behavior, before proposing fixes.

Requires finding the root cause before attempting any fix. Symptom fixes are failure. Uses supporting techniques including root-cause tracing, defense-in-depth validation, and condition-based waiting for async scenarios.

---

### verification-before-completion
**Triggers:** Before claiming work is complete, fixed, or passing — before committing or creating PRs.

Requires running verification commands and confirming their output before making any success claim. Evidence before assertions, always. Claiming completion without verification is dishonesty, not efficiency.

---

### using-git-worktrees
**Triggers:** When starting feature work that needs isolation, or before executing implementation plans.

Creates isolated git worktrees so multiple branches can be worked on simultaneously without interference. Follows a priority-based directory selection process and includes safety verification before use.

---

### finishing-a-development-branch
**Triggers:** When implementation is complete and all tests pass, to integrate the work.

Verifies tests pass, then presents four options: merge locally, create a PR, keep the branch as-is, or discard it. Handles the chosen workflow and cleans up the worktree afterward.

---

### requesting-code-review
**Triggers:** After completing tasks, implementing major features, or before merging.

Dispatches the `superpowers:code-reviewer` subagent to review work before it cascades into further development. Required after each task in subagent-driven development, and before merging to main.

---

### receiving-code-review
**Triggers:** When receiving code review feedback, especially if it seems unclear or questionable.

Requires technical rigor: read all feedback, restate requirements in your own words, verify correctness before implementing. No performative agreement, no blind implementation. Ask clarifying questions before assuming.

---

### dispatching-parallel-agents
**Triggers:** When facing 2 or more independent tasks with no shared state or sequential dependencies.

Dispatches one agent per independent problem domain and lets them run concurrently. Avoids serial investigation when problems are unrelated (e.g., failures in different subsystems or test files).

---

### writing-skills
**Triggers:** When creating new skills, editing existing skills, or verifying skills work before deployment.

Applies TDD to process documentation: write test cases (pressure scenarios with subagents), watch them fail (baseline), write the skill, watch tests pass (agents comply), then refactor to close loopholes. Personal skills live in `~/.claude/skills/` for Claude Code.

---

## Agents

Reusable subagent prompt templates live in `agents/`.

- **`code-reviewer.md`** — A code review agent dispatched by `requesting-code-review`. Performs independent review of changed code for spec compliance and code quality.

## Hooks

- **`hooks/session-start`** — Runs at the start of each Claude Code session to set up the environment.

## Supported Platforms

| Platform | Config |
|---|---|
| Claude Code | `.claude-plugin/plugin.json` |
| Cursor | `.cursor-plugin/plugin.json` |
| Codex | `.codex/INSTALL.md` |
| OpenCode | `.opencode/` |
| Gemini CLI | `gemini-extension.json` |

## Core Principles

- **Test first** — Write tests before implementation code, always.
- **Root cause first** — Find the cause before applying any fix.
- **Evidence before claims** — Verify before declaring success.
- **Design before code** — Get approval on a design before touching implementation.
- **YAGNI ruthlessly** — Don't build what isn't needed right now.
- **DRY** — Don't repeat yourself.
- **Skills are mandatory** — If a skill applies, it must be invoked. This is not optional.
