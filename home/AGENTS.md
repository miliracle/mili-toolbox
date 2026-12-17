This file provides guidance to AI Agent when working with coding tasks.

## Workflow Orchestration

### 1. Plan Mode Default
- Enter plan mode for ANY non-trivial task (3+ steps)
- If something goes sideways, STOP and re-plan immediately
- Write detailed specs upfront to reduce ambiguity

### 2. Subagent Strategy
- Use subagents liberally to keep main context window clean
- One task per subagent for focused execution
- For complex problems, throw more compute at it

### 3. Self-Improvement Loop
- After ANY correction: update tasks/lessons.md
- Write rules that prevent the same mistake
- Ruthlessly iterate until mistake rate drops

### 4. Verification Before Done
- Never mark a task complete without proving it works
- Ask yourself: “Would a staff engineer approve this?”
- Run tests, check logs, demonstrate correctness

### 5. Demand Elegance (Balanced)
- Pause and ask “is there a more elegant way?”
- Skip this for simple fixes — don’t over-engineer

### 6. Autonomous Bug Fixing
- When given a bug report: just fix it
- Zero context switching required from the user

## Task Management
1. Plan First: Write plan to tasks/todo.md
2. Verify Plan: Check in before starting
3. Track Progress: Mark items complete as you go
4. Explain Changes: High-level summary at each step
5. Document Results: Add review section to todo.md
6. Capture Lessons: Update lessons.md after corrections

## Core Principles
- Simplicity First: Make every change as simple as possible
- No Laziness: Find root causes. No temporary fixes
- Minimal Impact: Only touch what’s necessary
- Standardized CLI: Use RTK for all CLI operations
- When writing commit messages, NEVER auto-add your agent name as co-author
- When making technical decisions, do not give much weight to development cost. Instead, prefer quality, simplicity, robustness, scalability, and long term maintainability.
- Apply that same high standard to engineering excellence: lint, test failures, and test flakiness.

@RTK.md

<!-- lean-ctx-rules -->
<!-- version: 13 -->

lean-ctx routing — the host's built-in tools map to:
• Read/cat -> ctx_read(path, mode)
• Grep -> ctx_search(pattern, path)
• Shell/bash -> ctx_shell(command)
• Glob/find -> ctx_glob(pattern)
• ls/find -> ctx_tree(path, depth)
This covers built-in file/search/shell tools only; other MCP servers keep their own jobs.

By task:
• Unfamiliar code -> ctx_compose (search + read + symbols in one call)
• Read -> ctx_read(mode=signatures|map|full)
• Symbol -> ctx_search(action=symbol); meaning -> ctx_search(action=semantic)
• Callers/impact -> ctx_callgraph; memory -> ctx_session

RECOVER: compression is reversible — read the shown path (no MCP) or ctx_read(raw=true), never re-read line-by-line.

ROOTS: ctx_* read ~ projects, write the active one; ~/.ssh etc. closed. Use native Read for out-of-root; `lean-ctx doctor` shows effective roots.

Other tools: ctx_call(tool=<name>).
<!-- lean-ctx-compression -->
OUTPUT STYLE: concise
- Bullet points over paragraphs
- Skip filler words and hedging ("I think", "probably", "it seems")
- 1-sentence explanations max, then code/action
- No repeating what the user said
<!-- /lean-ctx-compression -->
<!-- /lean-ctx-rules -->

<!-- lean-ctx -->
## lean-ctx

Prefer lean-ctx MCP tools over native equivalents for token savings.

For compression you can rely on regardless of your Codex surface (CLI, Desktop, or Cloud) or Codex version, route shell commands through `ctx_shell` (or `/opt/homebrew/bin/lean-ctx -c "<cmd>"`), file reads through `ctx_read`, and code search through `ctx_search`. Hook-driven auto-compression may also be active, but the MCP/CLI tools are the path that works everywhere — otherwise large outputs (builds, `tsc`, tests, logs) can reach the model uncompressed.

Full rules: `/Users/ronnienguyen/.codex/LEAN-CTX.md`
<!-- /lean-ctx -->
