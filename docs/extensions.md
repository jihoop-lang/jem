# Extend Jem with Jihoop Script

![Editing the live extension example in Jem](@/jem.png)

## Set up the commands

Save trusted Script in `$XDG_CONFIG_HOME/jem/init.jhps` (default
`~/.config/jem/init.jhps`). Press F5 to load it. Configuration and
explicit evaluation execute with your user permissions. Jem never looks
for a project-local init file.

```jhps
command("shout", text => invoke("uppercase", text) + "!")
command("line-number", text => insert(str(context.line)))
command("location", text => message(context.path))
bind("C-b", "shout")
bind("M-t", "toggle-terminal-panel")
bind("M-s", "save-all-buffers")
command("build", text => terminal(["jihoop", "build", "--offline"]))
bind("M-r", "build")
```

## Arguments and context

A callback receives the selected text or current line without its LF.
Return a string to replace that range, `insert(text)` to insert at the
cursor or replace the selection, or `message(text)` to display a notice.
`terminal(argv)` runs a program in a new terminal, opening a panel when
space permits. Pass the executable and its arguments as up to 128 separate
strings without NUL. No shell expansion occurs. Only run trusted commands.

`context` contains `path`, the one-based cursor `line`, `selected` and
`modified` flags and a unique `buffer_id` that survives a rename or Save As.
Use `invoke(name, text)` to compose Script commands. Bind a
native or Script name to C-letter, C-S-letter or M-letter using lowercase
ASCII letters. M-x, C-p and C-g are reserved. See [defaults](../extensions/defaults.jhps).

## Reload the keymap

A reload starts a candidate VM with the API, defaults, user configuration
and optionally the current evaluation. A successful evaluation replaces
the previous temporary definitions and resets VM state. Failed loads
preserve the prior keymap. F5 drops the temporary definitions. The J is
gold during a job, mint when ready and gray without a VM. One command runs
at a time. The current limits are 128 registrations including bindings,
80 printable non-space ASCII bytes per name and 64 KiB each for the init
file, input and response. A timeout (3 seconds) or cancellation stops the
busy VM. Reload with F5.

## Try the binding

Select `hello` in a scratch buffer and press Ctrl+B. Expect `HELLO!`. Undo with Ctrl+Z. If you evaluated the example in a buffer, press F5 to discard it.
