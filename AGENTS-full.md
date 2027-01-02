# Jem development guide

## Editing and sessions

The UI thread owns the window, gap buffer, cursor, selection and undo
history. Use gui for input and rendering and tui for cluster boundaries
and column widths. Display `Preedit` temporarily and insert each `Commit`
once. Keep preedit outside undo history. Preserve original UTF-8 and line
endings through movement, search, edits and saves.

- Give each buffer a stable ID and arena in [workspace.jhp](src/workspace.jhp).
  Revisit open paths without replacing unsaved edits. Treat image buffers
  as read-only. Before saving, check for external changes and refuse unsafe
  replacements. See [Editing](README.md#editing) for file limits.
- Jem owns tabs, focus and panel layout. jterm owns PTYs, VT decoding and
  cells. Poll hidden sessions and close each session before releasing its
  arena. Cancel pending pastes on a switch and discard retired replies.
- Keep commands and key bindings in [extensions/](extensions/) where
  practical. Preserve native editing and terminals in `--safe-mode` with
  extensions and LSP off. Evaluate only trusted user settings and explicitly
  selected code. Keep the old keymap if a reload fails.

## Workers and Git

Send bounded snapshots through [extensions.jhp](src/extensions.jhp). Apply
an edit or launch a terminal only while the active buffer ID, version,
cursor and selection still match. Pass arguments separately. Keep extension
execution and pipe waits off the UI thread.

Keep [LSP](src/lsp.jhp) framing and JSON parsing in the background. Publish
bounded results for the UI to sample. Avoid scheduling a redraw for every
notification. Discard stale replies and incomplete reference lists. Keep
language servers and highlighting for other languages in optional extensions.

Run Git and comparisons on the [Git worker](src/git/). Treat raw paths as
literal arguments. Retain the reviewed snapshot through completion. Recheck
each worktree before writing, including the content for staging and the
destination for pushes. Keep commit and push separate. Test writes only
in temporary repositories with local bare remotes. See
[Git workspace](README.md#git-workspace).

## Focused checks

Use `jihoop build --offline` after fetching the lock. From this checkout,
`out/jem --check-config examples/init.jhp` executes the example's top-level
code without opening a window. Use this only for trusted configuration.

| Change | Cases |
| --- | --- |
| Clusters, search, undo and saves | `editor/unicode`, `editor/search`, `editor/history`, `editor/disk` |
| Buffer identity and files | `buffers/state`, `buffers/paths`, `buffers/close`, `buffers/picker`, `buffers/identity`, `buffers/save` |
| Commands and replies | `input/config`, `extensions/evaluate`, `extensions/buffers`, `extensions/terminal` |
| Modes, hooks, live panels and source styles | `modes`, `panels`, `faces` |
| File tree and rendered Markdown | `explorer`, `markdown` |
| Stale edits, reload and cancellation | `extensions/live`, `extensions/limits` |
| LSP navigation and edits | `lsp/navigation`, `lsp/selection_changes`, `rename/stale`, `extensions/quickfix` |
| Git discovery and comparisons | `git/discover`, `git/preview`, `git/checkpoint`, `git/index` |
| Git writes and failures | `git/literal`, `git/guard`, `git/retry`, `git/upstream`, `git/batch` |
| Streams, shutdown and bursts | `workers/fragments`, `workers/shutdown`, `workers/flood`, `workers/large` |

### Private display checks

Send automated input only to a private jway display. Check the
[prerequisites](README.md#focused-verification) for jway, jterm and Vulkan.

- Use `display/edit`, `display/scratch`, `display/highlight` and `display/live`
  for IME, clipboard, saving, highlighting and command changes. Use
  `stress/responsive` with both workers busy. The `git_ui` group covers
  review, message editing, publishing and background refresh.
- Use `explorer_ui`, `markdown_ui`, `outline_ui` and `faces_ui` for the
  sidebar, preview, live document outline and source styles.
- Use `workspace/files`, `workspace/terminal`, `workspace/panel` and
  `workspace/example` for visible workflows. Select `workspace/program`,
  `workspace/sessions`, `workspace/limit` or `workspace/unavailable` for
  argument boundaries, session lifetime and launch failures.
- Use `workspace/picker` for the embedded switcher and `workspace/composition`
  for IME input across editor, terminal and picker on the same display.

## Shared tools

Look for problems in dependencies even when only this project shows them.
When you copy a helper, rely on a private API, pack typed values into an
integer or rebuild arguments as text, reduce the problem to a small example.
Check the public API, the revision in use and other callers. Prefer an
existing operation and improve its examples if it was hard to find.

If Backspace splits a visible character, check `src/unicode.jhp` in tui.
Test `unit/unicode` there, then repeat `editor/unicode` here against the
selected revision. Cursor placement and undo policy stay in Jem.

Fix shared behavior in the component that owns it. Use the smallest useful
change here and test both the owner and the original workflow, including
boundaries and failures. Remove obsolete workarounds. If an upstream fix
is out of scope or its source is unavailable, report the reproducer, impact,
paths, proposed fix and when any remaining workaround can go.

Treat `.jihoop/deps` as a cache. Edit the source checkout. From the consumer
use `jihoop path NAME` to check resolution and `jihoop fetch --local NAME DIR`
to fetch a locked commit. Use `jihoop update NAME --local DIR` to select a
new local commit when intended. Verify the revision before testing.

## Tests and CI

Keep the entry, dependencies and resources in [project.jhp](project.jhp),
targets in [build.jhp](build.jhp) and repeatable jobs in [ci.jhp](ci.jhp).
Write scripts and helpers in Jihoop. Use `std.task` with separate arguments.
Register one file per topic with `pub import` in `tests/main.jhp` or use
`tests/optional.jhp` for groups that need extra tools. Use `std.testing` and
put shared helpers under `testing/`. Do not add private runners.

Give each `pub fn test_name` a stable ID, a short behavior description and
an observable expectation. Use `jihoop test --groups`, `jihoop test --list`
and `jihoop test --show GROUP/CASE` to choose cases. Run each new case by
ID and its group when relevant. Check affected script modes and arguments.
Write guides, default docs and examples in English. Put Korean translations
in `*.ko.md` or `docs/ko/`. Test behavior independently of each edition's
examples. Check changed links, examples and workflow commands.

In each checkout, read the README and local instructions, check Git status
and preserve local work. Reuse valid caches. Leave full suites,
installation sweeps and unrelated optional checks to CI unless requested
or needed to reproduce a failure. Push commits or tags only when authorized.
Report the commit or tag, local results and an Actions link. Leave CI,
deployments and releases running unless asked to monitor them.
