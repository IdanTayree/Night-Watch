# Changes

## v1.0.0 — Contract hardening, host portability, and clean profiling

- **Versioned brief & receipt contract:** Enforced structured JSON policy, per-phase task/gate/scope blocks, ordered commit/gate receipts, actual `--no-renames` path boundary checks, full-range `base_commit..HEAD` commit auditing, tamper-evident `CONTRACT_SHA256` pinning (`--contract-sha`), strict log heading validation, and explicit incomplete exit status (`0` complete, `1` invalid, `2` explicitly incomplete).
- **Read-only default profiler:** `scripts/profile.py` is read-only by default so profiling never dirties a repository before arming or verification; pass `--write` to save `.night-watch/profile.json`. Properly distinguishes root `unittest` and `pytest` suites instead of misidentifying `tests/` as a nested project.
- **Unified board discovery & commit conventions:** Shared board auto-discovery across `profile.py` and `precheck.py` (`TASKS.md`, `TODO.md`, `BACKLOG.md`, `ROADMAP.md`, and `docs/` equivalents), and commit subject checks that accept both task-ID-first (`T-1: ...`) and Conventional Commit prefixes (`feat: T-1 ...`).
- **Multi-host support:** Provider-neutral `SKILL.md` layout, capability fallbacks, and `agents/openai.yaml` metadata covering Claude Code, Codex, Cursor, Antigravity, and other `SKILL.md`-compatible agents (plus graceful fallbacks for chat-only hosts).

Validation used disposable repositories with zero external dependencies (`python3 -m unittest discover -s tests -v`: 33 tests passed, `git diff --check`: exit 0).
