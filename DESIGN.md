# FreeSynergy Workflows - design

Status: the first version is a read-only view. What is not built says so (see CHECKLIST.md).

## What it is
A program in the FreeSynergy model (ADR 0076: procedures, the "how"). It is a pure description (CLAUDE.md section 12: no code, no own types, no copies): `program.toml` (the program file), `forms/workflows.toml` (the layout), `catalog/`, `packaging/`. The window is drawn by the forms host (`fs-starter`, `fs-forms-run`).

## What it shows
- The LIST of the workflows (form `rows@1.2.0` of the module `workflow`: name, title, step count, foreign count; search by name or title).
- For the chosen workflow its STEPS as cards (form `cards-in-columns@1.4.0`): one column per actor of the step, person / ai / machine / other; a card shows the step, its kind word, gate, bot seat and call.
- Nothing writes: the module `workflow` serves no write command, and the layout names none.

## Where the data lives
The workflows are objects (kinds `workflows` and `steps`) in the module `workflow` (repo fs-module-workflow). The 73 flow files of `fs-tool-release/workflows` are a transitional working copy that the module imports; the program never reads them. The old claim of this file (Serverless Workflow 1.0 as the standard of this program) no longer holds: the import of that format is the module's business (format package `fs-workflow-import-swf`), not the program's.

## Place of each part
| Part | Owner |
|---|---|
| Workflow, Step, checks, import | module `workflow` |
| Capability keys `workflow`, `workflow.list`, `workflow.get` | fs-kernel-interfaces (0.6.19) |
| Block `board`, `grid`, texts of the columns (`step.column.*`) | fs-components, module `workflow` |
| Window, menus, help | the forms host (Scaffold) |
| This program | the choice of the forms and the words around them |

## Rules that apply to every FreeSynergy program
- One program, one interface (ADR 0050); commands with `supported` (ADR 0066); capabilities (ADR 0068).
- Layers are separate (ADR 0074): the program delivers a description, a frontend arranges, a style styles. No colors, spacing or fonts here.
- Shared words (`common.*`), icons (freedesktop names) and media exist once and are referred to by name (define once, refer everywhere). No icon is drawn or stored here.
- Own data stays in the module's store; this program stores none.

## Related decisions
ADR 0076; ADR 0074; ADR 0096 (programs are a blueprint plus a forms description); ADR 0099. All decisions: [fs-documentation](https://github.com/FreeSynergy/fs-documentation).

## Open
See CHECKLIST.md: write forms (create, change), the run view, the workflow editor, per-user views, the steps graph.
