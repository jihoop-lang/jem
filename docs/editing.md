# Edit files and switch buffers

Open `examples/hello.jhp` with Ctrl+O. Create a note with Ctrl+N and paste a line into it. Press Alt+B, then Enter with an empty query to return to the file. Each tab keeps its own undo history.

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

![A paragraph selected in the preview beside its source, with Copy in the toolbar](@/markdown-preview.png)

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

With extensions enabled, a [Jihoop command](../extensions/markdown_faces.jhp)
also highlights headings, links, code and tasks in the source. It runs on
entry and after a short pause in typing. It skips buffers over 1 MiB and
stops after 7,281 ranges. Safe mode keeps the preview, with source colors
and the outline disabled for Markdown.

### Document outline

Try [the coffee recipe](@/outline.md) with `jem --markdown-preview examples/outline.md`.
With extensions enabled, use **Ctrl+Shift+O** in a `.md` or `.markdown`
tab to open the document outline. **Alt+X** → `markdown-outline` works
in any text tab. The [outline extension](../extensions/outline.jhp) reads the
current buffer, including unsaved headings, through the same parser as the
preview. It ignores headings inside fenced code.

![A Markdown outline, the source and the live preview](@/markdown-outline.png)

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

![A project tree, a Jihoop source file and a running shell](@/explorer.png)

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

## Choose and close a buffer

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

![The switcher with five files and their paths](@/picker.png)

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

![Searching two tabs for 한글, including a line still unsaved in 준비물.md](@/open-search.png)

Jem searches the active text first, then other text tabs in order. This
includes scratch buffers and unsaved edits, even in safe mode. It skips
images and terminals and leaves closed files alone. Searches are exact,
case-sensitive and match whole display characters.

- Select text before **Alt+F** to start with that query, up to 4,095 UTF-8
  bytes. **Ctrl+U** clears it. **Ctrl+V** can paste several lines.
- Each row shows the buffer name, line and UTF-8 byte column, starting at
  1. Use ↑/↓, Page Up/Down, Home or End. Click a row or press **Enter**.
  **Escape** cancels without moving. **F3** repeats the search in the
  chosen buffer.
- `...` after the count means Jem is still searching. `1024+` means the
  list holds the first 1,024 non-overlapping results. Type more to narrow
  the search across all open text.

## Editing shortcuts and safe saves

Use **Alt+X** to look up a command and its current shortcut.
Find and Replace highlight matching text as you type. Press **Escape**
to leave the preview and keep your original selection.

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
| Ctrl+H, Ctrl+Shift+H | Replace one match or preview and replace all matches |
| Arrows, Home, End, Page Up/Down | Move. Hold Shift to select. Ctrl+Home/End moves to either end |
| Ctrl+Left/Right, Ctrl+Shift+Left/Right | Move or extend the selection by a word |
| Ctrl+Backspace, Ctrl+Delete | Delete the selection or one word to the left or right |
| Ctrl+A, Ctrl+C/X/V | Select all, copy, cut, paste |
| Tab, Shift+Tab | Indent selected lines, unindent the selection or current line |
| Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y | Undo, redo |
| Ctrl+D, Ctrl+U, Ctrl+Shift+C | Duplicate, uppercase, comment the selection or line |
| Ctrl+Enter, F5 | Evaluate the selected region or current line, reload configuration and theme |
| Enter, Shift+Enter | Indent a new Jihoop line, insert a plain line break |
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

Press **Ctrl+Shift+H**, type the text to find and press **Enter**. Check
the match count, type the replacement in **All with** and press **Enter**.
**Ctrl+Z** undoes the whole batch. Save separately with **Ctrl+S**.
Search is case-sensitive and skips partial characters such as `👩` in `👩‍⚕️`.

Try pasting `Aᆨ 한` into a scratch buffer. Press **Backspace** to remove
the three jamo that form the last syllable. Remove the space and press
**Backspace** again. The stray final consonant disappears and `A` stays.
**Ctrl+Z** restores the exact bytes of each edit. Search distinguishes
the three jamo in `한` from the single precomposed character `한`.

When a language server location falls inside a displayed character,
Jem jumps to its start. Quick fixes require both ends of the proposed
change to land on character boundaries.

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

### Make room for a function body

In a `.jhp` file, type `fn demo() {}` and press **Left** once. Press
**Enter** between the braces and type `println(42)`. You should have three
lines.

```jihoop
fn demo() {
    println(42)
}
```

**Enter** copies the current indentation. After `{`, `(` or `[` in code,
Jem adds four spaces, or one tab if the line begins with a tab. A trailing
comment can follow the opener. If the matching closer is next, Jem puts
it on its own line and leaves the cursor inside. **Ctrl+Z** undoes the
line break and the indentation together, restoring any selection.

Use **Shift+Enter** for a plain line break. Newlines inside strings and
in other file types stay plain. Pasting preserves the original bytes.
This also works in safe mode.

### Tell code from example text

Run `jem --safe-mode examples/snippet.jhp`. Three lines look like a
definition of `total`. Line 3 is inside a block comment, line 6 defines
the function and line 9 is part of a raw string.

![A gray italic draft, the active definition and a green raw string in Jem](@/multiline.png)

The inner `/* ... */` on line 2 leaves the outer comment open. Try
deleting the first `*` on line 1. Line 3 now has the same colors as
line 6. Press **Ctrl+Z** to put it back. Jem keeps track of delimiters
outside the viewport, including those past the right edge. These colors
work without starting the language server.

## Jihoop language tools

Run `jem --lsp example.jhp` or use a language command to start
`jihoop lsp`. Set `JIHOOP` to the compiler path if needed.
Jem underlines the first compiler error and shows the reason in the footer.
Checks include unsaved changes to imported `.jhp` files and leave your
program unexecuted. Safe mode disables this integration.

| Keys | Alt+X command | Action |
| --- | --- | --- |
| F12 | `goto-definition` | Open a declaration, including a function from another open module |
| Ctrl+F12 | `goto-type-definition` | Visit the declaration of the inferred struct or enum |
| Shift+F12 | `find-references` | List uses of the name at the cursor |
| Alt+I | `find-callers` | Find functions that call this function |
| Alt+O | `find-callees` | Find functions this function calls |
| F2 | `rename-symbol` | Preview a new name across open files |
| Ctrl+Shift+O | `goto-symbol` | Filter declarations in the current file |
| Ctrl+T | `goto-workspace-symbol` | Search all open Jihoop files for a declaration |
| Ctrl+E | `expand-selection` | Select the next enclosing part of the code |
| Ctrl+Shift+E | `shrink-selection` | Restore the previous selection or cursor |
| Ctrl+Shift+F | `format-source` | Format selected lines or the whole `.jhp` buffer |
| `Ctrl+[`, `Ctrl+]` | `fold-region`, `unfold-region` | Fold the current block or reopen it at its first line |
| `Ctrl+Shift+[`, `Ctrl+Shift+]` | `fold-all`, `unfold-all` | Fold or open all regions in the current file |
| Alt+Left, Alt+Right | `go-back`, `go-forward` | Return to a previous code location or revisit a jump |
| F1 | `show-hover` | Read a signature or type at the cursor |
| Ctrl+Shift+Space | `show-signature` | Highlight the active parameter in a call |
| Ctrl+Space | `complete-symbol` | Filter candidates and confirm one with Enter |
| Ctrl+. | `quick-fix` | Review a correction for the first underlined error in a `.jhp` file |

On the `x` in `Point { x }`, **F12** offers both the local variable and the
field declaration. The **Go to** list shows each file, line and UTF-8 byte
column, starting at 1. Filter by filename or use ↑ and ↓, then press Enter.
You can also click a row or press Escape to stay where you are.

Press **Ctrl+Shift+Space** inside a call, even just after a comma while
typing. The footer shows the active parameter beside the signature.
Press the shortcut again to cycle through inferred signatures for a generic
call. Press Escape or move the cursor to dismiss the hint.

In `println(square(4))`, put the cursor just before `4`. Press **Ctrl+E**
to select `4`, again for `(4)`, and once more for `square(4)`. Press
**Ctrl+Shift+E** to go back one step. If you start with text selected,
Jem keeps the whole selection inside each larger range. Both commands
preserve undo history and use the language server's `selectionRangeProvider`.

Type `let  answer=42` in a `.jhp` buffer. Select any part of that line and
press **Ctrl+Shift+F** to get `let answer = 42`. Jem formats complete lines
and leaves a line out if your selection ends at its first column. With
no selection, the command formats the whole buffer. Formatted lines can
change to LF line endings. **Ctrl+Z** restores the text and selection.
**Ctrl+Y** reapplies the change. Save with **Ctrl+S** when you're ready.
Formatting needs the language server and is disabled in `--safe-mode`.

To try completion, type `pri` in a Jihoop file, press Ctrl+Space and select `println`.
Press Escape to dismiss the list or Ctrl+Z after accepting to undo the edit.
If the name already matches, Jem moves to its end and keeps your redo history.

## Find a declaration in another tab

Open the files you want to search, including any unsaved drafts with a
`.jhp` path. Press **Ctrl+T** and start typing. The picker waits for the
server while keeping your input out of the source file.

![Two declarations named score in different files in the Workspace list](@/workspace-symbols.png)

Type `score` to find both functions. Add `logic` to keep the one in
`logic.jhp`. Each word can match the declaration, kind, path or position.
You can combine `function` and `:2:` to find functions on line 2.
Use ↑ and ↓ to choose a row, then **Enter** or a click to open it.
**Alt+Left** restores the original tab and selection. **Esc** cancels.

If **Server limit** appears, the list may stop at 8,192 declarations or
about 8 MiB. Enter just a name or part of one and press **Ctrl+Enter**
to ask the server for a narrower list. **Ctrl+U** clears the search.

## Follow direct calls

Run `jem --lsp examples/checkout.jhp`. Put the cursor on `checkout` on line 5
and press **Alt+O**. The list has three rows. The two calls to `subtotal`
share a definition but have different call sites.

![The Callees list for checkout with two calls to subtotal and one to discount](@/call-hierarchy.png)

Type `dis` and press **Enter** or click the row to open the definition of
`discount`. Now press **Alt+I** to find its callers. Select `checkout` and
press **Shift+Enter** to jump to the call on line 9. **Alt+Left** restores
the previous tab and selection. **Esc** closes the list without moving.

You can start filtering while the server is working. Each word matches a
name, path or position, ignoring case. **Ctrl+U** clears the filter.
Each row shows the definition's line and UTF-8 byte column, then the call's
line and byte column. Both start at 1.

Jihoop follows direct calls, including aliases and pipelines, in open
buffers with unsaved changes and imports it has checked. A top-level
call belongs to its script. Open other callers to include them. Calls
through function variables may be absent.

Jem waits for the full reply before showing up to 32,768 call sites.
Recent servers send up to 4,096 sites at a time. If an older server sends
one reply too large to read, reconnect with **F1** and try fewer open files.

## Rename a symbol

Open the declaration and all callers you want to edit. The server includes
unsaved changes. Check other projects separately when changing a public API.

1. Place the cursor on the name or select it. Press **F2**. Type a new
   identifier of up to 256 UTF-8 bytes. **Ctrl+U** clears the input.
2. Press **Enter** to check the name. Use ↑ and ↓ or the wheel to inspect
   each location. **Source** highlights the original occurrence. Compare
   **Before** and **After**. **Esc** cancels at either step.
3. Press **Enter** again to change all listed buffers. Review the tabs
   before saving. Use **Ctrl+S** per file or **Alt+X** → `save-all-buffers`
   to save all modified files, including unrelated edits.

![Reviewing the call to twice before renaming it to double in two files](@/rename.png)

In `Point { x }`, renaming the local variable to `left` produces
`Point { x: left }`. Start at the field declaration instead to get
`Point { left: x }`.

**Ctrl+Z** in any affected buffer undoes the group. **Ctrl+Y** redoes it.
If the histories no longer line up, for example after another edit or closing
a tab, Jem changes only the current buffer and shows a notice.

If the server refuses the change, check for errors or name conflicts and
open any missing files. If an open buffer changes during review, press
**F2** to start again. Safe mode disables renaming.

## Fold code

Open `examples/folding.jhp` with `--lsp`. Click the arrows next to lines
3 and 8 to focus on the loop in `main`. The badges show how many lines
are hidden. The closing braces and original line numbers stay visible.

![The fields and helper body folded in a weekly forecast](@/folding.png)

Press `Ctrl+[` inside a block to fold it and again to fold its parent.
Use `Ctrl+]` on its first line to open it. Inner folds keep their state.
Up, Down and page keys skip folded text. **Ctrl+F** still searches the
entire document. Try finding `peak` to open just the containing block.

When the caret is next to a hidden line, **Delete** at the end of a
folded header or **Backspace** at the start of the next visible line
opens the fold first. A selection across a fold includes its text.
Folding does not change the file or its undo history. Jem uses up to
8,192 line ranges from the server and supports LF and CRLF line endings.

## Try a quick fix

Run `jem --lsp first.jhp`. Enter this example with a single `=` in the
condition so the compiler can explain the mistake.

```jihoop
let answer = 42
if answer = 42 {
    println("Correct!")
}
```

Press **Ctrl+.** (Control and period) or use **Alt+X** → `quick-fix`.
Read **Why** and compare **Before** with **After**. Here `==` checks
equality. Press **Enter** to accept or **Esc** to cancel. Undo with
**Ctrl+Z** and save separately with **Ctrl+S**.

![The quick fix preview explains when to use ==](@/quick-fix.png)

The line number shows where the edit goes. An error at an assignment may
lead to a fix at an earlier declaration, changing `let` to `var`. Jem
checks the active file, cursor, selection and open document versions again
before applying the suggestion.

Try `println([4, 2].length)`. Jem offers to replace `length` with `len`.
For `.length()`, the preview includes the empty parentheses. Press
**Enter** to replace the whole call with `.len`. If the parentheses
contain a comment or an argument, Jem leaves the call intact.

To try a slice annotation, put these two lines in a new `tail.jhp`.

```jihoop
fn tail(xs) = xs[1..]
println(tail([1, 2]))
```

**Ctrl+.** offers `xs: []i64` so the function borrows the caller's array.
Jihoop checks that every call still works before offering the change.
In a proof, a matching lemma can also turn `by ?` into `by { exact? }`.

## Add a missing import

Open `scores.jhp` and enter `println(sum([14, 28]))`. Press **Ctrl+.**.
The **Add** row shows `import std.slice { sum }`, which makes `sum` available.
**Action** shows whether the new line ends with LF or CRLF.

![Jem offering to add the import for sum on line 1](@/quick-import.png)

Press **Enter** to insert the line. **Ctrl+Z** undoes the whole insertion.
To see `42`, keep the import, save with **Ctrl+S** and run
`jihoop run scores.jhp` in a terminal.

Each quick fix makes one short replacement or adds one selective standard
library import to the active `.jhp` file. It never saves or runs the program.

## File size and conflicts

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
