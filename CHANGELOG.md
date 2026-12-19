# Changelog

## 0.0.1 - 19.12.2026

Working version, only lightly tested, may change. Read only; not tried in a window yet (the board draws "+ add card" although nothing is bound).

### English
- Needs `fs-starter >= 0.14.0` (was 0.0.25), the module `workflow` 0.0.1 (the first tag of fs-module-workflow) and the forms rows 1.1.0, single-record 1.3.0, cards-in-columns 1.4.0.
- CI callers and `[ci] release` follow fs-tool-release 55aca0ac; the generated files are regenerated.
- The flow files are NOT installed by this package: the list stays empty (and says why) until the flows package (noarch set of fs-tool-release/workflows) is installed.

### English
- fs-workflows is now a data package: a read-only view of the workflows of the module `workflow` (a list, and the steps of the chosen workflow as cards in the columns person, AI, machine, other). Manifest `scaffold.toml`, layout `forms/workflows.toml`, settings entry, texts (en, de), packaging (desktop file, layout file, frontend metainfo), CI callers (check, windows, release; fs-tool-release `87cf0b0168075e12fc3f75f90c9d0aca32e23024`).
- Replaced: the old claim in DESIGN.md (Serverless Workflow 1.0, no code, "workflow view as a building block"). The import of that format is the module's business.
- Requires the module `workflow` 0.0.1 (not tagged yet; main 6a9a9861) and `fs-starter >= 0.0.25`.
- Checked with a local copy of the blueprint catalog that adds the capability `workflow` and the module `workflow` (the shipped catalog of fs-tool-release does not know them yet: errors `capability-unknown`, `module-unknown`). The contract id in `scaffold.toml` is a placeholder (CHECKLIST.md).
- Written with AI help (Claude).
