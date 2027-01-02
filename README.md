# Jem 0.12.0

[Manual](https://jihoop-lang.github.io/jem/) · [Korean](README.ko.md) · [Try an extension](examples/init.jhp) · [Test plan](tests/main.jhp)

Jem is a Linux editor written in Jihoop. Keep text, [images](#images), scratch buffers and
interactive terminals in one window. [Review Git changes across worktrees](#git-workspace)
while a build or an agent runs. Change commands and key bindings
with Jihoop code while you work. The editor uses gui for Wayland,
Vulkan, clipboard and desktop IME input, and jterm for terminal sessions.

Open a [file tree](#file-explorer) with **Alt+E** and a [live Markdown preview](#markdown-preview) with **Ctrl+Shift+M**.
Press **Alt+B** to [switch buffers](#buffers) by name or path. Use **Alt+X**
to look up a command and its current shortcut.

Learning Jihoop? [Try a quick fix](#try-a-quick-fix) to see why a line
failed and review the compiler's suggestion before changing it.

![Editing an extension in init.jhp with two other files open](examples/jem.png)

## Install with Jihoop

Put Git and [Jihoop main](https://github.com/jihoop-lang/jihoop/tree/main)
on `PATH` to install or build Jem 0.12.0.
To install directly from Git, run `jihoop install jem` or
`jihoop install https://github.com/jihoop-lang/jem.git`.
To install your checkout, run these commands inside it.

```sh
jihoop install .
export PATH="$HOME/.local/bin:$PATH"
jem
```

The installation includes Jihoop Gori, Gori Mono and the default extensions.
Jem uses Jihoop for extensions and its language server. Run `jem --safe-mode`
to keep both off. Set `JIHOOP` to select a specific compiler executable.

## Run from source

From the Jihoop Project workspace with the sibling repositories available, run

```sh
export PATH="$PWD/jihoop/out:$PATH"
(cd jem && jihoop fetch --local markdown ../markdown --local canvas ../canvas --local compress ../compress --local image ../image --local gui ../gui --local tui ../tui --local jterm ../jterm)
jihoop -C jem build --offline
jem/out/jem --check-config jem/examples/init.jhp
jem/out/jem jem/examples/init.jhp jem/examples/hello.jhp
```

In [init.jhp](examples/init.jhp), press **Ctrl+A** then **Ctrl+Enter**.
When the dot at the bottom left turns green, press **Ctrl+Tab** to visit [hello.jhp](examples/hello.jhp).
Press **Alt+R** to run it in a panel below the source. This binding comes
from the example. **Alt+T** hides the panel and **F5** drops the temporary
configuration.

Use Linux x86-64 or AArch64 with glibc 2.34+, libxkbcommon, Vulkan 1.1
and a Wayland session. The Git dependencies in [project.jhp](project.jhp)
track `main`. To refresh them from GitHub, run `jihoop fetch` from Jem.
Development builds link the compiler next to Jem. An explicit
`JIHOOP` takes precedence. If neither is available, Jem searches `PATH`.
The interface uses Jihoop Gori. The editor and embedded terminals share
Gori Mono, with two cells per Hangul syllable, and built-in color emoji.
Set `JEM_FONT` to a monospaced TrueType file to change the primary face.
For extra emoji, set `JIHOOP_GUI_EMOJI_FONT` to a TrueType outline file or
enable system fonts through PangoCairo with `JIHOOP_GUI_SYSTEM_EMOJI=1`. Run
`jihoop test emoji/terminal` on a private jway display to check color and copying.

## Themes

Use `--theme NAME|FILE` for one window or save `~/.config/jem/theme.json`.
`--check-theme NAME|FILE` validates a profile without a display.
`apps.jem` controls layout, and `parts` changes how tabs, toolbar buttons and
commands are drawn. Changing the shared base leaves Jem's layout settings alone.

Use **Alt+X** → `load-theme` to choose a name or file, then `reload-theme`
to apply edits. **F5** in the editor also
reloads trusted extensions. [Read the theme guide](docs/appearance.md)
for profile lookup, icon files and all editor options. Run `jihoop test appearance`
for layout and reload tests or `jihoop test themes_ui` for private display tests.

## Markdown preview

Run `jem --markdown-preview . examples/notes.md` in a Jem checkout to try the
file tree and preview together. In any text buffer, press **Ctrl+Shift+M**,
click the split icon or run **Alt+X** → `toggle-markdown-preview`.
Each tab remembers its setting. Drag the divider to resize the preview.
If the space to the right of the sidebar drops below 580 px, widen the window
or hide the sidebar to see the preview again.

**F11** opens the preview fullscreen from any text tab, even in a narrow
window. You can also click the expand icon beside **×**. Press **Esc** or
**F11** to restore the previous layout. **×** closes the preview.

Hold **Ctrl** and turn the wheel over the source or preview to zoom that
pane. **Ctrl+Plus**, **Ctrl+Minus** and **Ctrl+0** enlarge, shrink and reset
the text under the pointer. Text tabs share a font size. Each preview
remembers its own zoom.

Drag over rendered text and press **Ctrl+C** or click **Copy**. Jem copies
the displayed words, including link labels, without Markdown delimiters or
line breaks added by wrapping. Hold the pointer at the top or bottom to
extend the selection while scrolling. **Shift+click** adjusts the end.
The clipboard limit is 256 KiB.

While a preview selection is active or the preview is fullscreen, **Ctrl+A**
selects the rendered text and **Page Up/Down** scrolls it. In split view,
press **Esc** or click the source to resume editing.

![A paragraph selected in the preview beside its source, with Copy in the toolbar](examples/markdown-preview.png)

Type without saving. The preview uses the same
[Markdown parser](https://github.com/jihoop-lang/markdown) as Folio.
It follows the caret and also scrolls independently with the wheel.
Click a block to move into the source, a `#heading` link to follow it in the
document, or a task box to toggle it. **Ctrl+Z** undoes a checkbox change.
Other links select their location in the source. They never start a browser.

Headings, quotes, lists, emphasis, tables and fenced code render in the window.
Math keeps its TeX notation. **Partial** indicates the 1 MiB source limit or
a parsing or layout limit. The rest of the buffer remains editable.
For saved files, Jem can display up to eight relative images under the file's
directory. External URLs, absolute paths, parent traversal and symbolic links
fall back to labels, as do images in scratch buffers and safe mode.
Each file is limited to 4 MiB and 2,097,152 pixels, with a combined limit of
4,194,304 pixels. Animated images show their first frame.

With extensions enabled, a [Jihoop command](extensions/markdown_faces.jhp)
also highlights headings, links, code and tasks in the source. It runs on
entry and after a short pause in typing. It skips buffers over 1 MiB and
stops after 7,281 ranges. Safe mode keeps the preview, with source colors
and the outline disabled for Markdown.

### Document outline

Try [the coffee recipe](examples/outline.md) with `jem --markdown-preview examples/outline.md`.
With extensions enabled, use **Ctrl+Shift+O** in a `.md` or `.markdown`
tab to open the document outline. **Alt+X** → `markdown-outline` works
in any text tab. The [outline extension](extensions/outline.jhp) reads the
current buffer, including unsaved headings, through the same parser as the
preview. It ignores headings inside fenced code.

![A Markdown outline, the source and the live preview](examples/markdown-outline.png)

Use **↑** and **↓** or **J** and **K** to move. **←** selects the parent
and **→** the first child. **Enter**, **Space** or a click jumps to the
source. **Alt+Left** goes back. **Esc** or **Tab** returns focus to the text.
The list refreshes automatically after a short pause in typing. Dimmed rows
are waiting for the latest text. For an immediate refresh, click the panel
title and press **R**. **Q** or **×** restores the previous sidebar.
**Alt+E** switches to the file tree.

The following Markdown bindings also work with both panes closed. They use
the current line of the unsaved buffer. **Alt+Left** returns to your previous
selection after a jump. **Ctrl+Z** undoes a task change.

| Keys | Action | Alt+X command |
| --- | --- | --- |
| Alt+J | Jump to the next heading | `markdown-next-heading` |
| Alt+K | Jump to the previous heading | `markdown-previous-heading` |
| Ctrl+Shift+A | Select the current section including subheadings | `markdown-select-section` |
| Ctrl+Shift+X | Toggle the task on this line and keep the cursor in place | `markdown-toggle-task` |

## File explorer

Run `jem .` to browse the current folder. Use `jem . README.md` to keep a
file in focus at startup. A leading directory sets the tree root. Relative
file arguments, Git and the terminal still use the working directory.
`--explorer` shows the working directory alongside file arguments.

![A project tree, a Jihoop source file and a running shell](examples/explorer.png)

Press **Alt+E** or click the folder button to show or hide the tree.
**Alt+X** → `focus-file-explorer` returns to an open tree. Drag its right
edge to resize it. The tree follows the active file and preserves unsaved
edits when you reopen a file.

| In the tree | Action |
| --- | --- |
| ↑/↓ or K/J | Move through entries |
| → / ← | Expand or enter a folder, collapse it or select its parent |
| Enter, Space or click | Open a file or toggle a folder |
| N | Enter a path in this folder. A new file is created on save |
| . / R | Toggle hidden files or refresh after external changes |
| Esc or Tab | Return to the editor or shell |

Folders load in the background as you expand them. Symbolic links and
special files stay visible but cannot be opened from the tree.

## Buffers

`jem [--buffer-title] [--explorer] [--markdown-preview] [--git] [--lsp] [--safe-mode] [--] [DIR] [FILE ...]` opens the first file in front. Use
`--` before a filename starting with a dash. Starting without files opens
`*scratch*`. Safe mode disables extensions and keeps native buffers and terminals
available. Each text buffer remembers its edits, cursor, selection, scroll
position and undo/redo history. Reopening a path returns to that buffer.

Jem uses the Wayland application ID `io.github.jihoop-lang.jem`. By default
the window title stays `Jem`. Run `jem --buffer-title main.jhp` to show
`main.jhp — Jem` in the window switcher. The title follows the active tab,
including custom names and duplicate suffixes. Unsaved edits add a leading
`* ` until you save or undo back to the saved version.

Hover over a tab to see its path in the status line. The controls at the
right open the explorer, Markdown preview, a terminal, Git, the buffer list
and the command list.
Hover to see a shortcut. On narrow windows the active tab stays visible
and the magnifying glass opens Commands.

The status line shows the current line and column. When space permits,
it also shows the encoding, line ending and number of selected bytes.
Small arrows at the edges of a line indicate text outside the viewport.

| Keys or control | Action | Alt+X command |
| --- | --- | --- |
| Ctrl+N or + | New scratch buffer | `new-buffer` |
| Ctrl+O | Visit a file or a new path | `open-file` |
| Ctrl+Tab / Ctrl+Shift+Tab | Cycle through all buffers | `next-buffer` / `previous-buffer` |
| Alt+B or Buffers | Filter by name or path | `switch-buffer` |
| Ctrl+Shift+M | Toggle Markdown preview | `toggle-markdown-preview` |
| F11 | Toggle fullscreen Markdown preview | `toggle-markdown-fullscreen` |
| Alt+E or folder | Toggle the file explorer | `toggle-file-explorer` |
| Alt+G or Git | Show Git for the working directory and its direct children | `workspace-git` |
| Ctrl+W in text or images, Ctrl+Shift+W anywhere or × | Close the active buffer | `kill-buffer` |
| Ctrl+Q | Quit the editor | `quit` |

Click a tab or use **Alt+B**. Type part of a name or directory, use ↑/↓
and press Enter or click a result. Tab completes the name. Enter with an
empty query returns to the previous buffer. Duplicate names get a suffix
like `<2>`. Use **Alt+X** → `rename-buffer` to label a file or terminal.
Submit an empty name to restore the default. Renaming leaves the path alone.

The switcher shows the folder under each filename, plus unsaved edits and
terminal status. Renamed buffers show the full path under the alias. **Ctrl+A**
selects the query. **Ctrl+U** clears it. **Escape** cancels. Each row
follows the document's ID if the list changes while the button is held.
If the document disappears, releasing the button opens nothing.

![The switcher with five files and their paths](examples/picker.png)

A gold dot marks unsaved text. `save-all-buffers` saves modified files,
skips scratch buffers without paths and stops at the first conflict.
Closing a modified buffer or a live session requires a second close.
Quitting checks all buffers, including hidden ones. Escape cancels a warning.
Closing the final buffer leaves a fresh scratch buffer.

### Find text in open buffers

Open `examples/square.jhp` and `examples/math.jhp` in the same Jem window.
In `square.jhp`, press **Alt+F** (`find-in-buffers`) and type `square`.
The first two matches are the import and the call. Press **End**, then
**Enter** to select the definition in `math.jhp`. **Alt+Left** returns
to the original cursor or selection. **Alt+Right** revisits the match.

![Searching two tabs for 한글, including a line still unsaved in 준비물.md](examples/open-search.png)

Jem starts with the active tab and includes unsaved notes. Select text
to seed the query or press **Ctrl+U** to clear it. **Escape** cancels.
If you see `1024+`, type more to narrow the results.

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

JPEG, PNG and lossless WebP photos follow their EXIF orientation.
The dimensions in the status bar, fit mode and the 100% view all use the
displayed orientation. Opening a photo leaves the file unchanged.

| Control | Action |
| --- | --- |
| Wheel or + / − | Zoom around the pointer or the center |
| Drag or arrow keys | Pan a zoomed image |
| 0 or F | Fit the image as the window or terminal panel changes size |
| 1 | Show at 100% |
| Space | Pause or resume a GIF, or switch a still image between fit and 100% |

You can also click the controls in the status bar. Hidden animations
stop advancing. Editing commands, extension replacements and saves leave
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

![Two files and a terminal running hello.jhp in Jem](examples/terminal.png)

| Keys or control | Action | Alt+X command |
| --- | --- | --- |
| Ctrl+&#96; or >_ | Switch between the last editor and terminal, starting one if needed | `terminal` |
| Ctrl+Shift+&#96; or Shift-click >_ | Show or hide the terminal below the editor | `toggle-terminal-panel` |
| Ctrl+Shift+T | Start another independent shell | `new-terminal` |

The &#96; key is the backtick. Click either pane or press Ctrl+&#96; to
move focus. Drag the divider to resize. **Hide** keeps the session running.
Short windows temporarily show only the focused buffer. A green tab dot means
the program is running. A gray dot means it exited. You can still read
and copy the output. Press **Enter** to restart the same program in its tab.

The shell inherits Jem's working directory. Set `JEM_SHELL` to a single
executable name or path. It defaults to `$SHELL`, then `/bin/sh`. Up to 16
sessions can run at once. Each uses a Linux PTY with `TERM=xterm-256color`
and keeps processing output in the background.

* Double-click a word or triple-click a logical line to select it.
  Move to the right edge of the focused terminal to drag the scrollbar.
* Use Ctrl+Shift+C/V to copy and paste, Shift+PageUp/PageDown or the wheel
  to scroll, and Ctrl+Plus/Minus/0 to zoom or reset. Hold Shift to select
  text in a program that tracks the mouse. Pasting line breaks can run commands.
* Press Enter immediately after Ctrl+Shift+V or Shift+Insert to send the
  pasted text first. Switching buffers or opening a close confirmation
  cancels a pending terminal paste and the keys queued behind it.
* Alt+X, Alt+B, buffer cycling, the terminal shortcuts, Ctrl+Shift+W and
  Ctrl+Q work in a terminal. Text editing bindings stay in the editor, so
  Ctrl+C, Ctrl+D, Ctrl+W, Ctrl+P, Ctrl+G and Escape reach the program.
  To override a terminal key, bind it to a workspace command in the tables
  above, `rename-buffer`, `save-all-buffers` or `reload-config`.

## Editing

Press **Ctrl+V** and then **Ctrl+S** to save the pasted text right away.
In Find or Save As, **Enter** waits for the pasted query or path. If
the prompt cannot accept the text, press **Ctrl+U** to clear it and retry.
Switching buffers, losing focus or pressing **Escape** cancels a pending
paste and the edits queued behind it. The wait ends after five seconds.

| Keys | Action |
| --- | --- |
| Ctrl+S, Ctrl+Shift+S | Save the current file, save to a new path |
| Alt+X, Ctrl+P or click Commands | Find a command by prefix. Use arrows, Tab and Enter |
| Ctrl+F | Find exact text. Enter searches forward and Shift+Enter searches backward |
| Alt+F | Find text across open files and unsaved notes |
| F3, Shift+F3 | Repeat the last search in this buffer, forward or backward |
| Ctrl+H, Ctrl+Shift+H | Replace one match or all matches in the current text buffer |
| Arrows, Home, End, Page Up/Down | Move. Hold Shift to select. Ctrl+Home/End moves to either end |
| Ctrl+Left/Right, Ctrl+Shift+Left/Right | Move or extend the selection by a word |
| Ctrl+Backspace, Ctrl+Delete | Delete the selection or one word to the left or right |
| Ctrl+A, Ctrl+C/X/V | Select all, copy, cut, paste |
| Tab, Shift+Tab | Indent selected lines, unindent the selection or current line |
| Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y | Undo, redo |
| Ctrl+D, Ctrl+U, Ctrl+Shift+C | Duplicate, uppercase, comment the selection or line |
| Ctrl+Enter, F5 | Evaluate the selected region or current line, reload configuration and theme |
| Enter, Shift+Enter | Indent a new Jihoop line, insert a plain line break |
| F12, Ctrl+F12 | [Go to a symbol's definition or its type definition](#jihoop-language-server) |
| Shift+F12 | [Find references in checked files](#jihoop-language-server) |
| Alt+I / Alt+O | [Find callers or callees](#jihoop-language-server) |
| F2 | [Review and rename a symbol across open files](#jihoop-language-server) |
| Ctrl+Shift+O | [Go to a symbol in the current file](#jihoop-language-server) |
| Ctrl+T | [Find a declaration across open Jihoop files](#jihoop-language-server) |
| Ctrl+E, Ctrl+Shift+E | [Expand the selection, shrink it one step](#jihoop-language-server) |
| Ctrl+Shift+F | [Format the selected lines or the whole Jihoop buffer](#jihoop-language-server) |
| `Ctrl+[`, `Ctrl+]` | [Fold or unfold a region](#fold-code) |
| `Ctrl+Shift+[`, `Ctrl+Shift+]` | Fold or unfold all regions |
| Alt+Left, Alt+Right | [Go back or forward through code locations](#jihoop-language-server) |
| F1, Ctrl+Space | [Inspect a name, complete a symbol](#jihoop-language-server) |
| Ctrl+Shift+Space | [Show the active parameter in a call](#jihoop-language-server) |
| Ctrl+. | [Preview a quick fix for the first error in a Jihoop file](#try-a-quick-fix) |
| Ctrl+G, Escape | Stop a busy extension, dismiss a prompt or selection |

In `let 이름_2 = 42`, start at the left and press **Ctrl+Right** twice.
**Ctrl+Shift+Left** selects `이름_2`. Word commands skip adjacent spaces
and stop at the edge of a name or punctuation run. A line break takes
one step, even with CRLF. **Ctrl+Z** restores a deleted word in one step.

Select several lines and press **Tab**. Jem adds four spaces to each
line, or one tab to a line that already starts with a tab. It skips blank
lines and a final line selected only up to its first column.
**Shift+Tab** removes up to one four-column tab stop. **Ctrl+Z** undoes
the whole edit.

With no selection, **Tab** inserts a literal tab at the caret. To shift the
current line, use **Alt+X** and run `indent-lines` or `unindent-lines`.

Find and Replace highlight matching text as you type. Press **Escape**
to leave the preview and keep your original selection.

Type `red blue red` in a scratch buffer. Press **Ctrl+F**, type `red` and
press **Enter**. Use **F3** to select the next occurrence or **Shift+F3**
to go back. Both directions wrap once.
Search is case-sensitive and selects complete characters, including joined
emoji. For example, searching for `👩` skips `👩‍⚕️`, and one **Backspace**
deletes the entire `👩‍⚕️`. **Alt+X** lists `find`, `find-next` and `find-previous`.

Hangul jamo that form a syllable move and delete together. For example,
one **Backspace** removes `한` even though it uses three jamo. In `Aᆨ`, the
stray final consonant deletes separately and leaves `A`. Jem preserves the
original bytes, so searching for `한` skips the three-jamo spelling.

To change one occurrence, press **Ctrl+H** (`replace`), type `red` and
press **Enter**. Jem highlights the match, including one already selected.
Use **F3** or **Shift+F3** to choose a different one. Type `green` in **With**
and press **Enter** to apply. Leave the replacement empty to delete the match.
**Escape** or **Ctrl+G** cancels and restores your selection.

Use **Ctrl+Shift+H** (`replace-all`) to preview the number of non-overlapping
matches from the start of the buffer. Enter the replacement in **All with**
and press **Enter**. Jem reports the count and leaves the cursor after the
last change. **Ctrl+Z** undoes the whole batch. Save separately with **Ctrl+S**.
If the result would exceed 8 MiB, Jem leaves the buffer unchanged.

Both prompts accept up to 4,095 UTF-8 bytes. **Ctrl+U** clears the input.
Paste multiline text with **Ctrl+V**. The prompt shows line breaks as
`\n` or `\r\n`. Typing those characters literally searches for the backslashes.

Select several lines through their last line break. **Ctrl+D** duplicates
the block without an extra blank line, and **Ctrl+Shift+C** comments only
the selected lines. **Alt+X** → `sort-lines` sorts their contents while
keeping each LF or CRLF in place.

Double-click to select a word. Triple-click to select the whole line,
including its line ending. Hold the button on the last click and drag
to extend the selection by words or lines. Use the wheel to scroll.

IME preedit stays outside undo history. The editor uses tui's common cluster
boundaries for Hangul, accents and joined emoji. Font coverage and complex shaping
follow gui. Jihoop (`.jhp`) highlighting is built in. It covers `for` and `in`,
proof keywords such as `def`, `theorem` and `by`, and the contracts `requires`
and `ensures`. Markdown uses the bundled extension. Other text files open
as plain text unless you add a highlighter.

Jem tracks nested block comments and multiline raw strings across
scrolls and edits. In [snippet.jhp](examples/snippet.jhp), only line 6
defines `total`. The [highlighted example](examples/multiline.png)
shows an earlier draft on line 3 and source text on line 9.

In a `.jhp` file, press **Enter** between the braces of `fn demo() {}`.
Jem puts the closing brace on its own line and the cursor on an indented
line inside. This works for `()` and `[]` too. Press **Ctrl+Z** to undo
the split in one step. **Shift+Enter** inserts only the line break.

Jem accepts regular UTF-8 files up to 8 MiB without NUL. Cursor movement,
selection and deletion treat CRLF as one line break. Enter follows the
current line's ending, or the previous line's ending on the last line.
If you remove all line breaks, Jem remembers the first ending from the
original file. New files start with LF. Pasting keeps the supplied bytes.

Paths can use up to 4,095 bytes, subject to filesystem limits. Jem uses
a short temporary name, so a filesystem with a 255-byte filename limit
can save a name containing 85 Hangul syllables.

Open and save use synchronous local file I/O. Saving compares the original
bytes with the current disk contents before replacing an owned, writable,
single-link file with a sibling temporary file. Existing symbolic links
are refused. New paths use no-replace semantics. This check cannot prevent
a concurrent change during the final write. Ownership metadata such as
ACLs and extended attributes is not copied. Undo history starts a new
batch after 32,768 changes or 16 MiB of change data.

## Write commands

Jem 0.12.0 keeps the typed callbacks introduced in 0.4.0. If you are
upgrading from an earlier version, port your commands to
`fn(*Context) -> Reply` and register them with
`command(jem, name, callback)`. Use Jihoop main to run them.

Save trusted Jihoop code in `$XDG_CONFIG_HOME/jem/init.jhp` (default
`~/.config/jem/init.jhp`) and press **F5**. To try a temporary change,
select the code and press **Ctrl+Enter**. With no selection, Jem evaluates
the current line. It never looks for a project-local init file.

Jem imports its [extension API](extensions/api.jhp) and supplies `jem`,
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

To check [the full example](examples/init.jhp) from a checkout without opening a
window, run `out/jem --check-config examples/init.jhp`. This command executes
the file's top-level code to validate the registrations. It skips your
usual init file and does not call the registered commands. Only load code
you trust. It runs with your user permissions.

Jihoop checks callback code when you load the configuration. A line or
selection can be empty, so check `c.text.len > 0` before reading its first
byte with `c.text[0]`. If compilation fails on reload, Jem keeps your previous
key bindings.

### Arguments and context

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
bindings to the same key take precedence. See the [defaults](extensions/defaults.jhp).

### Modes, key sequences and hooks

Try [the writing example](examples/writing.jhp) alongside
[notes.md](examples/notes.md). Check the example with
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

### Mark text in a custom mode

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
[Markdown highlighter](extensions/markdown_faces.jhp).

### Whole buffers and navigation panels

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

### Move the cursor and edit a range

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
selection changes. See the [Markdown commands](extensions/outline.jhp)
for a complete example.

### Reload the keymap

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

## Jihoop language server

Open the import example from the workspace root.

```sh
jem/out/jem --lsp jem/examples/square.jhp
```

Put the cursor on `square`. Press **F1** (`show-hover`) to read its signature
or **F12** (`goto-definition`) to visit its declaration in
[math.jhp](examples/math.jhp). Press **Alt+Left** (`go-back`) to return
to the call or **Alt+Right** (`go-forward`) to revisit the declaration.

To see where `square` is used, press **Shift+F12** (`find-references`) on
its name. Jem lists uses in the files checked by the server, including
open unsaved buffers and imports. The declaration itself is excluded.
Open other callers in Jem to include them in the check.

Each row shows the path, line and UTF-8 byte column, starting at 1.
Type part of a path or position such as `square.jhp:3:` to narrow the
list. The filter is case-sensitive. **Ctrl+U** clears it. Use ↑ and ↓,
Page Up and Page Down, or Home and End. Press Enter or click a row
to visit it. Escape cancels without moving.

Jihoop sends references in batches. Jem counts up to 32,768
references across batches and waits for the final reply before showing
the list. If a request fails, Jem discards the incomplete results.
If an older server sends a single reply too large to read, press **F1**
to reconnect.

The list keeps the first 128 locations or 60,000 bytes of paths and labels,
whichever limit comes first. The footer shows when the list is cut short.
Filtering searches the retained rows.

In [checkout.jhp](examples/checkout.jhp), press **Alt+O** (`find-callees`)
on `checkout`. Each direct call gets a row, including both calls to
`subtotal`. Type `dis` and press **Enter** for the definition of `discount`.
Press **Alt+I** (`find-callers`) there and **Shift+Enter** to return to the
call on line 9. The [call list](examples/call-hierarchy.png) covers open
buffers and imports checked by Jihoop. Open other callers to include them.

Open both `square.jhp` and `math.jhp`. On `square`, press **F2**
(`rename-symbol`), type `area` and press **Enter** to preview. Use ↑ and ↓
or the wheel to inspect the declaration, import and call. Press **Enter**
again to apply all changes, or **Esc** to cancel. No file is saved.
**Ctrl+Z** in either tab undoes the rename together while it is the last
edit in both. **Ctrl+Y** redoes it. If another affected tab has a later
edit or was closed, Jem changes only the current buffer and tells you.

Open the declaration and callers you want to update before starting.
The server checks the proposed name against the open files. It can refuse
a conflict, a compile error or a change requiring a closed file. Check
other consumers of a public API separately. Renaming requires a server
that supports `prepareRename` and versioned edits. Safe mode disables it.

Place the cursor just before the `4` in `square(4)`. **Ctrl+Shift+Space**
(`show-signature`) highlights `x: i64` in the footer next to the signature.
You can also ask from an unfinished call. If a generic call has several
inferred signatures, press the shortcut again to cycle through them.
Press Escape or move the cursor to dismiss the hint.

At the same `4`, press **Ctrl+E** (`expand-selection`) three times to select
`4`, then `(4)`, then `square(4)`. **Ctrl+Shift+E** (`shrink-selection`) steps
back to the original cursor or selection. You can start with a selection
in either direction. Jem keeps up to 48 steps from one background request.
Moving the cursor, changing tabs or editing an open `.jhp` file ends the sequence.

If the language server lacks `selectionRangeProvider`, Jem shows a notice
and keeps the selection.

Press **Ctrl+Shift+F** (`format-source`) in a `.jhp` file to format the
current buffer without saving. With text selected, Jem formats only the
lines touched by the selection. Ending at the start of a line leaves that
line alone. **Ctrl+Z** restores the original text and selection in one step.

Jem requests `textDocument/rangeFormatting` for selections when available.
With a server that only formats whole files, Jem checks the reply against
the original lines and takes just the selected lines. Edits can normalize
their line endings to LF. Moving the cursor, switching buffers or editing
while the request is pending discards the reply.

Open [outline.jhp](examples/outline.jhp) and press **Ctrl+Shift+O**
(`goto-symbol`). **Symbols** lists the current file's checked declarations
in source order, including unsaved changes. Filter by name (`Point`), kind
(`function`) or position (`:3:` for line 3). Press Enter or click a row
to jump to the name. **Alt+Left** takes you back. Filtering, paging and
cancelling work as in **References**.

The outline omits fields, enum members and local variables, including script locals.
Jihoop returns up to 8,192 symbols per file with a reply
limit of about 8 MiB. You can filter every returned row. **Server limit**
means there may be more declarations than the server returned.

For all open `.jhp` files, press **Ctrl+T** (`goto-workspace-symbol`).
With `math.jhp` and `square.jhp` open, type `math square` to find the
function in its defining file. You can start typing immediately. Each
word can match the name, kind, path or position. Matching ignores case
and treats equivalent Unicode spellings alike. Press **Enter** to jump,
**Alt+Left** to go back, or **Esc** to cancel.

The same size and count limits apply to the combined list. If you see
**Server limit**, type part of a name and press **Ctrl+Enter** to search
the server directly. **Ctrl+U** restores the original list. Safe mode
disables the language server. In a terminal, Ctrl+T goes to the program.

Open [points.jhp](examples/points.jhp) and put the cursor on `point` in
`println(point.x)`. **F12** takes you to `let point`. From the same use,
**Ctrl+F12** (`goto-type-definition`) takes you to `struct Point`.
Jem can follow an inferred struct or enum type into an unsaved import.
Built-in types such as `i64` have no declaration to visit.

**Ctrl+F12** requires a Jihoop language server that advertises
`typeDefinitionProvider`. Set `JIHOOP` to the path of Jihoop main
before starting Jem. If the server lacks this capability, Jem shows a
notice and keeps your cursor in place. **F12** still works.

On the `x` in `Point { x }`, **F12** offers both the local variable and the
field declaration. The **Go to** list shows each file, line and UTF-8 byte
column, starting at 1. Filter by filename or use ↑ and ↓, then press Enter.
You can also click a row or press Escape to stay where you are.

Jem remembers the last 64 jumps, including jumps within one file and
choices from **Go to**, **References** and **Symbols**.
After going back, another successful jump replaces the forward history.
Moving the cursor, changing tabs and cancelling a
lookup leave that history intact. Closed buffers are skipped, even if you
reopen the same path.

Going back restores your cursor and selection in unchanged text. After
edits, the cursor follows the original text through the available undo
history and the selection clears. If those edits are no longer in the log,
Jem uses the closest available line and display column.

Type `pri` on a new line and press **Ctrl+Space** (`complete-symbol`).
Filter by typing or use the arrow keys. Press Enter to accept or Escape to
cancel. **Ctrl+Z** undoes the edit. Choosing the name already under the
cursor moves to its end and keeps your undo and redo history intact.
Alt+X also lists these commands.

`--lsp` enables live diagnostics on startup. The first language command
also enables them. Jem underlines the first error and displays its message
in the footer. The [client](src/lsp.jhp) sends open `.jhp` buffers to one
local `jihoop lsp` process. Background checks include unsaved imports and
run after a short pause in typing. Checking leaves the program unexecuted.
Safe mode disables this integration. If the compiler fails, check
`JIHOOP` and press F1 to retry.

The worker synchronizes up to 128 files and 32 MiB in total. It sends only
changed text after the first check. A job times out after 20 seconds. Jem
discards stale results when a file changes and cancels pending navigation,
completion and quick fixes when you move the cursor or switch buffers.

### Fold code

Run `jem --lsp examples/folding.jhp` from the Jem directory. Click the
arrows beside lines 3 and 8 to hide the fields and the helper body.
The line numbers still match the source. Search for `peak` with **Ctrl+F**
to jump into the helper and leave the fields folded.

![Jem with two folded regions and the forecast loop visible](examples/folding.png)

Use `Ctrl+[` (`fold-region`) inside a block to fold it. Repeat to fold
the enclosing block. On a folded header, `Ctrl+]` (`unfold-region`) opens it.
`Ctrl+Shift+[` (`fold-all`) and `Ctrl+Shift+]` (`unfold-all`) work across
the current buffer. Folding leaves the text and undo history untouched.
Jem uses up to 8,192 line ranges from the Jihoop language server.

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

To try a slice annotation, put these two lines in a new `tail.jhp`.

```jihoop
fn tail(xs) = xs[1..]
println(tail([1, 2]))
```

**Ctrl+.** offers `xs: []i64` so the function borrows the caller's array.
Jihoop checks that every call still works before offering the change.
In a proof, a matching lemma can also turn `by ?` into `by { exact? }`.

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
- An independent worker talks to a persistent extension process over pipes.
  Jihoop receives source through an anonymous file on standard input.
  Each command receives a bounded snapshot. Jem discards a late edit or
  terminal request if the active buffer, version, cursor or selection
  changed. Compiler errors and slow callbacks leave keyboard input available.

## Focused verification

Use `jihoop test --offline modes panels extensions faces` for user settings and
`jihoop test --offline outline_ui faces_ui` for the packaged Markdown extensions on private jway.

Run `jihoop test --offline markdown buffers/zoom explorer/fullscreen` for
layout, selection and navigation. On a private jway display, run
`jihoop test --offline markdown_ui explorer_ui/preview` for Ctrl+wheel zoom,
fullscreen transitions and copying to the clipboard.

Run `jihoop test explorer` for the file tree. On a private jway display,
`jihoop test explorer_ui/project` checks navigation, terminals and resizing.

See [tests/main.jhp](tests/main.jhp) for the default cases and
[tests/optional.jhp](tests/optional.jhp) for opt-in groups.
`jihoop test --groups` lists them. `jihoop test --show input/config`
shows the configuration check. [ci.jhp](ci.jhp) runs the default tests,
buffer and worker tests at both optimization levels, language server tests
and checks for both Linux targets with `jihoop ci`. Select display groups separately.

Run `jihoop test lsp extensions/quickfix` for cross-module navigation,
stale replies, parameter hints, completion and safe quick fixes.
`jihoop test lsp/type_definition` checks the type jump or the notice
on older servers. Run `jihoop test lsp/navigation lsp/closed_locations lsp/navigation_limit`
for Back and Forward across edits and closed buffers.
Use `jihoop test lsp/references lsp/single_reference lsp/reference_limit lsp/large_references`
for unsaved callers, filtering, result limits and recovery.
`jihoop test lsp/reference_progress` checks partial replies, interleaved
diagnostics and errors against a local test server.
Use `jihoop test lsp/symbols lsp/symbol_changes lsp/symbol_replies lsp/large_symbols`
for outlines, changed buffers, invalid replies and the server's symbol limit.
Use `jihoop test workspace_symbols/navigation workspace_symbols/limit lsp_ui/workspace_symbols`
for cross-file filters, name searches beyond the limit and the private display.
Use `jihoop test lsp/selection lsp/selection_changes lsp/selection_replies`
for selection direction, stale ranges and Unicode boundaries.
Use `jihoop test rename/workspace rename/shorthand rename/replies rename/stale`
for grouped undo, shorthand fields, invalid responses and changed buffers.
Check folding with `jihoop test folds lsp/folding lsp/folding_limit lsp/folding_changes lsp/folding_replies`.
Use `jihoop test lsp_ui/folding` to exercise the shortcuts, gutter and search in a private window.
With jway and Vulkan, `jihoop test lsp_ui` checks the underline, F12,
Ctrl+F12, Shift+F12, F2, Ctrl+Shift+O, Back and Forward, the definition picker,
selection expansion and shrinking, parameter hints, completion and both
quick fix previews in a private display.

`jihoop test input/version compile/linux` checks the version without opening
a window and verifies the CPU and code segment for both Linux builds.

Use `jihoop test git` for temporary worktrees, checkpoint diffs, stale writes
and local bare remotes. The optional `jihoop test git_ui` uses the same private
jway display as the workspace tests. It covers the keyboard and mouse,
Hangul commit messages, automatic refresh and a slow Git process.

From this directory, run `jihoop test --list` or inspect one case with
`jihoop test --show workers/large`. Use `jihoop test editor/search extensions/live`
for editing and live configuration. Use `jihoop test workers/flood workers/large`
for 25,001 frames and a single 50,000-diagnostic payload. The optional
`jihoop test display/highlight display/edit display/scratch display/live stress/responsive` cases require
the sibling jway and jterm checkouts and Vulkan. They drive a private
Wayland display, check saved bytes and verify the caret position while
a callback waits and a producer streams notifications.

Run `jihoop test buffers/word_motion buffers/word_delete` for word selection
and undo. Use `jihoop test display/words` to check copying and saving in safe mode.

Run `jihoop test editor/reverse_search editor/replace_all editor/replace_limit`
for exact matches and large edits. Try `jihoop test buffers/find buffers/replace buffers/replace_batch buffers/replace_cancel`
for prompts and cancellation. `jihoop test display/replace` checks Hangul input,
CRLF and saving after undo on a private display.

Run `jihoop test open_search` for cross-buffer matches, long lines and
cancellation. `jihoop test display/open_search` composes Hangul, clicks
an unsaved match in another tab and checks the edited file on disk.

Use `jihoop test buffers/images buffers/viewport` for read-only image tabs
and zoom. Run `jihoop test workspace/images workspace/inline` to check
transparency, GIF playback and a terminal below a picture on a private display.

Run `jihoop test editor/crlf buffers/crlf extensions/crlf extensions/lines lsp/crlf` to check
line endings across edits, commands and navigation. `jihoop test display/crlf`
also checks clipboard contents and saved bytes on a private display.

Use `jihoop test buffers extensions/buffers extensions/terminal` for buffer
lifetime and extension replies. The optional `workspace` group uses the
sibling jterm test helpers and a private jway display. Try
`jihoop test workspace/files workspace/panel workspace/example workspace/program` for the
example and `jihoop test workspace/terminal workspace/sessions workspace/limit workspace/unavailable`
for PTY input, concurrent output, shutdown and shell errors.
`jihoop test workspace/paste_switch workspace/paste_cancel` checks input
order and cancellation when switching buffers or keeping a shell open.
`jihoop test workspace/scrollbar` checks hover behavior across panes.
`jihoop test buffers/identity workspace/picker` covers reordered documents,
late input, path searches and narrow windows.

`jihoop test workspace/composition` checks that switching between the editor,
a shell and the buffer picker commits Hangul once and discards unfinished
composition.
