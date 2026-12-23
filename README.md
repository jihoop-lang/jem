# Jem

[한국어](README.ko.md) · [Try an extension](examples/init.jhps) · [Test plan](build.jbuild)

Jem is a single-buffer Linux editor written in Jihoop. It uses gui for
Wayland, X11, Vulkan, clipboard and desktop IME input. Jihoop Script
commands can change the editor while it runs. A native worker can consume
a stream of language server notifications alongside those commands.

![Editing the live extension example in Jem](examples/jem.png)

## Run

From the Jihoop Project workspace with the sibling builds available, run

```sh
export PATH="$PWD/jbuild/out:$PWD/jihoop-script/out:$PWD/jihoop/out:$PATH"
jbuild -C jem build
jem/out/jem jem/examples/init.jhps
```

Use Jihoop 0.14.0, Jihoop Script v0.1.0, Linux x86-64 or AArch64, glibc
2.34+, libxkbcommon, Vulkan 1.1 and a Wayland or X11 session. The first
build fetches the locked gui and tui commits. To use local histories,
run `jihoop fetch --local gui ../gui --local tui ../tui` inside Jem first.
Set `JIHOOP_SCRIPT` to override the Script executable. Development builds
link the VM selected by jbuild next to the binary. Otherwise Jem uses PATH.
Script needs `read_fd` and `@std/io.jhps` from the v0.1.0 release. Set
`JEM_FONT` to a monospaced TrueType font. Nanum Gothic ships with gui.

Press **Ctrl+A**, then **Ctrl+Enter** in the example. When the J turns
mint, select a word and press **Ctrl+B** to enclose it in brackets.
**Ctrl+Z** undoes the edit. Start without a filename for a scratch buffer.
Use `jem/out/jem --safe-mode FILE` to disable all scripts.

## Editing

| Keys | Action |
| --- | --- |
| Ctrl+O, Ctrl+S, Ctrl+Shift+S | Open or create a path, save, save to a new path |
| Ctrl+Q | Quit. Repeat to discard unsaved edits |
| Alt+X, Ctrl+P or click Commands | Find a command by prefix. Use arrows, Tab and Enter |
| Ctrl+F | Find the next exact match, wrapping once |
| Arrows, Home, End, Page Up/Down | Move. Hold Shift to select. Ctrl+Home/End moves to either end |
| Ctrl+A, Ctrl+C/X/V | Select all, copy, cut, paste |
| Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y | Undo, redo |
| Ctrl+D, Ctrl+U, Ctrl+Shift+C | Duplicate, uppercase, comment the selection or line |
| Ctrl+Enter, F5 | Evaluate the selected region or current line, reload configuration |
| Ctrl+G, Escape | Stop a busy script, dismiss a prompt or selection |

Mouse selection and wheel scrolling work in the text area. IME preedit
stays outside undo history. The editor uses tui's common cluster boundaries
for Hangul, accents and joined emoji. Font coverage and complex shaping
follow gui. Only Jihoop (`.jhp`) and Jihoop Script (`.jhps`) files receive
syntax highlighting by default. Other files open as plain text.

Jem accepts regular UTF-8 files up to 8 MiB without NUL. It inserts LF.
Open and save use synchronous local file I/O. Saving compares the original
bytes with the current disk contents before replacing an owned, writable,
single-link file with a sibling temporary file. Existing symbolic links
are refused. New paths use no-replace semantics. This check cannot prevent
a concurrent change during the final write. Ownership metadata such as
ACLs and extended attributes is not copied. Undo history starts a new
batch after 32,768 changes or 16 MiB of change data.

## Write commands

Save trusted Script in `$XDG_CONFIG_HOME/jem/init.jhps` (default
`~/.config/jem/init.jhps`). Press F5 to load it. Configuration and
explicit evaluation execute with your user permissions. Jem never looks
for a project-local init file.

```jhps
command("shout", text => invoke("uppercase", text) + "!")
command("line-number", text => insert(str(context.line)))
command("location", text => message(context.path))
bind("C-b", "shout")
```

A callback receives the selected text or current line without its LF.
Return a string to replace that range, `insert(text)` to insert at the
cursor or replace the selection, or `message(text)` to display a notice.
`context` contains the path, one-based cursor line and a `selected`
boolean. Use `invoke(name, text)` to compose Script commands. Bind a
native or Script name to C-letter, C-S-letter or M-letter using lowercase
ASCII letters. M-x, C-p and C-g are reserved. See [defaults](extensions/defaults.jhps).

A reload starts a candidate VM with the API, defaults, user configuration
and optionally the current evaluation. A successful evaluation replaces
the previous temporary definitions and resets VM state. Failed loads
preserve the prior keymap. F5 drops the temporary definitions. The J is
gold during a job, mint when ready and gray without a VM. One command runs
at a time. The current limits are 128 registrations including bindings,
80 printable non-space ASCII bytes per name and 64 KiB each for the init
file, input and response. A timeout (3 seconds) or cancellation stops the
busy VM. Reload with F5.

## Responsiveness and LSP input

```sh
jem/out/jem --lsp-stream capture.bin app.jhp
jem/out/jem --lsp-stream - app.jhp < capture.bin
```

Feed server-to-client JSON-RPC frames with Content-Length in UTF-8 bytes
and CRLF headers. The footer shows frame count and the size of the last
textDocument/publishDiagnostics list across all URIs. This is a passive
stream monitor. It does not start a language server, send document updates, provide
completion or attach diagnostics to a file. Invalid JSON is counted.
Invalid framing, headers above 4 KiB and bodies above 8 MiB stop the
reader. Nesting is bounded at 64 levels. The projection expects literal
method and field names.

- The UI thread owns the gui window, gap buffer, cursor and undo history.
- A native reader frames and parses the stream. It publishes atomic
  counters sampled at most ten times per second. No per-message UI queue
  grows during a burst.
- An independent native worker talks to a persistent Script process over
  pipes. Source goes through an anonymous file on stdin. Each command
  receives a bounded snapshot. Jem discards a late edit if the document
  version, cursor or selection changed. Parsing failures and slow commands
  cannot block keyboard dispatch. The Script compiler can terminate on
  malformed input, so process isolation also protects unsaved text.

## Focused verification

From this directory, run `jbuild test --list` or inspect one case with
`jbuild test --show workers/large`. Use `jbuild test editor/search extensions/live`
for editing and live configuration. Use `jbuild test workers/flood workers/large`
for 25,001 frames and a single 50,000-diagnostic payload. The optional
`jbuild test display/highlight display/edit display/scratch display/live stress/responsive` cases require
the sibling jway checkout, Script and Vulkan. They drive a private
Wayland display, check saved bytes and verify the caret position while
a callback waits and a producer streams notifications.
