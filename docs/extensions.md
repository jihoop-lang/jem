# Extend Jem with Jihoop

## Set up the commands

Jem 0.8.0 keeps the typed callbacks introduced in 0.4.0. If you are
upgrading from an earlier version, port your commands to
`fn(*Context) -> Reply` and register them with
`command(jem, name, callback)`. Use Jihoop 0.26.0 or later to run them.

Save trusted Jihoop code in `$XDG_CONFIG_HOME/jem/init.jhp` (default
`~/.config/jem/init.jhp`) and press **F5**. To try a temporary change,
select the code and press **Ctrl+Enter**. With no selection, Jem evaluates
the current line. It never looks for a project-local init file.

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

## Reload the keymap

Jem starts a fresh `jihoop run --offline -` child with the defaults,
user settings and any selected code. A successful load replaces the prior
state. A failed load leaves the old keymap available. The status dot at
the bottom left is gold during a job, green when ready and gray without
a worker. Safe mode hides it.

Jem runs one command at a time. It accepts up to 128 registrations including
bindings. Names contain 1 to 80 printable non-space ASCII bytes. The init
file, command input and reply are each limited to 64 KiB. **Ctrl+G** cancels
a busy command. After cancellation or a three-second timeout, reload with
**F5**.
