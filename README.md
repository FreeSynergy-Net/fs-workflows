# FreeSynergy Workflows

Shows the workflows of FreeSynergy, read only: a list of the workflows, and for the chosen one its steps as cards in columns (person, AI, machine, other).

This repository is a data package (a program that is only a description, CLAUDE.md section 12 of the project): a manifest, a forms description, texts and packaging. It holds no code. The workflows and their steps are owned by the module `workflow` ([fs-module-workflow](https://github.com/FreeSynergy-Net/fs-module-workflow)); this program asks that module for them and draws what it gets.

- Needs: the module `workflow` 0.0.1 or newer (forms `rows@1.1.0`, `single-record@1.3.0`, `cards-in-columns@1.4.0`; commands `workflow.list`, `workflow.get`).
- No `workflows.capnp` exists by design: the module serves forms, not a Cap'n Proto contract; the contract id in `scaffold.toml` is only a placeholder the blueprint check demands.
- Read only: there is no button that creates, changes, deletes or runs a workflow; the module has no such command yet.
- Layout: [forms/workflows.toml](forms/workflows.toml), described in [forms/README.md](forms/README.md). Design: [DESIGN.md](DESIGN.md). Open work: [CHECKLIST.md](CHECKLIST.md).
- Written with AI help (Claude).

Part of [FreeSynergy](https://github.com/FreeSynergy-Net). Place in the model: [ADR 0076](https://github.com/FreeSynergy-Net/fs-documentation/blob/main/conventions/decisions/0076-grundmodell.md).

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
