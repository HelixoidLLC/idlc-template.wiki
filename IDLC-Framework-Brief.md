# Intent-Driven Lifecycle (IDLC). Framework Brief

## What IDLC is

IDLC (Intent-Driven Lifecycle) is a structured method for AI-assisted software development. It turns intent into reliable execution by treating context, specifications, tooling, and governance as first-class engineering artifacts.

Development stays **human-led**: AI accelerates execution, while engineers own the decisions, the reasoning, and the result. Under IDLC the engineer directs the work, AI executes it, and a human validates the outcome.

## Why it exists

For most of software's history the binding constraint was execution: humans wrote code line by line. AI removes much of that constraint - implementation is now fast and cheap. The bottleneck moves upstream, to the things AI cannot supply on its own: a clear statement of what to build, the context needed to build it correctly, and the judgment to confirm it was built right.

There's a second problem, and it's the one that actually motivated IDLC. Almost everyone who is good with AI today is good with it *alone* - on their own machine, with their own agents, inside their own ecosystem. Software delivery is a team sport. A single capable person can now generate a thousand or more lines of code a day, and nobody writes that code by hand anymore - each developer is effectively orchestrating their own sub-team of agents. So the classic alignment problem - two people thinking about the same feature in slightly different ways and producing code that doesn't quite fit together - gets multiplied across every developer and every agent they run. The whole industry is hitting this right now, and nobody has a clean, settled solution yet.

IDLC is our answer. It's a framework in the same sense Scrum and Kanban are frameworks: a shared way to think about the work and coordinate people and their agents, small enough to learn quickly, and technology-agnostic - the principles apply to whatever AI ecosystem and tool stack a team happens to use. And it's for everyone involved in delivery, well beyond engineers: QA, UX designers, business analysts, product and delivery managers, DevOps. The point is a common context, so whoever gets allocated to a project arrives already knowing *how the team is going to work*.

Two more things worth being explicit about. IDLC won't fit every project, and that's fine - even where teams don't practice it daily, it builds a shared mindset and vocabulary across the delivery organization, and where it *is* adopted it's meant to be tweaked to the project. And it's never "done": the AI landscape changes daily, and a shared baseline is precisely what makes new tools and practices evaluable ("here is what this adds on top of what we already do") - so improvements from every project are expected to flow back into the framework.

As an engineer, IDLC gives you guidance on how to turn intent into working software with AI - how to capture requirements, ground the agent in project context, review its plans before code is written, and validate the result - so your speed comes with traceability and coherence rather than comprehension debt.

*The full reasoning lives in the philosophy document (`docs/idlc_philosophy.md` in the template repo).*

## Why it matters

Without structure, AI-assisted work degrades in predictable ways, each through a concrete mechanism:

* **Comprehension debt** - code is generated faster than anyone understands it, so no one can confidently change, review, or defend it later.
* **Architectural drift** - independent sessions and agents make locally reasonable but globally inconsistent choices, and the system loses coherence.
* **Context collapse** - an AI's working memory is a finite attention window. Once a session ends or grows too long, the reasoning behind decisions is gone unless it was written down.
* **AI chaos** - without shared conventions, every engineer uses different prompts, tools, and patterns, and the inconsistency compounds across a team.

IDLC keeps these from accumulating: it makes intent explicit, holds context in durable files, records decisions permanently, and standardizes the workflow. AI hallucinations usually stem from gaps in context, governance, or clarity, which is precisely why structure addresses them.

## The shape of the framework

IDLC organizes work into five layers. The first three capture the *why*, *how*, and *what*; the last two are execution and the check on it.

* **Layer 1 - Intent (the why):** business goals, product requirements, user journeys, and the shared vocabulary (dictionary / ontology) that fixes the meaning of terms.
* **Layer 2 - Architecture (the how):** decisions, patterns, boundaries, and constraints, recorded as durable Architecture Decision Records (ADRs) that accumulate over the life of the project.
* **Layer 3 - Execution context (the what):** tickets, acceptance criteria, dependencies, and the prompts that translate intent into concrete units of work.
* **Layer 4 - AI-assisted build:** coding agents generate and automate against the context assembled in the layers above.
* **Layer 5 - Validation & governance:** human-led review, testing, security, and architectural-compliance checks that gate the output before it ships.

## IDLC components

IDLC has three working parts that fit together.

**Knowledge** is the project's externalized memory: the durable, version-controlled artifacts that hold intent, architecture decisions, research, plans, and the shared vocabulary. This is the context an AI reads before it works and updates after. It is what the five layers above are made of, persisted to disk and kept under version control.

**Workflow** is the defined sequence of steps that takes a unit of work from intent to shipped, validated code. Workflows are designed to utilize and support knowledge: each step reads from the knowledge base to ground its work, then writes back to it so the next step - and the next session - starts from richer context. The workflow is what keeps knowledge current; the knowledge is what makes the workflow reliable. Neither is useful alone.

**Operating Instructions** is the configuration the agent reads at the start of every session. In IDLC its purpose is to connect the agent to the other two parts: it points to where knowledge lives and requires the agent to load that context before acting and update it afterward, and it encodes the workflow - which commands to run, in what order. It also carries the project's standing standards for integrity, security, and conventions. This configuration is what makes knowledge and workflow apply on every session automatically, so the discipline holds without the engineer restating it each time.

Helixoid provides a template that scaffolds all three - a starting knowledge structure, a baseline workflow, and a rules file - as a foundation for teams to build on. Projects differ in domain, constraints, team shape, and risk profile, so both the knowledge base and the workflows are expected to be adjusted to fit the specific project. What stays constant across projects is the relationship between the three.

## Core principles

* **Treat AI as a managed engineer.** Give it specs, context, and review - the same discipline you would apply to a new team member.
* **Memory lives in files.** Context is externalized into version-controlled artifacts the AI reloads each session, so it survives resets and scales across agents.
* **Capture intent before implementation begins.**
* **Maintain a shared language.** Common terminology prevents AI from amplifying ambiguity across the team.
* **The engineer remains the owner.** Every line must be understood, defensible, and debuggable; iterating without understanding the output is out of scope for production work.
* **Validate by observable behavior** - tests and metrics.
* **Reset context often** - try keeping sessions short. The reset is a forcing function for documentation: if you know the session ends, you write things down before it does.

**What changes**

The engineer's role moves from writing code to directing it: setting intent, curating context, and reviewing plans and reasoning before execution. Reviewing logic becomes the core skill.

Just as important, IDLC is as much an organizational practice as a technical one. Its value comes from a team sharing the same language, decision trails, and workflow, so that what each engagement learns accumulates and stays available to the next.

## Limitations

* Bootstrap is Claude Code only for now.
* Bootstrap is built for conventional software dev; data engineering/ML differ in workflow and knowledge structure. The framework still applies, but no tailored template yet.
* Behavioral validation is the default; finance/pricing/risk also need inspection and reconciliation, so expect extra testing-workflow effort.
* Regulated environments need care over what data an agent can access.
* AI use must be approved by project management first.

## Next steps:

* Open the the IDLC template repository.
* Read its README in full.
* Copy the template to your project and make necessary adjustments.
