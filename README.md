# inkling-workforce

Zero-dependency **Local Agent Swarm & Antigravity MCP Plugin** powered by **Thinking Machines Lab's Inkling** (`inkling-2-mini`) running locally in LM Studio.

Built for a **Token-Efficient CEO → Local Workforce** architecture:
- **Cloud CEO (Google Antigravity):** High-level architecture, product direction, code review, high-velocity chat reporting, and verified GitHub releases.
- **Local Workforce (Inkling via LM Studio):** 24/7 **$0-token** autonomous implementation, eval generation, testing, debugging, and codebase scouting across any repository — protected by closed-loop macOS hardware thermal management.

---

## Key Features
- **10 Versioned Specialist Roles (`roles/*.md`):**
  - *Leadership:* `chief-of-staff`, `product-manager`
  - *Engineering & QA:* `implementer`, `eval-capture-engineer`, `backend-platform-engineer`, `pwa-frontend-engineer`, `test-writer`, `bug-fixer`, `researcher` (read-only), `qa-gatekeeper`
- **v0.6.1 — 24/7 Thermal-Only Continuous Mode (`src/agent.mjs`, `src/cli.mjs`):**
  - Zero artificial fixed breaks when the Mac is cool — pauses **ONLY** when macOS `NSProcessInfo.thermalState` reaches `serious` (`2/3`) or `critical` (`3/3`).
  - `nominal` (`0/3`): full continuous speed (`1.5s` micro-breather between steps); `fair` (`1/3`): gentle `8s` step breather; `serious`/`critical`: automatic live thermal cooldown loop polling every `60s` until cool (safety cap `15m`), then resuming immediately.
  - Enforces a **single-flight GPU lock** (`concurrency = 1`) across the machine.
- **Hard Governance Guardrails (`BIBLE.md` v2.1):**
  - Runtime blocks `git push`, `gh pr`, and remote Git mutations inside worker shells (`BLOCKED_REMOTE_PATTERNS`) — all worker output stays strictly local until verified.
- **v0.6.0 Sleep Immunity & Pre-Exception Auto-Verify (`src/cli.mjs`, `src/agent.mjs`):**
  - Spawns a lightweight `caffeinate -i -w <pid>` guard on macOS during active worker runs/loops (with clean teardown on `exit`/`SIGINT`/`SIGTERM`) so idle sleep never severs local LLM streams, while keeping live hardware thermal protection intact.
  - Before routing a transient gateway/stream timeout to `[!]` on a write job with `>= 4` steps and modified files (`git status --porcelain`), runs `.venv/bin/pytest -q` (if present) and completes the task `[x]` when green instead of discarding finished work.
- **v0.5 Fast-Start Engine (`src/agent.mjs`):** Pre-hydrates backticked target files into Step 1, reads 300-line windows, and runs an automatic `maxSteps - 4` pre-final test gate.
- **Benchmarked on Real Thinking-Model Workloads:** See [`ops/benchmarks/BASELINE_2026-11-26.md`](ops/benchmarks/BASELINE_2026-11-26.md), [`ops/benchmarks/OPTIMIZATION_LOG_2026-11-27.md`](ops/benchmarks/OPTIMIZATION_LOG_2026-11-27.md), and [`ops/benchmarks/OPTIMIZATION_LOG_2026-11-29.md`](ops/benchmarks/OPTIMIZATION_LOG_2026-11-29.md).

---

## Requirements
- **Node.js `>= 22.5`** (uses built-in `node:sqlite`, zero npm runtime dependencies)
- **LM Studio** (or OpenAI-compatible local server on `http://localhost:1235/v1`)

## 1. Link Globally into Antigravity

```bash
mkdir -p ~/.gemini/config/plugins
ln -s ~/Projects/inkling-workforce ~/.gemini/config/plugins/inkling-workforce
```

Exposes MCP tools (`inkling_list_models`, `inkling_list_roles`, `inkling_ask`, `inkling_start_job`, `inkling_run_task`, `inkling_job_status`, `inkling_list_jobs`, `inkling_cancel_job`) plus the `ceo-delegation` skill (`skills/ceo-delegation/SKILL.md`).

## 2. Standalone CLI & 24/7 Backlog Loop

```bash
# List roles, configured model aliases, or live macOS hardware thermal state
./src/cli.mjs roles
./src/cli.mjs models
./src/cli.mjs thermal

# Run or resume a single autonomous task against any target repository
./src/cli.mjs run "Summarize the database schema" --cwd ~/Projects/my-app --role researcher
./src/cli.mjs run --resume <job_id>

# Inspect running/completed jobs and exception queue
./src/cli.mjs status
./src/cli.mjs exceptions

# Run an unattended 24/7 backlog grinder (keep private backlogs in git-ignored ops/local/)
./src/cli.mjs loop ops/local/BACKLOG.md --cwd ~/Projects/my-app

# Generate a Local Build & GitHub Sign-Off Digest + live telemetry benchmark
./src/cli.mjs digest --cwd ~/Projects/my-app --hours 5
./src/cli.mjs benchmark
```

Example `BACKLOG.md` checklist with per-task role routing:

```markdown
- [ ] [role:researcher] Audit src/ for missing type annotations
- [ ] [role:implementer] Add input validation to task creation endpoint
- [ ] [role:test-writer] Add unit tests covering recurring schedule edge cases
- [ ] [role:qa-gatekeeper] Run full test suite and compile Local Build Summary
```
