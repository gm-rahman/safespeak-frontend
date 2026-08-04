# SafeSpeak Frontend — session bootstrap

**Read `CODEBASE.txt` (repo root) at the start of every session before doing anything else.** It is the source of truth for what this codebase is, its architecture, conventions, routes, and known pressure points.

## Two standing rules

1. **Keep `CODEBASE.txt` current.** If you change the codebase in a way that makes anything in `CODEBASE.txt` wrong or incomplete (new route, new `src/lib` client, changed convention, a pressure point fixed or created, stack change), update `CODEBASE.txt` in the same task and bump its "Last verified" date.

2. **Usage-limit progress.** If the harness surfaces any usage / rate-limit warning (or the user says a limit is near), immediately stop work and write/refresh `PROGRESS.txt` with: date/time, what you were doing, exact current state (files touched, what compiles/passes), the next concrete steps to resume, and any pending blockers/decisions. On a fresh session, if `PROGRESS.txt` exists and is unfinished, read it first and resume from "next steps".
   - Honest limitation: there is no tool that reports the live 5-hour usage %, so this cannot auto-fire at exactly 90% — it is best-effort on any surfaced warning. See `CODEBASE.txt` §11.

## Working on SafeSpeak

For product/UX/premium-UI/design-system/motion/a11y work, use the **KHAN** agent (`.claude/agents/khan.md`) and follow its working protocol. Not for one-line fixes or plain bug triage.
