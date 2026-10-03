# QA Safety Net — Tutorial

A layered QA system for your project: **the model proposes** (test plans, triage, prioritization), **deterministic tools decide** (your test runner, linter, and scanners), **humans gate** (merge and ticket close). Tests derive from spec artifacts (tickets, plans), never from the implementation.

> This suite ships as a template. Wire the placeholder commands to your stack first — see [Adapting to your stack](#adapting-to-your-stack) below.

## The 30-second version

- `/qa` — shows the menu, routes everything
- Standalone checks work anytime; the spec-first flow (plan → tests) is for ticket work

## Daily-driver recipes

### "I finished a ticket, is it safe to close?"

```
/qa gate PROJ-0205
```

Verdict is `go / no_go / unknown` with an evidence table. `unknown` is normal — it tells you exactly what's missing (usually your manual verification confirmation).

### "I want tests for this ticket" — two steps, on purpose

```
/qa plan knowledge/tickets/PROJ-0205.md
```

Produces `knowledge/artifacts/PROJ-0205-test-plan.md` — requirements extracted from the *ticket* (quote-backed), invariants, edge cases. **Review it, answer its open questions.** Then:

```
/qa tests knowledge/artifacts/PROJ-0205-test-plan.md
```

Spawns the generator + adversarial tester, runs everything, writes a test report. A failing test here often means a real bug — that's the point.

### "Where are we weakest?"

```
/qa coverage {backend-dir}/{package}/src/
```

Risk-ranked gap list, not a vanity percentage. Feed the top gaps back into `/qa plan`.

### "Tests fail sometimes"

```
/qa flaky
```

Proves flakiness with pass+fail evidence, classifies root cause (shared state, ports, timing…). Production races get flagged separately — those are bugs.

### "Anything scary before I push?"

```
/qa security
```

Runs the scanners (dependency audit, secret scan, panic/lint checks), then the triager buckets findings into blocker / investigate / false positive / defer.

### Whole thing for one ticket

```
/qa full PROJ-0205
```

plan → tests → coverage → security → gate, pausing at decision points. Resumable — it checks which artifacts already exist.

## Without Claude — plain terminal

The commands above just orchestrate your project's own tooling, so you can run the underlying checks directly whenever you want:

```bash
{test-command}                 # run the suite
{test-command} --retries 2     # or a repeat loop, to expose flakiness
{coverage-command}             # instrumented coverage (if installed)
{dependency-audit-command}     # dependency advisories
{secret-scan-command}          # secret scan
{lint-command}                 # panic/unwrap/lint checks in prod code
```

Wire these placeholders to your stack (see below). Everything works without the optional tools installed — you just get "SKIPPED" markers and approximate coverage instead of measured.

## Ad-hoc agent use (no command needed)

You can also just ask in any Claude Code session:

- *"Use qa-adversarial-tester on the request handlers"*
- *"Use qa-flaky-hunter on the ticket store tests"*
- *"Use qa-coverage-analyzer on {backend-dir}/{package}"*

## The pieces

| Layer | Assets |
|---|---|
| Commands | `/qa` (router), `/qa_test_plan`, `/qa_generate_tests`, `/qa_coverage`, `/qa_flaky`, `/qa_security_triage`, `/qa_release_check` |
| Agents | `qa-test-planner` (read-only), `qa-test-generator`, `qa-adversarial-tester`, `qa-coverage-analyzer`, `qa-flaky-hunter`, `qa-security-triager` (read-only), `qa-gatekeeper` |
| Tools | Your project's own deterministic tooling (test runner, linter, coverage, dependency audit, secret scan) invoked via the placeholder commands |
| Artifacts | Written to `knowledge/artifacts/`, then saved into the ticket folder (`knowledge/tickets/<ID>/`) as `test-plan`, `test-report`, `coverage-report`, `security-triage`, `qa-gate` |

## Adapting to your stack

The agents and commands reference placeholder commands. Replace them with your project's real ones (define them once in `CLAUDE.md`, then the agents pick them up):

| Placeholder | Example (Node) | Example (Python) | Example (Rust) |
|---|---|---|---|
| `{test-command}` | `npm test` | `pytest` | `cargo test` |
| `{lint-command}` | `npm run lint` | `ruff check` | `cargo clippy -- -D warnings` |
| `{format-check-command}` | `prettier --check .` | `ruff format --check` | `cargo fmt -- --check` |
| `{coverage-command}` | `vitest run --coverage` | `pytest --cov` | `cargo llvm-cov` |
| `{dependency-audit-command}` | `npm audit` | `pip-audit` | `cargo audit` |
| `{secret-scan-command}` | `gitleaks detect` | `gitleaks detect` | `gitleaks detect` |
| `{frontend-test-command}` | `npm test` | — | — |
| `{backend-dir}` / `{frontend-dir}` | your source roots | | |
| `{package}` | a package/module name | | |

## Rules of thumb

- **Never skip the plan step** — tests generated straight from code just confirm the code does what it does
- **`unknown` from the gate is an answer**, not a failure — it lists what evidence to produce
- **A found bug is the safety net working** — it gets reported prominently, never papered over
- Everything lands in `knowledge/artifacts/` and is saved into the ticket folder, so the paper trail builds itself
