# opencode-sdk

MoonBit SDK (`totto2727/opencode-sdk`) for running `opencode run --format json` (`src/cli`) and managing native `opencode serve` processes (`src/server`).

## Scope and rules

- `src/cli` delegates child-process lifecycle and JSONL transport to `totto2727/agent-core-sdk/cli` (`specs/cli-session-lifecycle.fsl`); `src/server` managed process lifecycle is specified in `specs/server-lifecycle.fsl`.
- `src/cli` is target-neutral (`+wasm+native`, preferred `wasm`); `src/server` is native-only and does not share CLI types or provide an HTTP client.
- The `TaskGroup` passed to `create_opencode_server` must outlive the returned `Server`; call `Server::close` inside the task-group body on success and failure.
- Keep provider-specific private code in `internal_*.mbt` (without repeating `opencode`) and suffix internal private symbols with `_`. Keep public API symbols provider-neutral with no compatibility shims.
- Prefer typed `Lens` constructors (including `custom` for `FromJson`/`ToJson`); document any raw `Lens[Json]` next to its declaration.
- Keep root `README.mbt.md` physical with `README.md -> README.mbt.md`; package READMEs live at `src/cli/README.mbt.md` and `src/server/README.mbt.md` without aliases. Document public symbols with `///` comments.

## Commands

Run from the repository root inside `nix develop` (or `nix develop .#ci` for OpenCode CLI/server process tests):

- `moon check` / `moon test` / `moon build` — Check, test, and build the preferred `wasm` target.
- `moon check src/cli && moon test src/cli` — Validate the CLI package.
- `moon check --target native src/server && moon test --target native src/server` — Validate the native Server package.
- `moon -C /tmp check "$PWD/README.mbt.md"` — Validate the standalone root README externally.
- `moon package --list` — Confirm published package files.
