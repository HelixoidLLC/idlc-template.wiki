# Architecture & Knowledge Flow

How architectural understanding is produced, challenged, and recorded. This flow
is not a lifecycle stage — it runs *alongside* the
[[IDLC lifecycle|Home]], feeding and drawing from `knowledge/`.

```mermaid
flowchart TD
    Q{"What do you need?"}

    Q -->|"Understand an<br/>existing codebase"| Investigate["/architecture-investigator"]
    Q -->|"Pressure-test a<br/>design or PRD"| Critique["/architecture-critique"]
    Q -->|"Record a decision<br/>already made"| ADR["/capture-adr"]

    Investigate --> Doc["Architecture knowledge doc<br/>knowledge/architecture/"]
    Doc --> Critique

    Critique --> Findings["Prioritized risks<br/>and issues"]
    Findings --> Decide{"Decision reached?"}
    Decide -->|Yes| ADR
    Decide -->|No - revise design| Critique

    ADR --> Record["ADR in knowledge/adr/<br/>Context · Decision · Alternatives<br/>Consequences · Traceability"]

    Doc -.feeds.-> Plan["/create-plan"]
    Record -.feeds.-> Plan

    style Q fill:#fff3cd
    style Decide fill:#fff3cd
    style Record fill:#d4edda
    style Doc fill:#d4edda
```

## Skills in this flow

| Skill | Purpose |
| --- | --- |
| `/architecture-investigator` | Reverse-engineer the architectural decisions, patterns, and trade-offs of an **existing** codebase into a reusable knowledge document, using parallel sub-agents. Cites real files and line ranges. |
| `/architecture-critique` | Critically review a design doc, PRD, or architecture proposal as a senior systems architect, surfacing risks and prioritized issues **before** implementation. Supports a team mode with expert role templates and a synthesis step. |
| `/capture-adr` | Capture Architecture Decision Records through interactive research and analysis — Status, Context, Decision, Alternatives Considered, Consequences, Traceability. |

## `knowledge/architecture/` vs `knowledge/adr/`

These are deliberately different directories and `/capture-adr` opens by
distinguishing them:

- **`knowledge/architecture/`** — how the system *is*. Descriptive, kept current,
  produced mainly by `/architecture-investigator`.
- **`knowledge/adr/`** — why a choice *was made*, at a point in time. Immutable
  once accepted; superseded rather than edited.

## When each runs

`/architecture-investigator` is most useful on arrival at an unfamiliar
codebase, or before a large refactor. `/architecture-critique` belongs before
implementation, on the plan or PRD. `/capture-adr` runs whenever a decision with
lasting consequences is settled — which is often *during* implementation, not
only at the end.

See also: [[IDLC Knowledge System|IDLC-Knowledge-System]] ·
[[IDLC Knowledge Ontology|IDLC-Knowledge-Ontology]] ·
[[Product flow|IDLC-Flow-Product]]
