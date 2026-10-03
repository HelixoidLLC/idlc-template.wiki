---
title: IDLC Knowledge System - Beyond Vibe Coding
---
## How I Actually Build with AI Now

## Executive Summary

Vibe coding treats AI like a genie you wish upon. Agentic coding treats it like a junior engineer you manage.

The shift is not in the AI's capabilities. It is in how you work with it.

I stopped chatting and started managing. I externalized memory into files the AI reads every session. I wrote tickets with clear scope before asking for plans. I enforced a cycle: load context, plan, review, execute, verify, update knowledge, reset. I separated intent-setting sessions from autonomous execution sessions. I built a knowledge store-tickets, research, plans, architecture decisions-that persists across sessions and scales across agents.

The result: I build production systems with AI at 3-5x speed without sacrificing reliability. The code is traceable. Decisions are documented. The architecture is coherent. The AI does not forget because the memory lives in version-controlled files, not ephemeral chats.

This document is the framework I use. It is drawn from two years of building massive projects. The patterns are tool-agnostic. They work in Claude Code, Cursor, Cline, Windsurf, or any AI coding tool. What matters is the discipline, not the tool.

If you are still vibe coding, this is the path forward. If you are already frustrated with AI forgetting your decisions, this is the fix. If you want to scale AI-assisted development beyond weekend projects, this is how.

The craft of software development has not changed. The tools have. This is how you apply craft to the new tools.

# 1. Why Vibe Coding Breaks at Scale

Vibe coding feels amazing at first. You describe a feature. It writes code. You barely read it. It compiles. You move on. I have built plenty of useful tools this way.

The problem shows up when:

- The project grows.
- The session gets long.
- The architecture matters.
- Other people touch the code.

There are four predictable failure modes.

## 1.1 Context Rot

AI does not have memory. It has a sliding attention window.

When the conversation gets long enough, early decisions fade. Naming conventions disappear. Architectural constraints get overwritten. The model contradicts itself.

Then you open a new session and everything is gone.

If you do not externalize context, every chat starts from zero.

That is not a tooling problem. That is physics.

## 1.2 Hallucination Amplification

Ambiguity plus degraded context equals hallucination.

The longer a vibe-coding session runs, the more the AI fills in missing pieces with plausible guesses. It invents endpoints. It misremembers function signatures. It subtly mutates data models.

The code looks fine. It compiles. It might even pass superficial tests.

The failure only appears later. And by then, you do not remember what was originally intended.

## 1.3 No Decision Trail

In real software development, decisions matter.

Why did we choose this architecture?\
Why did we reject that approach?\
Why is this implemented this way?

Vibe coding leaves no trace. The reasoning lives inside a chat window that eventually disappears.

The result is code without context. Even you, three months later, will not fully remember why something exists.

## 1.4 Coordination Collapse

When AI increases your output speed by 5x or 10x, coordination becomes the bottleneck.

You start shipping features faster than your architecture can stabilize.

Without structure, velocity creates drift.

Vibe coding has no answer for that.

# 2. The Mental Model That Changed Everything

The biggest shift for me was this:

Stop treating AI like a chatbot.\
Start treating it like a junior or mid-level engineer. Or even more - a whole team of them.

Tools do not need onboarding.\
Engineers do.

Tools do not forget past sessions.\
Engineers need documentation.

If I hired someone new, I would not sit next to them and dictate every line of code. I would:

- Write a spec.
- Define acceptance criteria.
- Share documentation.
- Review their plan.
- Approve before execution.
- Require documentation of decisions.

So why was I not doing that with AI?

Agentic Coding is just applying real management discipline to AI.

## 2.1 What Prompting Actually Teaches You

Two years of prompting AI taught me something I did not expect.

It made me a better communicator.

Not because AI is smart. Because it kept misunderstanding me.

Every time I got bad output, I had to ask: was the prompt wrong? Almost always, yes. The machine did not fail. My instructions did.

That feedback loop is brutal and fast. You get precise or you get garbage.

My prediction: give parents five more years of this and kids are about to receive the most precise instructions in human history.

No more "go clean your room."

It will be:

> "Go upstairs - second door on the left, YOUR room, not your brother's. Pick up all clothing from the floor. Separate darks and lights. Place them in the tan hamper, not the white one. Do not shove. Fold anything clean and put it in the dresser - third drawer, socks and underwear only. You have 25 minutes. Do not improvise. If you are unsure, come ask before proceeding. No assumptions."

That is a spec.

I am a better communicator because a machine kept proving I was never as clear as I thought I was.

Clarity is a skill. AI taught me I did not have it.

Now I do.

## 2.2 The Filesystem Is the AI's Mind

This took me a while to fully internalize.

Your repository structure is not just organization for humans. It is the navigable memory of every AI agent that will ever work on your codebase.

The AI finds context by reading files. It builds understanding by traversing directories. Its state between sessions lives entirely on disk.

A well-structured repo with consistent naming, meaningful directories, and useful indexes is not a nice-to-have. It is the foundational infrastructure for everything else.

If the repo is chaos, the AI's working memory is chaos.

# 3. The External Brain

The core principle: memory cannot live in the chat.

It has to live in files.

In this project the external brain is not a single knowledge folder. It is a system with several distinct layers, each serving a different purpose.

## 3.1 [CLAUDE.md](http://claude.md/): The Rules File

The first thing any AI session reads is CLAUDE.md.

This file is the contract. It defines:

- What this project is and how it is structured.
- Non-negotiable standards - integrity rules, git policies, code conventions.
- Which CLI tools to use and how.
- Which LLM models to use for which tasks.
- Where everything lives.

Every AI tool has an equivalent - .`cursorrules`,`.clinerules`, Copilot instructions. The name does not matter. The discipline does.

If a rule is not in this file, I cannot rely on the AI to follow it.

TIP: the hardest part of this step is to keep it as minimal as possible - otherwise you will blow your context.

## 3.2 knowledge/: The Project's Long-Term Memory

Everything the AI needs to understand the history of this project lives in `knowledge/`.

```
knowledge/ 
├── tickets/        # every issue, feature, bug 
├── research/       # investigations that informed decisions 
├── plans/          # implementation plans 
├── adr/            # architecture decision records 
├── architecture/   # high-level design docs 
├── reviews/        # post-implementation audits 
├── handoffs/       # multi-agent task handoffs 
└── ontology/       # Advanced: RDF semantic schema (.ttl) of the learnings and decisions
```

This is not documentation written for humans. It is documentation written for AI agents.

A new session reads the relevant tickets, plans, and ADRs before doing anything else. That is its context load.

**Tickets** are the entry point. Each PREFIX-####.md tracks a unit of work from idea to completion.

**Research** is the why. Before any significant decision, there is a research doc explaining what was investigated, what was rejected, and why the chosen approach won.

**ADRs** are permanent. Architecture decisions do not get deleted. They accumulate. When the AI asks why something exists, the ADR answers it.

**Reviews** are the feedback loop. After significant implementations, a forensic review documents what went wrong, what worked, and what to do differently.

**Handoffs** enable multi-agent work. When one session ends mid-task, a handoff document captures exactly where to resume. The next session - whether it is me or another agent - picks it up without losing context.

## 3.4 .claude/: Workflow Automation

The `.claude/` directory is where the workflow is encoded as executable commands.

```
.claude/ 
├── commands/    # slash commands - plan, implement, review, land, commit 
├── agents/      # custom agent definitions 
└── sessions/    # session execution logs
```

This is the part most people skip.

The commands are not shortcuts. They are the enforced workflow. Running `/create_plan` does not just create a file - it follows a structured research phase, produces a plan in the right format, in the right directory, linked to the right ticket.

The agents are specialists. Examples: `sherlock-holmes` is the forensic investigator. `codebase-analyzer` is the deep-dive architect critic. `knowledge-locator` digs deeper into the memories. I do not use a single general-purpose agent for everything. I route tasks to the agent built for them.

## 3.5 Pyramid Summaries: Load Context at the Right Resolution

Flat documentation does not scale.

A single file that describes everything is either too long to load into context or too short to be useful. The fix is to organize knowledge at multiple abstraction levels.

Three levels:

- **L0 - One line.** What this component does. Full stop.
- **L1 - One paragraph.** Key decisions, interfaces, rationale.
- **L2 - Full detail.** Spec, examples, edge cases, implementation notes.

The AI reads at the level the task requires.

Planning sessions use L0 and L1. Implementation sessions pull in L2 for the specific area being changed. Code review stays at L1 with selective L2 dives.

In practice: `CLAUDE.md` operates at L0 for the whole project. Architecture docs and ADRs operate at L1. Research docs and plans operate at L2.

This keeps the context window lean without throwing away detail. When you need depth, you expand. When you need breadth, you stay at the top.

## 3.6 When to Update the Knowledge Store

The knowledge store is only useful if it stays current.

Stale docs are worse than no docs. They actively mislead the AI into building the wrong thing.

Update frequency:

**After every feature completion** - When a ticket moves to done, update the relevant architecture doc or create an ADR if a decision was made. Do not skip this.

**Before closing a session** - This is the most critical moment. Before you end the chat, the AI must update what changed. At minimum: which ticket was worked on, what decisions were made, what is blocked, what is next. If you skip this, the next session starts blind.

**When the plan changes** - Pivot on approach? Change a dependency? Abandon a feature? Update the ADR and the ticket immediately. Document _why_ the direction changed, not just _that_ it changed.

**When you merge a PR** - Post-merge, create a review doc if the implementation revealed surprises. What worked? What would you do differently? This is how the knowledge compounds.

**Periodically for cleanup** - Every few weeks, scan for docs that reference code that no longer exists or decisions that were superseded. Delete them or mark them as obsolete. Dead information is worse than missing information.

The prompt I use:

> "Update knowledge/tickets/PREFIX-0141.md with what we just completed. Then check if we need a new ADR for the database change."

If the AI says "done" without writing files, it did not actually do it. Verify.

# 4. The Agentic Cycle

Structure matters more than model quality.

Every session follows the same loop:

1. **Load Context** Recover the Knowledge first - read the breadcrumbs. Always.
2. **Plan** The AI proposes a step-by-step plan. No code yet.
3. **Review** I review the plan for architecture, security, edge cases, and scope creep.
4. **Execute** Only after approval does the AI write code.
5. **Verify** Run tests. Validate behavior. No guessing.
6. **Update Memory** Update ticket progress, architecture and capture ADRs, if needed.
7. **Reset** Start a fresh session.

The reset is the most counterintuitive step. It feels unnecessary. It is not.

Fresh sessions perform better. Context stays clean. Hallucination drops.

Resetting forces you to extract value into durable form instead of letting it rot inside a conversation.

## 4.1 Why the Reset Actually Works

Most people resist the reset. It feels like throwing away progress.

Here is what is actually happening:

**The conversation is not the product.** The conversation is the process. The product is the code plus the updated knowledge store. If the knowledge store is current, the conversation is disposable.

**Long conversations degrade.** This is not subjective. AI models forget in the middle of long context windows. By message 50, the model's understanding of message 5 has degraded significantly. You are working with a worse agent than you started with.

**Fresh sessions = smaller context windows for the current task.** A new session loads only the relevant context: the ticket, the plan, the relevant ADRs. Not the entire 2-hour brainstorming thread. The AI's attention is focused, not diluted.

**The reset is the forcing function for documentation.** If you know the session will end, you document before it does. If you think the session is infinite, you procrastinate. The reset enforces the discipline that makes everything else work.

I used to keep sessions running for 3+ hours. The quality of output visibly declined after 45 minutes. Now I reset after every completed ticket or every 30 minutes, whichever comes first. Output quality is higher and more consistent.

The industry consensus is clear: short sessions with good documentation beat long sessions with degraded context every time.

## 4.2 Shift Work: Separate Intent from Execution

This is one of the highest-leverage changes I made.

There are two fundamentally different kinds of AI sessions:

**Intent sessions** - Interactive. You and the AI clarify requirements, discuss tradeoffs, and produce a complete specification. The session ends when the intent is fully written down, not when code exists.

**Execution sessions** - Autonomous. A fresh agent reads the spec and executes end-to-end. No clarifying questions. No back-and-forth. It produces verified output and reports results.

Mixing these modes is where most people lose time. The interactive phase needs your attention. The execution phase does not.

Separating them also makes specs reusable. A well-written intent document can be executed again after a dependency update, against a different target, or by a different agent.

Intent, once captured, becomes infrastructure.

# 5. Markdown-Driven Development

If AI is going to build from intent, intent must be written clearly.

That means markdown becomes infrastructure.

Before I ask the AI to build anything, I create a ticket.

Not a vague note. A structured document that answers: what are we building, why does it matter, what is in scope, what is out of scope, and how do we know when it is done.

Instead of:

> Add search.

I write:

- Search covers tickets, research docs, and plans - not ADRs or archived sessions
- Single search bar in the top nav, no advanced filters in v1
- Results show: document title, type (ticket / research / plan), one-line excerpt
- Keyword-based only - full-text via SQLite FTS5, not semantic / vector search
- Minimum 3 characters before querying; 300ms debounce
- Results capped at 20 items, sorted by last-modified descending
- Out of scope: fuzzy matching, search history, saved searches, cross-repo search
- Done when: results appear within 500ms on a 10,000-document local corpus

That is a ticket. Not a wish.

I do not write that document from scratch. I run `/prepare_ticket`.

## What /prepare_ticket Actually Does

`/prepare_ticket` is the first step in a four-stage workflow:

```
/prepare_ticket → /research_codebase → /create_plan → /implement_plan

```

When I run it, the AI does not immediately start researching or writing code. It interviews me.

It walks through a structured checklist:

- What problem are we solving and why does it matter?
- Is there an existing implementation to model after?
- What are the must-have features? Nice-to-have? Explicitly out of scope?
- What systems does this integrate with?
- What does "done" look like? How do we verify it?
- What technical questions need investigation before we can plan?

That last one is critical. The command separates requirements from research. It collects what to build and why. The how comes later, in `/create_plan`.

The output is a ticket file in `knowledge/tickets/PREFIX-####.md` with YAML frontmatter, a structured requirements document, and a list of research questions for the planning phase.

The whole session takes 10 to 15 minutes.

## Why This Matters

"Add search" is not a requirement. It is a wish.

The `/prepare_ticket` process forces the ambiguity out before a single line of code is planned. By the time the AI starts researching, the scope is locked. The acceptance criteria are written. The out-of-scope items are explicit.

That boundary is what prevents scope creep, wrong assumptions, and plans that solve the wrong problem.

The ticket is not the full spec, but a great foundation for one - it captures the intent.

## 5.1 Rules Files: Non-Negotiable Standards as Code

Specs define what to build for a single feature.

Rules files define how to build everything, always.

Every AI coding tool supports some form of persistent rules. In Claude Code, it is `CLAUDE.md`. In Cursor, it is `.cursorrules` or `.cursor/rules/`. In Cline, it is `.clinerules`. The name does not matter. The function does.

These files are version-controlled. They evolve with your project. They are shared across your team. They are enforced on every AI session without you having to repeat yourself.

What belongs in a rules file:

**Standards you repeat every session** - "Use TypeScript, not JavaScript." "Prefer composition over inheritance." "All API responses return JSON with { data, error } shape." If you find yourself saying the same thing three times, it belongs in the rules file.

**Security policies** - "Never commit secrets to the repo." "Always validate user input at boundaries." "Use parameterized queries, never string concatenation for SQL." These are not negotiable. They go in the file.

**Quality gates** - "Functions longer than 50 lines need a comment explaining why." "All exported functions have type signatures." "Tests are required for core business logic." This is how you enforce review criteria without manual review.

**Workflow requirements** - "Always update the relevant ticket after completing work." "Create an ADR for any architectural decision." "Run tests before marking a task complete." This encodes process discipline.

**Project-specific constraints** - "We use Zustand for state, not Redux." "Database migrations go in migrations/, not inline." "API endpoints follow REST conventions." This prevents the AI from guessing wrong.

The rules file I use in this project starts with an integrity rule:

```
## Integrity Rule (ABSOLUTE)
- NO shortcuts - implement properly or do not implement
- NO fake data - use real data, real tests, real results
- NO false claims - only report verified outcomes
```

This is the contract. Every AI session inherits it. If the AI violates it, I reject the output and point back to the rule.

Rules files are not documentation. They are code. They execute on every keystroke. That makes them more valuable than wiki pages that no one reads.

# 6. Advanced Techniques

The basics get you 80% of the way. These techniques cover the remaining 20% - the part where production systems actually fail.

## 6.1 Digital Twin Universe: Deterministic Validation

AI-generated code often passes happy-path tests and fails under production conditions.

Third-party dependencies make this worse. APIs change. Rate limits kick in. External services have non-deterministic behavior.

The fix: clone the external behavior of dependencies into deterministic local replicas. Validate AI-generated code against these twins, at production-exceeding volumes, under conditions that can be replayed exactly.

In practice:

- Record real behavior from third-party systems during a capture period.
- Replay deterministically in tests - same inputs, same outputs, every run.
- Run at volumes that live systems would not allow.

This belongs in the Verify step of the Agentic Cycle. It catches the bugs that unit tests miss.

## 6.2 Gene Transfusion: Transfer Patterns Across Codebases

One of AI's most underutilized capabilities is pattern recognition and adaptation.

When I have a working implementation - an authentication pattern, a retry mechanism, a database access layer - I can direct the AI to adapt it to a new context by providing the exemplar directly.

The technique:

1. **The exemplar** - a working implementation that demonstrates the pattern.
2. **The target context** - where and how the pattern should be adapted.

The AI synthesizes the two. It does not copy-paste. It understands why the pattern works and applies that to the new context.

I maintain a pattern library - a curated folder of my best implementations. Before building any standard component, I check the library first. If a proven pattern exists, I transfuse it instead of regenerating from scratch.

## 6.3 Lifecycle-Driven Development

Vibe coding has no workflow.

Basic Agentic Coding has a generic cycle.

But real teams need workflows that match how they actually work - and that varies by team, by feature type, by complexity.

The solution is to define your lifecycle explicitly as configuration:

```
stages:
  - triage
  - backlog
  - research       # skipped for trivial work
  - planning       # skipped for trivial work
  - development
  - validation
  - delivery
  - completed
```

Each stage has entry criteria, exit actions, and automation triggers. When the AI says "this is done," what it means is "I have satisfied the exit criteria for this stage."

Different teams can run different lifecycles from the same codebase. A research team has extended investigation stages. A DevOps team skips them entirely. The workflow is configuration, not code.

This is what makes AI-assisted development auditable. Every transition is explicit. Every artifact is linked to the stage that produced it.

## 6.4 Multi-Agent Coordination

Running multiple AI agents simultaneously - or running AI fast enough that output exceeds manual coordination capacity - creates a new class of problem.

Not merge conflicts. Semantic conflicts. Architectural drift. Incompatible assumptions baked into code before anyone notices.

Patterns that work at this scale:

**Intent Broadcasting** - Before implementing anything significant, declare intent in a shared location. "I am implementing user authentication with JWT." Other agents or sessions can detect the conflict before it becomes code.

**Contract-First Development** - When two components will interact, negotiate the interface before either is built. Both the frontend agent and backend agent agree on the API schema in a shared contract file. Then both implement in parallel without risk of mismatch.

**Semantic Locks** - For architectural decisions in progress, lock the concept before resolving it. A semantic lock on "authentication mechanism" signals that this decision is live and should not be independently resolved elsewhere.

**Hierarchical Review** - Tier the review process. Style and lint run first (automated). Security scanning runs second (automated). Architectural coherence runs third (AI agent). Human review only for escalations. This keeps human attention on decisions that actually require judgment.

## 6.5 Event-Sourced Knowledge: Full Provenance

Vibe coding produces code with no paper trail.

Basic Agentic Coding produces code with the Knowledge store.

Production Agentic Coding produces code with a decision graph - every artifact linked back to what produced it.

The structure I use:

```
knowledge/
├── research/      # Investigation findings, linked to tickets
├── plans/         # Implementation plans, linked to research
├── adr/           # Architecture decisions, permanent record
├── reviews/       # Post-implementation analysis
└── ontology/      # Semantic definitions of domain concepts
```

Each artifact references what informed it.

When a bug surfaces in production, I do not just fix the code. I query the graph: what decision led to this? What research informed that decision? Was the assumption wrong? The fix addresses the root, not the symptom.

This also gives you something vibe coding never can: a full audit trail that explains why your system is the way it is.

## 6.6 Semport: Semantic Code Translation

When migrating code across languages, frameworks, or API versions, naive AI translation produces syntax that is correct but intent that is lost.

The fix is to make intent explicit before translating.

1. **Extract intent** - The AI analyzes the source and produces a semantic summary: what each component does, why it was designed this way, what invariants it maintains.
2. **Translate against intent** - The AI migrates to the target while explicitly preserving the documented intent.
3. **Verify intent** - Post-migration, the AI checks that the semantic summary still holds.

This works for one-time migrations and for ongoing ports where the source continues to evolve.

# 7. How to Start This in Your Project

The framework is tool-agnostic. The patterns work in Cursor, Cline, Claude Code, Windsurf, or any other AI coding tool. What changes is the file names and where you put things.

Here is how to adopt this in order of impact.

## 7.1 Four Steps to Get Started

### Step 1: Create the Knowledge Store

Create a knowledge/ folder in your project root. Inside it:

```
knowledge/
├── tickets/        # one file per unit of work
├── research/       # investigations, analysis
├── plans/          # implementation plans
├── adr/            # architecture decisions
└── architecture/   # high-level design docs
```

Start with just `tickets/` and `adr/`. Let the others emerge as you need them.

Do not try to backfill everything. Start fresh with the next feature.

### Step 2: Write Your Rules File

Create the rules file for your tool:

- Claude Code: `CLAUDE.md` in the repo root
- Cursor: `.cursorrules` or `.cursor/rules/[projectname].md`
- Cline: `.clinerules`

Start with five rules:

1. Your integrity rule (no shortcuts, no fake data, verify before claiming success)
2. Your language and framework constraints
3. Your file organization rules
4. Your testing requirements
5. Your knowledge store update requirement

Add more as you discover patterns the AI consistently gets wrong.

### Step 3: Adopt the Cycle for One Feature

Pick a small, non-critical feature. Run it through the full cycle:

1. `/prepare_ticket` - gather requirements (or write a ticket manually)
2. Load context - have the AI read the ticket
3. Plan - get a plan, review it, approve it
4. Execute - let it write code
5. Verify - run tests, check behavior
6. Update knowledge - document what was done, what was decided
7. Reset - close the session

Do this once, fully, even if it feels slow. The value is in learning the workflow, not the specific feature.

### Step 4: Iterate on the Process

After 3-5 features, review what worked and what did not:

- Are the AI's outputs improving? (They should be - better context = better code)
- Are you finding stale docs? (Update cadence needs adjustment)
- Are you hitting the same issues repeatedly? (Add a rule)
- Are sessions dragging on too long? (Reset more often)

The framework is not static. It evolves with your project.

## 7.2 Tool-Specific Setup

| Tool | Rules File | Knowledge Location | Notes |
|------|------------|--------------------|-------|
| Claude Code | `CLAUDE.md` | `knowledge/` | Also supports `.claude/commands/` for custom workflows |
| Cursor | `.cursorrules` or `.cursor/rules/*.md` | `docs/` or `knowledge/` | Supports multiple rule files per directory |
| Cline | `.clinerules` | `memory-bank/` or `knowledge/` | Also reads `.clineignore` for context filtering |
| Windsurf | `.windsurfrules` | Cascade Memories (built-in) | Native memory system, but external files still useful |
| GitHub Copilot | `.github/copilot-instructions.md` | Spec Kit (if using) | Limited persistent context support |

The patterns are the same across all tools. The file names and locations change. Adapt to your tool.

## 7.3 What Not to Do

**Do not try to adopt everything at once.** Start with the four-step checklist. Add advanced techniques (DTU, Gene Transfusion, multi-agent coordination) only after the basics are working.

**Do not backfill your entire project history into the knowledge store.** It is not worth the effort. Start fresh with new work. Let the knowledge accumulate forward, not backward.

**Do not expect immediate perfection.** The first few features will feel slower. You are building the infrastructure. By feature 5, you will be faster than before. By feature 10, you will be dramatically faster.

**Do not skip the reset.** This is the hardest habit to build and the most valuable. Practice it even when it feels unnecessary.

# 8. Reviewer Mode Is the New Core Skill

The role of the developer changes.

It is no longer about typing syntax.

It is about reviewing logic.

When I review an AI plan, I look for:

- Architectural consistency
- Security issues
- Edge cases
- Unnecessary dependencies
- Scope creep
- Observable behavior - not "does this look right" but "what will this actually do"

AI handles happy paths well. It often ignores failure modes.

My job is to think about:

- What happens when the database fails?
- What happens when input is malformed?
- What happens under load?

If you skip plan review, you will debug architecture later.

# 9. Debugging Without Vibes

When something breaks, the worst thing you can do is paste the error and say "fix this."

That produces random edits until the error disappears.

Instead:

1. Ask for root cause analysis.
2. Review the explanation.
3. Approve a fix only if the cause makes sense.

This forces reasoning instead of pattern-matching.

It adds maybe one minute. It saves hours.

# 10. Anti-Patterns I Stopped Doing

### Marathon Sessions

Long chats degrade quality.\
Reset after features or after 20 to 30 minutes.

### Blank Prompts

"Build a dashboard" is not a requirement.\
Write a spec first.

### Accept-All Reflex

If I would not merge a junior engineer's PR without review, I should not blindly accept AI output.

### Skipping Memory Updates

If the session ends without updating architecture.md or creating an ADR, I am choosing future confusion.

### One Model for Everything

Different tasks require different strengths.\
Evaluate models against real tasks. Assign roles intentionally. Document which model does what and why.

### Mixing Intent and Execution

Interactive planning sessions and autonomous execution sessions are different modes.\
Running them together degrades both.

# 11. What Actually Scales

The tools will evolve. The models will get more capable. Context windows will expand. But not all of the framework will change at the same rate.

## 11.1 Where the Industry Is Going

Several trends are converging. Some are already here. Others are 6-12 months out.

**Parallel agent execution** - Running multiple AI agents simultaneously, each on a separate task, in isolated branches. Claude Code and Cursor already support this. Within a year, it will be the default. The Product Manager metaphor extends: instead of managing one AI engineer, you manage a small team. The multi-agent coordination patterns (intent broadcasting, semantic locks, contract-first) become essential.

**Native memory systems built into tools** - The knowledge store started as a workaround because tools had no memory. Now Claude Code, Windsurf, and Copilot are building persistent memory directly into the platform. The manual file-maintenance burden will decrease. But the principle-externalized, structured context-will remain. Memory cannot live only in vendor systems. You need to own it.

**Specification-as-code** - Specs are moving from disposable planning artifacts to persistent, version-controlled source-of-truth documents that co-evolve with the code. GitHub's Spec Kit and AWS Kiro are early implementations. Within 18 months, specs will be first-class citizens in repos, not afterthoughts in docs/.

**Model Context Protocol (MCP)** - MCP is becoming the standard interface for connecting AI agents to external tools and data. As adoption grows, agents will dynamically access context-reading files, querying databases, calling APIs-without manual injection. This reduces (but does not eliminate) the need for manually maintained context files. The knowledge store becomes queryable infrastructure, not just static files.

**Event-sourced provenance as default** - Knowledge graphs linking code to decisions to research are moving from niche tools to standard infrastructure. Within 2 years, every line of code will know where it came from. Debugging will not be "why does this break?" It will be "what decision produced this, and was the decision based on correct assumptions?"

**Validation over inspection** - The industry is converging on a philosophy borrowed from ML: generated code is validated through externally observable behavior, not by reading the code. Tests run. Metrics are measured. Users interact with the system. The measure of AI-generated code is not "does it look right" but "does it behave correctly under realistic conditions." Code review becomes behavior review.

## 11.2 The Principle That Will Not Change

Models will improve. Context windows will grow from 200K tokens to 2M tokens. Tools will become more sophisticated.

But one thing will not change:

AI output quality is determined by context quality, not model capability alone.

A powerful model with vague instructions produces vague systems. A structured workflow with clear specs produces reliable systems.

The developers who thrive in this era will not be the ones using the newest models or the fanciest tools.

They will be the ones who provide the clearest context, maintain the most accurate knowledge stores, and review with the sharpest logic.

The tools are evolving. The craft is not.

# 12. The Practical Checklist

If I had to compress this entire framework into actionable steps:

**Foundation:**

1. Create a Knowledge store folder.
2. Write a short project brief.
3. Add a rules file with non-negotiables. Include an integrity rule.
4. Write specs before features.
5. Follow the Agentic Cycle every session.
6. Reset often.
7. Review plans before execution.
8. Diagnose before fixing.
9. Version control your context.

**Advanced:**\
10. Add Pyramid Summaries to the Knowledge store - L0, L1, L2 for each major component.\
11. Practice Shift Work - intent sessions separate from execution sessions.\
12. Build a pattern library for Gene Transfusion.\
13. Define your team's lifecycle explicitly.\
14. Evaluate models empirically against real tasks. Assign roles. Document choices.\
15. Iterate on your process itself.

# The Real Shift

Vibe coding feels like magic.

Agentic coding feels like discipline.

The irony is that discipline produces better magic.

The developers who thrive in this era will not be the ones who type fastest or use the newest model.

They will be the ones who:

- Write the clearest specifications.
- Maintain the cleanest context.
- Review with the sharpest logic.
- Separate intent from execution.
- Treat AI like a system to be managed, not a genie to be wished upon.

The tools are changing.

The craft is not.

And the craft still matters.

# Key Prompts - need rework

| Situation | Prompt |
|-----------|--------|
| Flush out ticket | "`/prepare_ticket` PREFIX-XXXX and keep in mind X, Y, Z. We need to discuss A, B, C" |
| Starting working on a ticket | "/`research_codebase` PREFIX-XXXX and look at the relevant features A and B where we worked on X and Y" |
| Clarifying open questions | "Walk me through all the open questions one by one in the ask form" |
| Planning the implementation | "`/create_plan` PREFIX-XXXX and dive deeper into the potential conflict with X" |
| Implementing the solution | "`/implement_plan` PREFIX-XXXX" |
| Debugging a failure | "Switch to plan mode: \[Pasted error\] Analyze why this error occurred. What is the root cause? Look at the logs." |
| Ending a session | "Update the ticket PREFIX-XXXX to capture our learnings and discoveries. Suggest the next steps for the relevant tickets." |
| Resuming work | "`/resume_handoff` PREFIX-XXXX" |
| Transferring a pattern | "Read \[exemplar\]. Adapt this pattern to \[target context\] as described in \[spec\]. Preserve the intent and rationale of the exemplar." |
| Validating output | "Run all tests. Report the external behavior you observed. Do not describe the code - describe what it does." |

