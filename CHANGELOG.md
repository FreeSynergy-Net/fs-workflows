# Changelog

## Unreleased

- The program is read from the hand-written `program.toml` (fsp/1): `scaffold.toml`, `packaging/layout/`, the Windows and release callers are gone; `check.yml` runs the docs-only gates (blueprint off); the module need is the released module workflow, `>=0.4.2, <0.5.0`. The icon name `workflow` is a first choice: check it against the icon set. (AI-assisted by Claude Sonnet 5.5)
- The frontend file `forms/workflows.toml` takes the fsf/1 header (`format`, `name`; the retired runner key `exec` and the keys `schema`/`kind` are gone): the same frontend, read by the frontend file reader; no change of the body. (AI-assisted by Claude Sonnet 5.5)

## 0.0.2 - 22.12.2026

### English
- 0.0.1 was tagged but its release run failed (the pinned blueprint of that release did not know the module and the capability `workflow`): the first released version is 0.0.2. The CI callers and the generated files are pinned to fs-tool-release f99a18f2 (pin round 9).
- Working version, only lightly tested, may change.
- fs-workflows is now a data package: a read-only view of the workflows of the module `workflow` (a list, and the steps of the chosen workflow as cards in the columns person, AI, machine, other). Manifest `scaffold.toml`, layout `forms/workflows.toml`, settings entry, texts (en, de), packaging (desktop file, layout file, frontend metainfo), CI callers (check, windows, release; fs-tool-release `87cf0b0168075e12fc3f75f90c9d0aca32e23024`).
- Replaced: the old claim in DESIGN.md (Serverless Workflow 1.0, no code, "workflow view as a building block"). The import of that format is the module's business.
- Requires the module `workflow` 0.3.0 or newer (the list is `rows@1.2.0` with the read-only values family and status) and `fs-starter >= 0.0.25`.
- The shipped blueprint catalog of fs-tool-release knows the capability `workflow` and the module `workflow`. The contract id in `scaffold.toml` is a placeholder (CHECKLIST.md).
- Written with AI help (Claude).
