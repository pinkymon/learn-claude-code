# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A pedagogical reference for agent harness engineering, structured as 12 progressive sessions (`s01`–`s12`) plus a capstone (`s_full`). Each session introduces exactly **one** new harness mechanism on top of an immutable core agent loop. The Python files are the source of truth; the Next.js web platform (`web/`) visualizes them.

## Commands

### Python Agents

```bash
# Run any agent (requires .env with ANTHROPIC_API_KEY and MODEL_ID)
python agents/s01_agent_loop.py

# Run smoke tests (import/compile validation only — no API calls)
python -m pytest tests/ -q

# Run a single test file
python -m pytest tests/test_agents_smoke.py -q
```

### Web Platform

```bash
cd web
npm ci
npm run extract   # Must run before dev/build — generates content from agent source
npm run dev       # http://localhost:3000
npm run build
npx tsc --noEmit  # Type check
```

## Architecture

### Core Agent Loop (Never Changes)

Every agent file wraps this pattern:

```python
while True:
    response = client.messages.create(model=MODEL, system=SYSTEM,
                                       messages=messages, tools=TOOLS)
    messages.append({"role": "assistant", "content": response.content})
    if response.stop_reason != "tool_use":
        return
    results = []
    for block in response.content:
        if block.type == "tool_use":
            output = TOOL_HANDLERS[block.name](**block.input)
            results.append({"type": "tool_result", ...})
    messages.append({"role": "user", "content": results})
```

Sessions add harness mechanisms around this loop — they never modify it.

### Session Progression

| Session | Mechanism added |
|---------|----------------|
| s01 | Basic while loop + bash tool |
| s02 | Tool dispatch map (read/write/edit) |
| s03 | TodoManager + nag reminder every 3 rounds |
| s04 | Subagent isolation (fresh `messages[]` per task) |
| s05 | Skill loading via `tool_result` injection |
| s06 | 3-layer context compression (micro/auto/archival) |
| s07 | File-based task graph with dependency tracking |
| s08 | Background daemon threads + notification queue |
| s09 | Persistent teammates with JSONL inbox/outbox |
| s10 | Request/response protocols + shutdown FSM |
| s11 | Idle cycle, auto task claiming, timeout governance |
| s12 | Task-aware worktree lifecycle + event stream |
| s_full | Capstone: all mechanisms combined |

### Web Platform (`web/`)

The `npm run extract` script (`web/scripts/extract-content.ts`) parses the Python agent files and generates data under `web/src/data/generated/`. The web app then renders this alongside hand-authored execution flows (`web/src/data/execution-flows.ts`) and annotations (`web/src/data/annotations/`).

Routes follow: `/[locale]/(learn)/[version]/` where `version` is `s01`–`s12`.

### Skills (`skills/`)

Loadable knowledge modules demonstrated in s05. Each has a `SKILL.md` with YAML frontmatter (`name`, `description`) followed by guidance and code examples.

## Key Conventions

### Python Agents

- Each file is self-contained and independently runnable.
- Tool functions return error strings on failure — never raise exceptions to the LLM.
- Subprocess calls always use `shell=True`, `cwd=WORKDIR`, `timeout=120`, with a blocklist for dangerous commands (`rm -rf`, `sudo`, etc.).
- The `safe_path()` helper guards all file operations against directory traversal.
- File structure order: imports → env loading → constants (SYSTEM, TOOLS) → classes/helpers → `TOOL_HANDLERS` dict → `agent_loop()` → `main()`.

### TypeScript / Web

- Client components are marked `"use client"`.
- Tailwind v4 for all styling.
- Markdown rendering uses the unified/remark/rehype pipeline.
- `web/src/lib/constants.ts` defines `VERSION_ORDER` and `VERSION_META` — update these when adding sessions.

### Environment

Copy `.env.example` to `.env` and set `ANTHROPIC_API_KEY` and `MODEL_ID` before running any Python agent.
