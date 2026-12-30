# Working on Jem

Read the [README](README.md), check `git status` and preserve local edits.

- Keep editing state on the UI thread. Preserve unsaved buffers and reject
  stale worker replies. Native editing must keep working in `--safe-mode`.
- Recheck each worktree before a Git write. Pass paths and arguments literally.
- Load only trusted settings or explicitly evaluated code. Send automated
  input only to a private jway display.

Use `jihoop fetch --locked` for missing pins. For editing and buffer state,
run `jihoop test --offline editor/unicode buffers/state`.
Leave full suites to CI. Push only when authorized. Monitor CI only on request.

Use the relevant section of [AGENTS-full.md](AGENTS-full.md) for
[editing and sessions](AGENTS-full.md#editing-and-sessions),
[workers and Git](AGENTS-full.md#workers-and-git),
[focused checks](AGENTS-full.md#focused-checks),
[shared tools](AGENTS-full.md#shared-tools)
or [tests and CI](AGENTS-full.md#tests-and-ci).
