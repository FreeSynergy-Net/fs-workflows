# fs-workflows: forms description of the frontend

**One frontend: `workflows.toml`** (id `workflows`, start frontend). A description, never code: names of blocks, slots, fields, forms and words. It is the **import form**; the description lives as data in `forms.db`.

| What | Block | Source | Form of the module `workflow` |
|---|---|---|---|
| the list of the workflows (side) | `grid` | 2, type `Workflow`, no scope key (empty scope) | `rows@1.2.0` |
| the step cards of the chosen workflow (main) | `board` | 1, type `Step`, scope `workflow:{selected-list}` | `cards-in-columns@1.4.0` |
| one workflow: title, summary, old names, counts (beside the cards, main) | `detail-page` | 3, type `Workflow`, scope `single-record` (id of the row chosen in the list) | `single-record@1.3.0` |

The row id of the list is the workflow name, so `{selected-list}` is the name the module wants after `workflow:`. The columns are the module's four (person, ai, machine, other; channel `column`, label `columnLabel`, words `step.column.*`). The four card facts are `kindWord`, `gate`, `botSeat`, `call`; the title is `step`.

**Read only:** no menu entry, action or binding names a write key; the module has none. The block `board` of the host draws a "+ Karte hinzufuegen" row even where nothing is bound (seen in the picture of 14.12.2026); it does nothing here. Card: host.

Format: layout format 3 (`schema = 3`) of `fs-forms-exchange`; range spelling `name@>=a.b.c, <d.e.f`. Modelled on `fs-tasks/forms/board.toml`.

## Checked and not checked
Checked: `fs-blueprint check` and `check --drift` (0 errors; with a local copy of the catalog that knows the capability and the module `workflow`, see CHANGELOG), `fs-starter --check-system --description forms/workflows.toml` (the layout is read: `ok program-checked`), a picture with `--sample-data` (the window opens, the list and the cards draw).
Not checked: the layout against the REAL module (the installed starter does not know the capability keys of fs-kernel-interfaces 0.6.19 yet: `command-capability-unknown`); the picture shows generic sample data, not workflows.
