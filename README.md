# Jem 0.3.0

[Manual](https://jihoop-lang.github.io/jem/) · [한국어](README.ko.md) · [Try an extension](examples/init.jhps) · [Test plan](build.jbuild)

Jem is a Linux editor written in Jihoop. Keep text, [images](#images), scratch buffers and
interactive terminals in one window. [Review Git changes across worktrees](#git-workspace)
while a build or an agent runs. Change commands and key bindings
with Jihoop Script while you work. The editor uses gui for Wayland,
Vulkan, clipboard and desktop IME input, and jterm for terminal sessions.

Learning Jihoop? [Try a quick fix](#try-a-quick-fix) to see why a line
failed and review the compiler's suggestion before changing it.

![Two files and a terminal running hello.jhp in Jem](examples/terminal.png)

## Install with jpm

On x86-64 or AArch64 Linux with Wayland, install Jihoop for native programs,
Jihoop Script for extensions and language tools, and Jem for editing.

```sh
jpm install jihoop --tag v0.19.0
jpm install jihoop-script --tag v0.5.0
jpm install jem --tag v0.3.0
jem
```

The [release](https://github.com/jihoop-lang/jem/releases/tag/v0.3.0)
includes the default extensions and Nanum Gothic fonts. To edit without a
Script runtime, run `jem --safe-mode`.

## Run from source

From the Jihoop Project workspace with the sibling builds available, run

```sh
export PATH="$PWD/jbuild/out:$PWD/jihoop-script/out/bin:$PWD/jihoop/out:$PATH"
(cd jem && jihoop fetch --local compress ../compress --local image ../image --local gui ../gui --local tui ../tui --local jterm ../jterm)
jbuild -C jem build
jem/out/jem jem/examples/init.jhps jem/examples/hello.jhp
```

In [init.jhps](examples/init.jhps), press **Ctrl+A** then **Ctrl+Enter**.
When the J turns mint, press **Ctrl+Tab** to visit [hello.jhp](examples/hello.jhp).
Press **Alt+R** to run it in a panel below the source. This binding comes
from the example. **Alt+T** hides the panel and **F5** drops the temporary
configuration.

Use Jihoop 0.19.0, Jihoop Script 0.5.0 and jbuild 0.3.0 on Linux x86-64
or AArch64 with glibc 2.34+, libxkbcommon, Vulkan 1.1 and a Wayland session. The fetch
command above resolves the release tags in [jihoop.jihoop](jihoop.jihoop)
from sibling repositories using the exact commits in [jihoop.lock](jihoop.lock).
The first build can fetch published releases directly.
Set `JIHOOP_SCRIPT` to override the Script executable. Development builds
link the VM selected by jbuild next to the binary. Otherwise Jem uses `PATH`.
Set `JEM_FONT` to a monospaced TrueType font. Nanum Gothic ships with gui.
The editor and its terminals share emoji fonts. Install Noto Color Emoji
and a compatible PangoCairo (`libpangocairo-1.0.so.0`) for color. Jem can
also use Noto Emoji or Symbola for monochrome fallback. Run
`jbuild test emoji/terminal` on a private jway display to check color and copying.

## Buffers

`jem [--git] [--lsp] [--safe-mode] [--] [FILE ...]` opens the first file in front. Use
`--` before a filename starting with a dash. Starting without files opens
`*scratch*`. Safe mode disables Script and keeps native buffers and terminals
available. Each text buffer remembers its edits, cursor, selection, scroll
position and undo/redo history. Reopening a path returns to that buffer.

| Keys or control | Action | Alt+X command |
| --- | --- | --- |
| Ctrl+N or + | New scratch buffer | `new-buffer` |
| Ctrl+O | Visit a file or a new path | `open-file` |
| Ctrl+Tab / Ctrl+Shift+Tab | Cycle through all buffers | `next-buffer` / `previous-buffer` |
| Alt+B or Buffers | Filter by name or path | `switch-buffer` |
| Alt+G or Git | Show Git for the working directory and its direct children | `workspace-git` |
| Ctrl+W in text or images, Ctrl+Shift+W anywhere or × | Close the active buffer | `kill-buffer` |
| Ctrl+Q | Quit the editor | `quit` |

Click a tab or use **Alt+B**. Type part of a name or directory, use ↑/↓
and press Enter or click a result. Tab completes the name. Enter with an
empty query returns to the previous buffer. Duplicate names get a suffix
like `<2>`. Use **Alt+X** → `rename-buffer` to label a file or terminal.
Submit an empty name to restore the default. Renaming leaves the path alone.

A gold dot marks unsaved text. `save-all-buffers` saves modified files,
skips scratch buffers without paths and stops at the first conflict.
Closing a modified buffer or a live session requires a second close.
Quitting checks all buffers, including hidden ones. Escape cancels a warning.
Closing the final buffer leaves a fresh scratch buffer.

## Images

Open a picture with **Ctrl+O** or pass it alongside a text file. From
the workspace root, try

```sh
jem/out/jem gui/examples/hello.png gui/examples/hello.jhp gui/examples/light.png
```

![Jem with an image tab, its dimensions and zoom controls](examples/images.png)

Jem recognizes PNG, JPEG, GIF, BMP, QOI and static lossless WebP from the
file contents. Each read-only tab keeps its own zoom, pan and playback
state. A checkerboard shows transparency. The file must be a regular file
up to 64 MiB and at most 8,192 pixels per axis. New paths and valid UTF-8
text remain editable even with an image extension.

| Control | Action |
| --- | --- |
| Wheel or + / − | Zoom around the pointer or the center |
| Drag or arrow keys | Pan a zoomed image |
| 0 or F | Fit the image as the window or terminal panel changes size |
| 1 | Show at 100% |
| Space | Pause or resume a GIF, or switch a still image between fit and 100% |

You can also click the controls in the status bar. Hidden animations
stop advancing. Editing commands, Script replacements and saves leave
image files untouched. The [embedded terminal](https://github.com/jihoop-lang/jterm#inline-images)
shows inline images too. Run `jterm --imgcat hello.png` in the shell with
jterm on PATH.

## Git workspace

From the parent of your checkouts, run `jem/out/jem --git` or press
**Alt+G** in the editor or terminal. **Alt+X** → `workspace-git` also works in
safe mode. Jem uses Git on PATH. Open trusted workspaces because Git can
run configured filters, hooks and credential helpers.

![Jem showing 14 example worktrees and a diff with Korean text](examples/git.png)

Jem looks in its starting directory and one level below it, including hidden
directories and linked worktrees. It skips directory symlinks. The dashboard
refreshes in the background about two seconds after each scan while visible.
**G** refreshes immediately. Ahead and behind counts use local upstream
references. Use the terminal to fetch if you need newer information.

| Keys | Action |
| --- | --- |
| ↑/↓ or K/J, Enter | Move, expand a repository or enlarge a file diff |
| D, arrows, Esc | Enlarge the detail pane, scroll and return. The wheel scrolls the pane under the pointer. |
| O | Visit the selected file, keeping unsaved edits in an existing buffer |
| F | Cycle through all, changed, ahead and conflicted repositories |
| Space, A | Mark a repository or toggle all visible repositories with changes or outgoing commits |
| S, U | Review staging or unstaging one file. On a repository row, use the marked repositories or the current one. |
| C, M | Enter a shared commit message, then edit the highlighted repository's message with M. Ctrl+U clears the input. |
| P | Review outgoing commits and upstream branches |
| Y, Esc | Run the ready operations on the review screen or cancel. Esc also closes the dashboard. |

The two status columns show the index and working tree. A dot means unchanged,
`??` means untracked and `MM` has both staged and unstaged edits. Select a
file to see the patches separately. The final number on a repository row
counts changed paths. Green and red numbers summarize tracked line changes
against HEAD (the index on an unborn branch). ↑ and ↓ count commits.

**Review work since a checkpoint.** Press **B** before starting another tool.
Jem remembers each HEAD and the saved contents of already changed and untracked
files in memory. **V** toggles between the read-only comparison and ordinary
status. **Shift+B** forgets the checkpoint. The comparison shows net file
changes, including edits committed since the checkpoint, regardless of who
made them. Staging alone and unsaved editor text do not change those bytes.
The checkpoint disappears on exit. Capture allows 8 MiB per file and 32 MiB
in total and refuses changed nested worktrees.

**Commit and push separately.** C commits the entire index of each marked
repository, or the current repository when none are marked. Review new files
before using S on a repository. P pushes the reviewed commit to its configured
upstream branch without force. Jem requires a single push destination,
at least one outgoing commit and no incoming commits. Resolve conflicts,
detached branches and missing or diverged upstreams in a terminal. Git runs
without terminal prompts. Configure credentials before pushing.

Jem rechecks status before each write, including file contents for staging
and the destination for pushing. Another tool can still write during the Git
command. A batch runs one repository at a time. Successful operations stand
if a later one fails. Return from the results to retry the failed repositories.
The dashboard handles up to 128 worktrees, 16,384 paths and 8 MiB of status
data. A Git command captures up to 1 MiB of stdout. Previews show up to
4,096 lines with up to 4,096 input bytes per line.

## Built-in terminal

| Keys or control | Action | Alt+X command |
| --- | --- | --- |
| Ctrl+&#96; or >_ | Switch between the last editor and terminal, starting one if needed | `terminal` |
| Ctrl+Shift+&#96; or Shift-click >_ | Show or hide the terminal below the editor | `toggle-terminal-panel` |
| Ctrl+Shift+T | Start another independent shell | `new-terminal` |

The &#96; key is the backtick. Click either pane or press Ctrl+&#96; to
move focus. Drag the divider to resize. **Hide** keeps the session running.
Short windows temporarily show only the focused buffer. A mint dot means
the program is running. A gray dot means it exited. You can still read
and copy the output. Press **Enter** to restart the same program in its tab.

The shell inherits Jem's working directory. Set `JEM_SHELL` to a single
executable name or path. It defaults to `$SHELL`, then `/bin/sh`. Up to 16
sessions can run at once. Each uses a Linux PTY with `TERM=xterm-256color`
and keeps processing output in the background.

* Use Ctrl+Shift+C/V to copy and paste, Shift+PageUp/PageDown or the wheel
  to scroll, and Ctrl+Plus/Minus/0 to zoom or reset. Hold Shift to select
  text in a program that tracks the mouse. Pasting line breaks can run commands.
* Alt+X, Alt+B, buffer cycling, the terminal shortcuts, Ctrl+Shift+W and
  Ctrl+Q work in a terminal. Text editing bindings stay in the editor, so
  Ctrl+C, Ctrl+D, Ctrl+W, Ctrl+P, Ctrl+G and Escape reach the program.
  To override a terminal key, bind it to a workspace command in the tables
  above, `rename-buffer`, `save-all-buffers` or `reload-config`.

## Editing

| Keys | Action |
| --- | --- |
| Ctrl+S, Ctrl+Shift+S | Save the current file, save to a new path |
| Alt+X, Ctrl+P or click Commands | Find a command by prefix. Use arrows, Tab and Enter |
| Ctrl+F | Find the next exact match, wrapping once |
| Arrows, Home, End, Page Up/Down | Move. Hold Shift to select. Ctrl+Home/End moves to either end |
| Ctrl+A, Ctrl+C/X/V | Select all, copy, cut, paste |
| Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y | Undo, redo |
| Ctrl+D, Ctrl+U, Ctrl+Shift+C | Duplicate, uppercase, comment the selection or line |
| Ctrl+Enter, F5 | Evaluate the selected region or current line, reload configuration |
| F12, F1, Ctrl+Space | [Go to definition, inspect a name, complete a symbol](#jihoop-language-server) |
| Ctrl+. | [Preview a quick fix for the first error in a Jihoop file](#try-a-quick-fix) |
| Ctrl+G, Escape | Stop a busy script, dismiss a prompt or selection |

Mouse selection and wheel scrolling work in the text area. IME preedit
stays outside undo history. The editor uses tui's common cluster boundaries
for Hangul, accents and joined emoji. Font coverage and complex shaping
follow gui. Only Jihoop (`.jhp`) and Jihoop Script (`.jhps`) files receive
syntax highlighting by default. Highlighting includes `for` and `in`, proof
keywords such as `def`, `theorem` and `by`, and the contracts `requires` and
`ensures`. Other text files open as plain text.

Jem accepts regular UTF-8 files up to 8 MiB without NUL. It inserts LF.
Open and save use synchronous local file I/O. Saving compares the original
bytes with the current disk contents before replacing an owned, writable,
single-link file with a sibling temporary file. Existing symbolic links
are refused. New paths use no-replace semantics. This check cannot prevent
a concurrent change during the final write. Ownership metadata such as
ACLs and extended attributes is not copied. Undo history starts a new
batch after 32,768 changes or 16 MiB of change data.

## Write commands

![Editing the live extension example in Jem](examples/jem.png)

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

## Jihoop language server

Use Jihoop 0.19.0 and Jihoop Script 0.5.0. From the workspace root,
try the example with the local builds.

```sh
export JIHOOP_SCRIPT="$PWD/jihoop-script/out/bin/jihoop-script"
jem/out/jem --lsp jihoop-script/examples/script/native.jhps
```

Put the cursor on `square` in the pipeline. Press **F1** (`show-hover`)
to read its signature or **F12** (`goto-definition`) to visit its declaration
in `math.jhp`. **Ctrl+Tab** cycles back to the script. Type `pri` on a new
line and press **Ctrl+Space** (`complete-symbol`). Filter by typing or use
the arrow keys, then press Enter to accept or Escape to cancel. **Ctrl+Z**
undoes the completion. The commands are also available through Alt+X.

`--lsp` enables live diagnostics on startup. The first language command
also enables them. Jem underlines the first error and displays its message
in the footer. The [client](extensions/lsp.jhps) sends open `.jhp` and
`.jhps` buffers to one local `jihoop-script lsp` process, including unsaved
imports. Checks run in the background after a short pause in typing. The
server checks scripts without executing them. Safe mode disables this
integration. If the runtime fails, check `JIHOOP_SCRIPT` and press F1 to retry.

The worker synchronizes up to 128 files and 32 MiB in total. It sends only
changed text after the first check. A job times out after 20 seconds. Jem
discards stale results when a file changes and cancels pending navigation,
completion and quick fixes when you move the cursor or switch buffers.

### Try a quick fix

Open a new file with `jem --lsp first.jhp`. Type this example with a single
`=` on line 2 to see why a comparison needs `==`.

```jihoop
let answer = 42
if answer = 42 {
    println("Correct!")
}
```

Press **Ctrl+.** (Control and period) or use **Alt+X** → `quick-fix`.
Jem looks for a fix to the first underlined error wherever your cursor is.
Read **Why**, **Before** and **After**, then press **Enter** to apply or
**Esc** to cancel. **Ctrl+Z** undoes the edit. Save separately with **Ctrl+S**.

![Jem explaining the comparison and previewing the change from = to ==](examples/quick-fix.png)

The preview shows the line that will change. For an assignment to an
immutable variable, that may be the earlier `let` declaration.

To try a missing import, put `println(sum([14, 28]))` in a new `scores.jhp`
file. Press **Ctrl+.** and review **Add**. **Enter** inserts
`import std.slice { sum }` above the program. Save with **Ctrl+S**, then
run `jihoop run scores.jhp` in a terminal to see `42`.

Jem accepts one short replacement or one selective standard library import
in the active `.jhp` file. It ignores commands, edits to other files and
multi-edit suggestions. A quick fix never runs the program or writes to disk.

## Responsiveness and LSP input

```sh
jem/out/jem --lsp-stream capture.bin app.jhp
jem/out/jem --lsp-stream - app.jhp < capture.bin
```

Feed server-to-client JSON-RPC frames with Content-Length in UTF-8 bytes
and CRLF headers. The footer shows frame count and the size of the last
textDocument/publishDiagnostics list across all URIs. The separate
`--lsp-stream` option passively monitors this input and counts invalid JSON.
Invalid framing, headers above 4 KiB and bodies above 8 MiB stop the
reader. Nesting is bounded at 64 levels. The projection expects literal
method and field names.

- The UI thread owns the window, per-buffer editing state and PTY watches.
- A native reader frames and parses the stream. It publishes atomic
  counters sampled at most ten times per second. No per-message UI queue
  grows during a burst.
- An independent native worker talks to a persistent Script process over
  pipes. Source goes through an anonymous file on stdin. Each command
  receives a bounded snapshot. Jem discards a late edit or terminal request
  if the active buffer, version, cursor or selection changed. Parsing failures and slow commands
  cannot block keyboard dispatch. The Script compiler can terminate on
  malformed input, so process isolation also protects unsaved text.

## Focused verification

Run `jbuild test lsp extensions/quickfix` for cross-language navigation,
stale replies, completion and safe quick fixes. With jway and Vulkan,
`jbuild test lsp-ui/edit lsp-ui/fix lsp-ui/import` checks the underline,
F12, completion and both quick fix previews in a private display.

`jbuild test input/version compile/linux` checks the version without opening
a window and verifies the CPU and code segment for both Linux builds.

Use `jbuild test git` for temporary worktrees, checkpoint diffs, stale writes
and local bare remotes. The optional `jbuild test git-ui` uses the same private
jway display as the workspace tests. It covers the keyboard and mouse,
Hangul commit messages, automatic refresh and a slow Git process.

From this directory, run `jbuild test --list` or inspect one case with
`jbuild test --show workers/large`. Use `jbuild test editor/search extensions/live`
for editing and live configuration. Use `jbuild test workers/flood workers/large`
for 25,001 frames and a single 50,000-diagnostic payload. The optional
`jbuild test display/highlight display/edit display/scratch display/live stress/responsive` cases require
the sibling jway checkout, Script and Vulkan. They drive a private
Wayland display, check saved bytes and verify the caret position while
a callback waits and a producer streams notifications.

Use `jbuild test buffers/images buffers/viewport` for read-only image tabs
and zoom. Run `jbuild test workspace/images workspace/inline` to check
transparency, GIF playback and a terminal below a picture on a private display.
Use `jbuild test buffers extensions/buffers extensions/terminal` for buffer
lifetime and Script responses. The optional `workspace` group uses the
sibling jterm test helpers and a private jway display. Try
`jbuild test workspace/files workspace/panel workspace/example workspace/program` for the
example and `jbuild test workspace/terminal workspace/sessions workspace/limit workspace/unavailable`
for PTY input, concurrent output, shutdown and shell errors.
`jbuild test workspace/composition` checks that switching between the editor,
a shell and the buffer picker commits Hangul once and discards unfinished
composition.
