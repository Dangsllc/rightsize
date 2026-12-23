# AGENTS.md — Rightsize

Public Apache-2.0 benchmark harness for compliance AI (`packages/rightsize-core`, `packages/rightsize-pack-compliance`, `packages/rightsize-reference-systems`, `spec/`, `data/`, `configs/`, `plugins/rightsize/`). See `README.md` for architecture and CLI usage.

## Verification Commands

- `uv run rightsize data check` — verify the committed dataset.
- `uv run pytest -q tests/guards` — run public-boundary, held-out, plugin-manifest, published-results, and spec-drift guards before pushing.
- `uv run pytest -q` — run the full test suite.

## Guardrails

- **Public repository boundary:** Never commit confidential target configs, local Workbench configs (`/configs/systems/local/`), `.env` files, personal filesystem paths, or held-out data. Always ensure `tests/guards` passes before pushing.
- **Held-out safety:** Third-party systems must never receive held-out splits (`trusted: true` is required).
- **Plugin & skill discovery:** Keep `plugins/rightsize/skills/` wired via both `.agents/skills.json` and `.claude-plugin/marketplace.json`, and verify with `tests/guards/test_plugin_manifest.py`.
- **Concurrent sessions:** Check `git status` before modifying files; use a linked git worktree under `.worktrees/<task>` when another session is active.
