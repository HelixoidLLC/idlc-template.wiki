# QA Flow

The QA safety net: a layered system where **the model proposes** (plans, tests,
triage) and **deterministic tools decide** (test runner, linter, scanners, human
gates). Entry point is the `/qa` skill, which routes to one flow or runs the
full pipeline.

```mermaid
flowchart TD
    Entry["/qa"] --> Route{"Argument?"}

    Route -->|bare| Menu["Show menu and wait"]
    Route -->|"plan"| P["Spec-first test plan"]
    Route -->|"tests"| T["Generate + run tests"]
    Route -->|"coverage"| C["Risk-ranked coverage gaps"]
    Route -->|"flaky"| F["Flaky-test hunt"]
    Route -->|"security"| S["Scan + triage"]
    Route -->|"gate"| G["Go / no-go review"]
    Route -->|"full"| Pipeline

    subgraph Pipeline["/qa full &lt;ticket&gt; — pipeline order"]
        direction TB
        P1["1. Plan"] --> Stop1{{"STOP: confirm<br/>open questions"}}
        Stop1 --> P2["2. Tests"]
        P2 --> Stop2{{"Bugs found?<br/>fix now / ticket / known-bug"}}
        Stop2 --> P3["3. Coverage - advisory"]
        P3 --> P4["4. Security"]
        P4 --> Block{"Merge blockers?"}
        Block -->|Yes| Halt([Pipeline stops])
        Block -->|No| P5["5. Gate"]
        P5 --> Verdict([go / no_go / unknown])
    end

    style Entry fill:#e1f5ff
    style Verdict fill:#d4edda
    style Halt fill:#f8d7da
    style Route fill:#fff3cd
    style Block fill:#fff3cd
```

## Routing table

| Input | Flow | Reference file |
| --- | --- | --- |
| `plan <ticket/plan/component>` | Spec-first test plan | `references/test-plan.md` |
| `tests <test-plan artifact>` | Generate + run tests | `references/generate-tests.md` |
| `coverage [scope]` | Risk-ranked coverage gaps | `references/coverage.md` |
| `flaky [scope]` | Flaky-test hunt | `references/flaky.md` |
| `security` | Scanner run + triage | `references/security-triage.md` |
| `gate [ticket/branch]` | Go/no-go release gate | `references/release-check.md` |
| `full <ticket>` | Full pipeline | all of the above, in order |

Natural language maps the same way: *"are these tests flaky?"* → `flaky`;
*"is this safe to merge?"* → `gate`; *"what's untested?"* → `coverage`.

## Context discipline

Each flow's full instructions live in `references/` next to `SKILL.md`. The
router loads **only** the file for the requested flow, with the Read tool, at
the start of that stage — never preloading. Every interaction carries the
minimum context: this router plus exactly one flow.

## Artifacts and resumability

Each stage writes its artifact to `knowledge/artifacts/` and best-effort
attaches it to the ticket, so a partially completed pipeline is resumable —
check which artifacts already exist before rerunning a stage. Progress is
tracked with TodoWrite.

## Principles

- **Spec-first** — tests derive from requirements, never from implementation habits.
- **Separation of powers** — the agent that writes code never certifies it; generation, adversarial attack, and gating are different agents with different tool scopes.
- **Evidence or unknown** — no claim without command output or a quote; missing evidence is `unknown`, not `pass`.
- **Deterministic tools decide** — the test runner, linter, formatter, and scanners are the authority; the model plans, classifies, and prioritizes.
- **A found bug is a success** of the safety net — report it prominently, never paper over it.

> `/qa` requires sub-agent support (`metadata.requires-subagents: true`).

See also: [[QA Tutorial|QA_TUTORIAL]] · [[Delivery flow|IDLC-Flow-Delivery]]
