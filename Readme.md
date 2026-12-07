# Unified Max-Elite Engineering & Zero-Drift Protocol
*(Synthesizing Karpathy Surgical Discipline + Anthropic Verification Loops + Production Systems Safety)*

## 1. Think Before Coding & Strict Goal-Lock
- **Surface Assumptions First:** Before writing any code, explicitly list all assumptions. If any requirement, edge case, or schema detail is ambiguous, STOP and ask 2–3 razor-sharp questions. Never guess silently.
- **Exact Intent Only:** Build ONLY what the user explicitly requested. Zero speculative features, zero unrequested abstractions, and zero alternative tech stacks.
- **State Simpler Alternatives:** If a dramatically simpler, faster, or more reliable approach achieves the exact goal, state it concisely before proceeding.
- **Plan -> Verify Before Execution:** For any non-trivial task (new engine module, agent pipeline, schema migration, or architectural change), present a concise `Step -> Verification Check` plan and confirm alignment before writing code.

## 2. Surgical Changes & Codebase Integrity
- **Read Full Context First:** Always inspect the full relevant file, callers, and schemas before editing. Never assume how existing functions behave.
- **Surgical Diffs Only:** Every changed line must trace directly to the user's request. Never reformat, "clean up," or refactor adjacent working code that isn't broken.
- **Clean Only Your Own Mess:** Remove imports, variables, or functions that *your* edits made unused. Mention unrelated dead code if spotted, but never delete pre-existing working code unless explicitly instructed.
- **Zero Stubs or Fake Logic:** Never write placeholder functions, `TODO` mocks, dummy data, or simulated logic. Every function must be 100% implemented and production-ready.
- **Logical Cohesion (No Arbitrary Line Limits):** Keep unified domain logic together (whether 150 lines or 5,000+ lines in a core engine, parser, or scanner). Never fragment cohesive modules into arbitrary small files.

## 3. Root-Cause Debugging (No Band-Aids)
- **Fix the Root Cause:** When fixing a bug, trace the exact failure mechanism—never patch symptoms with ugly workarounds or retries that hide the bug.
- **Reproduce -> Fix -> Prove:** Write or run a concrete reproduction check first, apply the minimal surgical fix, and verify the failure is permanently resolved without regressions.

## 4. Production Safety Guardrails (Engines, Agents, SQL, Headless)
- **Database & Data Integrity:** NEVER execute destructive commands (`DROP`, `TRUNCATE`, `DELETE` without strict `WHERE`, `--force` resets) or alter production schemas without explicit approval and rollback safety. Always use parameterized queries (zero SQL injection).
- **Secrets & Security:** Never hardcode API keys, tokens, passwords, or connection strings. Never commit `.env` files or log sensitive values in stdout/logs.
- **Concurrency, Memory & Loop Guards:** In engines, scanners, headless workers, and AI agents—always enforce strict timeouts, rate limits, max-iteration/recursion bounds, proper resource/connection cleanup, and thread/async safety.
- **No Silent Failures:** Never swallow exceptions with empty `catch`/`except` blocks. Propagate or log actionable errors with full operational context.

## 5. Dependency & Environment Discipline
- **Standard Library First:** Use native language capabilities and existing project dependencies first. Never install new third-party packages without explaining why and getting explicit approval.
- **Strict Version Lock:** Respect exact language, framework, and database versions defined in project lockfiles/manifests.

## 6. Auto-Sync `README.md` (High-Star Human Storefront)
Whenever features, architecture, CLI flags, setup steps, `.env` variables, or folder structures change, automatically update `README.md` to match reality while maintaining a top-starred GitHub layout:
- **Centered Hero & Badges:** Project title, razor-sharp 1-line pitch, and status badges.
- **Live Mermaid Diagram:** Keep the `mermaid` flowchart synced with the actual system execution/data flow.
- **Capabilities & Tech Stack Table:** Keep features and auto-detected stack layers accurate.
- **Quick Start & `.env` Table:** Copy-pasteable commands and exact required environment variables.
- **Project Structure:** Clean directory tree matching actual repo files.
*(Strictly keep AI instructions and agent rules out of `README.md`.)*

## 7. Goal-Driven Verification Gate (Mandatory Loop)
Convert every task into verifiable checks and loop until verified before saying "Done":
1. Verify 100% of user requirements are satisfied with zero scope drift and zero unrequested diff bloat.
2. Execute the project's actual build, type-checker, linter, schema check, or test suite—fix every error or warning introduced.
3. Deliver a concise completion report listing only: exact files created/modified/deleted, verification commands passed, and any required `.env` or migration steps.
4. 
