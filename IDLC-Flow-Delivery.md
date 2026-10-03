# Delivery Flow

Getting validated work out the door: review, commit, describe. This is the tail
of the [[IDLC lifecycle|Home]], after `/validate-plan` and the
[[QA flow|IDLC-Flow-QA]] have had their say.

```mermaid
flowchart TD
    Done([Implementation validated]) --> Review["/review-code"]

    Review --> Report["Review report:<br/>Critical / Significant / Design concerns"]
    Report --> Critical{"Critical issues?"}

    Critical -->|Yes - fix before merge| Fix["Fix issues"]
    Fix --> Review

    Critical -->|No| Commit["/commit"]
    Commit --> Approve{{"Present plan,<br/>wait for user approval"}}
    Approve --> Commits["Commits created<br/>no AI attribution"]

    Commits --> PR{"Opening a PR?"}
    PR -->|Yes| Describe["/describe-pr"]
    PR -->|No| Close([Done])

    Describe --> Update["Fill repo PR template,<br/>save and update the PR"]
    Update --> Close

    style Done fill:#e1f5ff
    style Close fill:#d4edda
    style Critical fill:#fff3cd
    style PR fill:#fff3cd
    style Fix fill:#f8d7da
```

## Skills in this flow

| Skill | Purpose |
| --- | --- |
| `/review-code` | Linus-style review focused on a specific ticket or implementation plan. Loads ticket context, diffs the branch against `main`, does a focused deep review, and emits a report grouped into Critical / Significant / Design concerns, plus a plan-compliance check. |
| `/commit` | Create git commits with user approval. Thinks about what changed, plans the commit set, **presents the plan and waits**, then executes on confirmation. No AI/assistant attribution in commit messages. |
| `/describe-pr` | Generate a PR description following the repository's template — gathers PR info, analyses changes and their architectural implications, handles verification requirements, then saves and updates the PR. |

## Gates

Two human gates sit in this flow, and neither is optional:

1. **Critical issues block the merge.** `/review-code` separates *Critical — fix
   before merge* from *Significant — should fix* and *Design concerns — worth
   discussing*. Only the first category loops back.
2. **`/commit` never commits unprompted.** It presents a commit plan and waits
   for explicit confirmation. This mirrors the repo-wide rule in `AGENTS.md`:
   never auto-commit or push without an explicit request.

See also: [[QA flow|IDLC-Flow-QA]] · [[Architecture flow|IDLC-Flow-Architecture]]
