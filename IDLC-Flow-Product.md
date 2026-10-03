# Product & Intake Flow

How a raw request becomes a ticket that `/research-codebase` can act on. This is
the front half of the [[IDLC lifecycle|Home]] — everything before planning.

```mermaid
flowchart TD
    Idea([Request / idea / bug report]) --> Vocab{"Domain vocabulary<br/>already defined?"}

    Vocab -->|No| Build["/ontology-builder"]
    Vocab -->|Drifted / unsure| Audit["/ontology-reviewer"]
    Vocab -->|Yes| Prepare

    Build --> Prepare["/prepare-ticket"]
    Audit --> Build
    Audit --> Prepare

    Prepare --> Checklist{"Requirements<br/>checklist complete?"}
    Checklist -->|No - open questions| Prepare
    Checklist -->|Yes| Ready([Ticket ready for research])

    Ready --> Research["/research-codebase"]

    style Idea fill:#e1f5ff
    style Ready fill:#d4edda
    style Vocab fill:#fff3cd
    style Checklist fill:#fff3cd
```

## Skills in this flow

| Skill | Purpose |
| --- | --- |
| `/ontology-builder` | Build or extend the project's domain vocabulary and glossary, following the IDLC Knowledge Architecture Policy. Terms are structured as `{domain}.{term}` with collision detection and cross-domain mappings. |
| `/ontology-reviewer` | Audit the existing ontology against the policy — inventory, term audit, collision scan, symmetry check, drift detection, maturity assessment. Produces a coverage table and prioritized findings. |
| `/prepare-ticket` | Gather requirements and context before the technical research phase. Writes the ticket to `knowledge/tickets/` and works through a requirements checklist. |

## Why vocabulary comes first

`/prepare-ticket` writes a problem statement and scope. If the domain terms in
that statement are undefined or mean different things to different people, every
downstream artifact — research, plan, tests — inherits the ambiguity. The
ontology skills exist so the ticket can be written in settled language.

Run `/ontology-reviewer` periodically rather than per-ticket; run
`/ontology-builder` when a ticket introduces concepts the glossary does not yet
cover.

See also: [[IDLC Knowledge Ontology|IDLC-Knowledge-Ontology]] ·
[[IDLC Knowledge System|IDLC-Knowledge-System]]
