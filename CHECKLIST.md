# Open work - fs-workflows

Open items for this repo (CLAUDE.md section 6). Tick the existing line in the commit that does the work.

- [ ] 14.12. blueprint catalog (`fs-tool-release/crates/fs-blueprint/catalog/fs.toml`) lacks the capability `workflow` and the module `workflow`: `fs-blueprint check` of this repo is red (`capability-unknown`, `module-unknown`) until both are added (needs fs-kernel-interfaces 0.6.19 and a tag of fs-module-workflow)
- [ ] 14.12. `[contract] id` in scaffold.toml is a name-derived placeholder: the blueprint check demands an id, but no `workflows.capnp` exists by design (forms, no contract); drop it when the blueprint allows a program without a contract (fs-tool-release card)
- [x] 14.12. module floor `workflow` 0.0.1: raise to the first tag of fs-module-workflow and add the tag to the catalog; pins `[ci] release` and the CI callers follow the fs-tool-release pin of the day Done 19.12.2026: floor = the tag 0.0.1; pins on 55aca0ac.
- [ ] 14.12. verify with the REAL module: the installed fs-starter 0.0.25 refuses the module (`command-capability-unknown`, keys of fs-kernel-interfaces 0.6.19); re-run `fs-starter --check-system --description forms/workflows.toml` with a starter that knows them, then the picture with the real flows (`fs-workflow-service --sources ...`) 19.12.2026: starter_min is now 0.14.0; still to be run with the released module and starter.
- [x] 14.12. the list is a permanent `grid` (rows form), not a dropdown: all workflows are visible (done 14.12.; user complaint that only one shows)
- [ ] 14.12. bind the `grid` columns name, title, step count, foreign count and the search by name when the host binds them (fs-forms-run card); not checked in a window yet
- [ ] 14.12. place `single-record@1.3.0` (one workflow: title, summary, old names, counts) beside the cards
- [ ] 14.12. the block `board` draws "+ Karte hinzufuegen" (add card) although nothing is bound; hide it for a read-only source (host card)
- [ ] 14.12. shared words: no `common.*` set exists yet; when it does, use it for the standard words and keep only `workflows-*` here
- [ ] 14.12. icons: the package names no icon yet; add the freedesktop name (e.g. `view-list-details`) in scaffold.toml when the blueprint takes an icon key and fs-icons offers it
- [ ] 14.12. sample data: `[sample]` is the generic generator (seed), pictures show lorem words; use the module's three sample flows (`fs-workflow-service --sample`) when the host can take a fixed set
- [ ] 14.12. write forms (create, change, delete a workflow or step): later, when the module has the commands (edit slice, drafts and accept)
- [ ] 14.12. run view (what runs, state, trail): later, with the runner of the module (own full security review first)
- [ ] 14.12. workflow editor and the steps graph (node editor): later
- [ ] 14.12. per-user views (which workflows a person may see): later, with the module's rights
- [ ] 14.12. the flow files package (73 files to `/usr/share/freesynergy/workflows`) and the launcher `fs-workflows` are not part of this repo (C1); check the desktop entry `Exec=fs-workflows` against it 19.12.2026: `fs-blueprint package set workflows` exists (sets.list + stage.sh); needs its own set repo (strategy creates it); the first working version ships without it.
- [ ] 14.12. NOT verified: the window in a real session with the installed package (`dnf install`, `fs-workflows`); only the picture of the description with sample data was drawn
