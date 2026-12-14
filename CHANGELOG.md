# Changelog

## Unreleased (0.0.1)

### English
- fs-workflows is now a data package: a read-only view of the workflows of the module `workflow` (a list, and the steps of the chosen workflow as cards in the columns person, AI, machine, other). Manifest `scaffold.toml`, layout `forms/workflows.toml`, settings entry, texts (en, de), packaging (desktop file, layout file, frontend metainfo), CI callers (check, windows, release; fs-tool-release `87cf0b0168075e12fc3f75f90c9d0aca32e23024`).
- Replaced: the old claim in DESIGN.md (Serverless Workflow 1.0, no code, "workflow view as a building block"). The import of that format is the module's business.
- Requires the module `workflow` 0.0.1 (not tagged yet; main 6a9a9861) and `fs-starter >= 0.0.25`.
- Checked with a local copy of the blueprint catalog that adds the capability `workflow` and the module `workflow` (the shipped catalog of fs-tool-release does not know them yet: errors `capability-unknown`, `module-unknown`). The contract id in `scaffold.toml` is a placeholder (CHECKLIST.md).
- Written with AI help (Claude).
