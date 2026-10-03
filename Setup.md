---
title: Setup and Installation
---
# Prerequisites

- Complete Anthropic Claude Code course: https://anthropic.skilljar.com/claude-code-in-action
- Install `claude`: https://code.claude.com/docs/en/quickstart

# Simple Setup

To get started with IDLC in your codebase, you need `CLAUDE.md` and `.claude` to be present in the root of the repository.

You can copy-paste `.claude` from the `idlc-template` repository into your project's folder to get started.

`CLAUDE.md` preferably is tailored specifically for your project needs, but you can use `CLAUDE.md` from `idlc-template` repository as a starting point. See [[IDLC Knowledge System - Beyond Vibe Coding|IDLC-Knowledge-System]] for advice on how to build your `CLAUDE.md`.

# Advanced setup

More advanced setup keeps knowledge, prompts and skills separately from your project's codebase.

- Create a separate repository that will contain `.claude`, `CLAUDE.md`, `knowledge` and other AI-related information for your codebase.
- Create symlinks to link these files into your repository.
  - Tools you can use for symlinking: [GNU Stow](https://www.gnu.org/software/stow/), [lnko](https://github.com/luanvil/lnko), [Dotter](https://github.com/SuperCuber/dotter), [pmSynapse](https://github.com/HelixoidLLC/pmsynapse/releases/), or manually.
- Either use `.gitignore` to ignore Claude-related files, or `.git/info/exclude` as a non-commited alternative.