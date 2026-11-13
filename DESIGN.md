# FreeSynergy Workflows - design (draft)

Status: draft, no code. Everything here is a plan; what is not built says so.

## Place in the model (ADR 0076)
Procedures (the 'how'). Goals are in fs-tasks, procedures here: a procedure can create tasks for human steps, a task can point to a procedure.

## Standards
Serverless Workflow 1.0 (YAML, FS profile with `freesynergy.net:*` extensions); ValueFlows `Recipe`/`Process`.

## Facets
A workflow view is a building block every program can show ("what can be done here"), built from the program manifest (ADR 0074, 0076 section 2). The more programs are installed, the more procedures are possible.

## Rules that apply to every FreeSynergy program
- One program, one interface (ADR 0050); commands with `supported` (ADR 0066); capabilities (ADR 0068).
- One manifest (actions, objects, attributes) produces menus, workflow building blocks, REST (OpenAPI), MCP tools and the
  catalog entry (ADR 0076 section 2).
- Layers are separate (ADR 0074): the program delivers functions and data, a frontend arranges, a style styles; motion and
  sound are their own layers. No colors, spacing or fonts in the program.
- Every program ships a default frontend and has at least two frontends in the end.
- Own data stays in the person's own data folder; sync and storage follow fs-objects and fs-files.

## Related decisions
ADR 0076; ADR 0074 (manifest, layers); ADR 0066 (commands). All decisions: [fs-documentation](https://github.com/FreeSynergy/fs-documentation).

## Open
Everything: first design round, interface (Cap'n Proto) and manifest, first frontend (pictures first).
