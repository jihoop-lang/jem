# Extend Jem with Jihoop

## Set up the commands

Jem 0.12.0 keeps the typed callbacks introduced in 0.4.0. If you are
upgrading from an earlier version, port your commands to
`fn(*Context) -> Reply` and register them with
`command(jem, name, callback)`. Use Jihoop main to run them.

Save trusted Jihoop code in `$XDG_CONFIG_HOME/jem/init.jhp` (default
`~/.config/jem/init.jhp`) and press **F5**. To try a temporary change,
select the code and press **Ctrl+Enter**. With no selection, Jem evaluates
the current line. It never looks for a project-local init file.

**F5** also reloads the [editor theme](appearance.md). Use **Alt+X** →
`reload-theme` to update only the static layout and colors.

Jem imports its [extension API](../extensions/api.jhp) and supplies `jem`,
the registry of commands and key bindings. Try this configuration.

```jihoop
command(jem, "shout", fn c => invoke(c, "uppercase", format(c.mem, f"{c.text}!")))
command(jem, "line-number", fn c => insert(format(c.mem, c.line)))
command(jem, "location", fn c => message(c.path))
bind(jem, "C-b", "shout")
bind(jem, "M-t", "toggle-terminal-panel")
bind(jem, "M-s", "save-all-buffers")
command(jem, "build", fn c => terminal(c, [c.compiler, "build", "--offline"]))
bind(jem, "M-r", "build")
```

Select `hello` in a scratch buffer and press **Ctrl+B**. Expect `HELLO!`.
Undo with **Ctrl+Z**. Press **F5** to discard a temporary configuration.

To check [the full example](@/init.jhp) from a checkout without opening a
window, run `out/jem --check-config examples/init.jhp`. This command executes
the file's top-level code to validate the registrations. It skips your
usual init file and does not call the registered commands. Only load code
you trust. It runs with your user permissions.

Jihoop checks callback code when you load the configuration. A line or
selection can be empty, so check `c.text.len > 0` before reading its first
byte with `c.text[0]`. If compilation fails on reload, Jem keeps your previous
key bindings.

## Arguments and context

A callback takes a `*Context` and returns a `Reply`. For a longer command,
write `fn my_command(c: *Context) -> Reply { ... }` and pass its name to
`command(jem, "my-command", my_command)`.

- `c.text` contains the exact selection or the current line without its LF
  or CRLF. `c.newline` is the line break Enter would insert. The default
  `duplicate-line` command uses it when the selection has no final line break.
  `edit(text)` replaces that range. `insert(text)` inserts at the cursor
  or replaces the selection. `message(text)` displays a notice.
- `c.path`, `c.line`, `c.selected` and `c.modified` describe the snapshot.
  Lines start at 1. `c.buffer_id` survives a rename or Save As. Format text
  with `format(c.mem, ...)`. Its storage lasts through the command reply.
- `invoke(c, name, text)` runs another registered command with new input.
  `terminal(c, argv)` requests a new terminal and opens a panel when space
  permits. Pass up to 128 separate strings including the executable. NUL
  bytes are rejected. The arguments are literal, with no shell expansion.
  `c.compiler` is the Jihoop executable used to load the extension.

Bind built-in or extension commands to `C-`, `C-S-` or `M-` followed by
a lowercase ASCII letter. `M-x`, `C-p` and `C-g` are reserved. Later
bindings to the same key take precedence. See the [defaults](../extensions/defaults.jhp).

## Modes, key sequences and hooks

Try [the writing example](@/writing.jhp) alongside
[notes.md](@/notes.md). Check the example with
`out/jem --check-config examples/writing.jhp`. Then open the two files,
select the entire example, press **Ctrl+Enter** and switch to the notes.
Press **Alt+M**, release it and press **Alt+T** for a list of unfinished
tasks. **Alt+M** then **Alt+P** toggles the preview. Save to see a task count.

```jihoop
mode(jem, "markdown", [".mdown"])
bind_mode(jem, "markdown", "M-m M-o", "markdown-outline")
on_mode(jem, "markdown", "file-opened", "show-markdown-preview")
command(jem, "saved-line", fn c => message(format(c.mem, f"Saved at line {c.line}")))
on_mode(jem, "markdown", "after-save", "saved-line")
```

The built-in modes are `markdown` for `.md` and `.markdown`, `jihoop` for
`.jhp` and `text` otherwise. Mode detection uses the longest matching
suffix, ignoring ASCII case. The last declaration wins a tie. A mode-local
binding takes precedence over a global one, including all continuations of
the first key. Both `bind` and `bind_mode` accept one or two strokes. The
status bar lists continuations. Cancel with **Esc** or **Ctrl+G**.

Use `on(jem, event, name)` for all modes or `on_mode` to restrict a hook
to one mode. Use a named extension command or one of the built-in view
commands `show-markdown-preview`, `hide-markdown-preview`, `show-file-explorer`
and `hide-file-explorer`. For example, the configuration above opens the
preview once per Markdown file. If you close it, switching tabs keeps it closed.

| Event | When it runs |
| --- | --- |
| `file-opened` | The first time a named text buffer is active with extensions ready |
| `buffer-enter` | After selecting a text tab, changing the file path with Save As or loading a configuration successfully |
| `after-save` | After a successful write of the active text tab, including Save As and Save All |
| `after-change` | Once the active text buffer has gone 150 ms without another edit, including undo and redo |

Jem coalesces pending events for the active tab and runs handlers in order
when the editor is ready. Switching tabs retires pending work. Hooks can
return messages, styles and panels. Only `file-opened`, `buffer-enter` and
`after-save` can also return edits. Jem rejects terminal requests from hooks.
The configuration itself runs with your user permissions.

Use `off` or `off_mode` with the same arguments as `on` or `on_mode` to remove
a hook. To turn off automatic Markdown colors, remove `"markdown-highlight"`
from both `"buffer-enter"` and `"after-change"` in the `"markdown"` mode.

## Mark text in a custom mode

This example highlights each `TODO` in a `.memo` file. Try typing
`한글 TODO`, then undo. Styles leave the text, cursor and undo history intact.

```jihoop
import std.text as memo_text
fn mark_tasks(c: *Context) -> Reply {
    var marks = faces.styles(c.mem)
    let source = c.text
    for i, ch in source {
        if faces.full(&marks) { break }
        if ch == 'T' && memo_text.starts_with(source[i..], "TODO") {
            faces.span(&marks, i, i + 4, faces.Task)
        }
    }
    faces.apply(&marks)
}
mode(jem, "memo", [".memo"])
buffer_command(jem, "mark-tasks", mark_tasks)
on_mode(jem, "memo", "buffer-enter", "mark-tasks")
on_mode(jem, "memo", "after-change", "mark-tasks")
```

A reply replaces the previous styles for that buffer. An empty reply clears
them. Use ordered, non-overlapping UTF-8 byte ranges with an exclusive end.
Keep CRLF together. Jem draws the whole character cluster using the style
at its first byte. Built-in Jihoop token colors take precedence.

Use `faces.full` to stop at 7,281 ranges. The available styles are `Title`,
`Strong`, `Emphasis`, `Muted`, `Keyword`, `Literal`, `Link`, `Strike`, `Quote`,
`Task` and `Checked`. For an example that walks a syntax tree, see the
[Markdown highlighter](../extensions/markdown_faces.jhp).

## Whole buffers and navigation panels

Use `buffer_command(jem, name, callback)` to receive the whole unsaved
buffer in `c.text`. Then `edit` replaces the full snapshot in one undo step.
`insert` still acts at the cursor or selection. The worker provides
`markdown.parse(c.mem, c.text)` for navigating the document tree.

- `c.point`, `c.mark` and `c.start` are zero-based UTF-8 byte offsets in the
  buffer for the cursor, selection anchor and beginning of `c.text`.
  Both bytes of CRLF count. `c.version` is the document revision.
- `c.mode` names the active file mode. `c.event` is the hook name or an
  empty string for a direct invocation.
- Create `var p = panel(c.mem, "Bookmarks")`, call
  `row(&p, label, depth, offset)` for each target and return `show(&p)`.
  Use nonempty single-line UTF-8 labels without control characters.
  Depth runs from 0 to 32. Each target must be a valid cursor position.
  A stale panel cannot jump until refreshed.
- Return `show_live(&p)` for an automatically updating panel. After 220 ms
  without an edit, Jem runs its command again with `c.event` set to
  `"panel-refresh"`. A refresh can update the list without changing the
  buffer or taking keyboard focus. Close the panel to stop updates.

## Move the cursor and edit a range

Start with no selection and try these commands with **Alt+X**. The first
selects the current line. The second jumps to the beginning of the buffer.
The third adds a quote marker before the current line or selection.

```jihoop
command(jem, "select-line", fn c => select_range(c, c.start, c.start + c.text.len))
buffer_command(jem, "start-of-notes", fn c => jump_to(c, 0))
command(jem, "quote-line", fn c => replace_range(c, c.start, c.start, "> "))
```

Use absolute UTF-8 byte offsets. `select_range(c, mark, point)` places the
cursor at the second position, which may precede the first. `jump_to(c, point)`
clears the selection. Both record a jump for **Alt+Left** and **Alt+Right**.

`replace_range(c, start, end, text)` replaces `[start, end)` within the input
snapshot. An empty range inserts text. The cursor and selection follow
the original text, moving to the start if it was replaced. Undo restores
both. The replacement can contain up to 65,528 bytes.

Jem accepts these replies only for explicit commands. It rejects offsets
inside a character cluster or CRLF, and stale replies after edits or
selection changes. See the [Markdown commands](../extensions/outline.jhp)
for a complete example.

## Reload the keymap

Jem starts a fresh `jihoop run --offline -` child with the defaults,
user settings and any selected code. A successful load replaces the prior
state. A failed load leaves the old keymap available. The status dot at
the bottom left is gold during a job, green when ready and gray without
a worker. Safe mode hides it.

Jem runs one command at a time and accepts 128 registrations in total,
including defaults, keys, suffixes and hooks. Names contain 1 to 80 printable
non-space ASCII bytes. The init file, ordinary command input and replies
each fit in 64 KiB. Whole-buffer commands can receive and return up to
8 MiB of editable text. Panels, styles, messages and terminal arguments
keep the 64 KiB limit. Jem can queue one explicit command behind a
background hook or panel refresh. It drops the command if the tab, path,
text or selection changes before it runs. **Ctrl+G** cancels
a busy command. After cancellation or a three-second timeout, reload with
**F5**.
