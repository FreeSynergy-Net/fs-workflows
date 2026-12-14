# CLAUDE.md - fs-workflows

## What is this?
FreeSynergy Workflows: Visible, runnable procedures: how things are done, step by step, with an actor (human, AI or machine) per step. A data package: a read-only view of the workflows of the module `workflow` (list and step cards). **No code, ever** in this repo (project rule: a program is a description); code belongs in the module `workflow` (fs-module-workflow).

## Rules
- Language in files: **English**. Language in chat: **German**.
- Decisions live in [fs-documentation](https://github.com/FreeSynergy/fs-documentation) (`conventions/decisions/`); the
  conventions of the project are the rules for this repository too (the folder `conventions/` is reserved for a copy/link).
- Standards first (see DESIGN.md); where none exists, write one and publish it as a proposal.
- Official documentation is always current; design patterns and interfaces always.
- No code here. A missing function is finished in the module `workflow`, never in this program.
- Pictures first for every frontend; the picture command is `fs-starter --description forms/workflows.toml --sample-data --picture FILE.png`.
