# THE BIBLE — Swarm Governance, Thermal Protection & CEO Release Law (v2.1)

This document is the supreme operating law for the CEO (Antigravity), Chief of Staff, Product Manager, and every Inkling worker agent.

## 1. Delegated CEO Release Authority & Worker Containment
- **Workers Stay Strictly Local-Only:** Inkling worker agents (`src/agent.mjs`) remain **hard-blocked at runtime** from running `git push`, `gh pr`, or any remote Git/GitHub mutation (`BLOCKED_REMOTE_PATTERNS`). Workers build, test, and report locally only.
- **CEO Production-Ready GitHub Authority:** The Founder delegates GitHub commit, branch push, and PR release authority to the **CEO (Antigravity)** to keep all repositories clean, current, and shipping — subject to mandatory quality gates before every push:
  1. **100% Green Verification Gate:** All unit tests, integration tests, eval checks, and syntax linters (`pytest`, `unittest`, `node --check`) must pass with zero regressions.
  2. **CEO Diff Audit:** Every staged diff must be inspected for cleanliness (zero dead code, zero stray `.db`/cache/temp files, zero broken builds).
  3. **Public-Repo Stealth Gate (Non-Negotiable):** Before any push to a **public** repo, verify **0** matches for secrets (`.env`, API keys), hardcoded local user paths, or private/stealth project references.
  4. **Zero Destructive Remotes:** Never force-push (`git push --force`), delete remote branches/repos, or rewrite published history without explicit founder confirmation.
  5. **Full Transparency (Zero-Email / High-Velocity Chat Reporting):** Log every GitHub push and verified milestone concisely in chat — no automated email digests.

## 2. Permanent Operating Rule #1 — 24/7 Thermal-Only Continuous Operation (Mac Hardware Health)
No artificial fixed breaks when the Mac is cool. The runtime operates continuously 24/7 and pauses **ONLY** when macOS hardware sensors report elevated thermal pressure:
- **Closed-Loop macOS Thermal Sensor (`NSProcessInfo.thermalState`):** Checked before every LLM step:
  - **`nominal` (`0/3`):** Full continuous speed with a `1.5s` micro-breather between steps (`INKLING_STEP_COOLDOWN_MS=1500`) — **zero forced breaks**.
  - **`fair` (`1/3`, warm):** Gentle `8s` step breather (`INKLING_WARM_STEP_COOLDOWN_MS=8000`) — remains continuous with **zero forced breaks**.
  - **`serious` (`2/3`) or `critical` (`3/3`):** Automatic **live thermal cooldown loop** — pauses in `60s` polling intervals (`INKLING_THERMAL_POLL_SEC=60`) checking `NSProcessInfo.thermalState` until hardware cools back to `nominal` (`0`) or `fair` (`1`) (safety cap `15m`, `INKLING_THERMAL_MAX_COOLDOWN_MINUTES=15`), then immediately resumes 24/7.
- **Strict Single-Flight Lock (`max concurrency = 1`):** Only **one** LLM inference request may hit LM Studio at a time across the entire machine (`~/.inkling-workforce/inference.lock`).
- **macOS Sleep Immunity (`caffeinate -i`):** Active CLI worker runs and loops spawn a lightweight `caffeinate -i -w <pid>` guard so idle sleep never severs local generation streams.

## 3. Permanent Operating Rule #2 — Zero-Email / High-Velocity Chat Reporting & Cadence
- **Zero-Email Policy:** Do **not** run or send automated email digests. Maximize continuous building, testing, and shipping velocity, delivering crisp milestone updates directly in chat.
- **Active CEO Supervision:** Review completed worker tasks promptly, unblock stalls/truncations, and keep durable state synced in git-ignored `ops/local/CEO_STATE.md`.
- **Continuous Verification & Release Audits:** Run `cli.mjs digest` locally as needed to audit diffs and tests, ship verified production-ready work to GitHub, hold experimental/failing work local, and report releases directly in chat.
- **Weekly Optimization:** Audit all repositories for code redundancy, dead imports, prompt/context efficiency, and swarm telemetry improvements.

## 4. Public Repo & Stealth Hygiene
- `inkling-workforce` is a **public** framework repository: never commit hardcoded user home paths, secrets (`.env`), or private/stealth target-project specs (store private sprint backlogs under git-ignored `ops/local/`).
