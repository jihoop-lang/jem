# Jem on Jihoox

At the `jihoox>` prompt of a Jihoox desktop image, enter the following
to open a file directly. The prompt imports the SDK automatically.

```jihoop
jihoox.jem("/tmp/answer.jhp")
```

To use Jem alongside other apps, start JWC with `jihoox.gui()`.
Both modes share the UTF-8 text buffer, undo log and Jihoop highlighter
with the Linux editor. The Jihoox window uses the native display and input
services, the Canvas CPU renderer and Gori fonts.

## Make a first edit

Enter `fn answer() -> i64 = "42"`. Press **Ctrl+B**. The compiler points at
the string and reports that the function should return an integer. Remove
both quotes, check again and press **Ctrl+S**. Quit with **Ctrl+Q** and
read the saved file with `jihoox.cat("/tmp/answer.jhp")` at `jihoox>`.

Click **Jem** at the top left or press **Ctrl+P**. Filter the commands
by name in English or Korean, then click an entry or press Enter. Use Esc
to go back. In JWC, **Ctrl+G** belongs to the window manager.

![Jem command menu above a checked Jihoop program on Jihoox](@/jihoox.png)

## Files and text

The application accepts `jem [--ko|--en] [--] [FILE ...]`. Without a
path you get a new document. A missing file is created on first save.
Use `--` before a literal file name such as `--ko`. The interface starts
in English by default. To edit a checked program with Korean labels, use
`jihoox.jem_ko("/examples/welcome.jihoop")`.

| Action | Keys |
| --- | --- |
| Open or create a path, new tab | Ctrl+O, Ctrl+N |
| Save, save under a new name | Ctrl+S, Ctrl+Shift+S |
| Switch tabs | Ctrl+Tab, Ctrl+Shift+Tab, Ctrl+1 through Ctrl+8 |
| Select, copy, cut, paste | Ctrl+A, Ctrl+C, Ctrl+X, Ctrl+V |
| Undo, redo | Ctrl+Z, Ctrl+Y |
| Go to a line | Ctrl+L |
| Find, repeat, repeat backward | Ctrl+F, Ctrl+R, Ctrl+Shift+R |
| Replace all literal matches | Ctrl+H, enter search text, Enter, replacement, Enter |
| Indent, unindent selected lines | Tab, Shift+Tab |
| Close the tab, quit Jem | Ctrl+W, Ctrl+Q |

Drag to select, double-click a word or triple-click a line. The wheel
scrolls the document. Shift extends a keyboard selection. Enter carries
indentation in Jihoop sources. Shift+Enter inserts a plain line break.

**Ctrl+K** switches between English input and Korean two-set composition.
The underlined syllable is still being composed. Backspace removes one
key, Esc cancels the syllable, and an edit command commits it first.
The keyboard starts in English even with `--ko`. The clipboard is local
to this Jem process.

Up to eight tabs hold UTF-8 text without NUL bytes. The Jihoox conditional
save service limits each file to 64 KiB. Saving compares the on-disk
bytes with the snapshot from the last open or save. If another program
changed the file, choose a new path. Save As refuses to replace an
existing destination. Each dirty document gets a save, discard or cancel
choice on close, including a JWC close request. A forced process exit
can still lose edits. On a RAM-only boot, save protects the current
session only.

## What Check does

Ctrl+B starts `/bin/jihoop check --offline --target jihoox --lib` on
request. A saved, unchanged document uses its absolute path so the
compiler can resolve the project. A new or modified document goes to
the compiler through a private input stream. Relative imports resolve
from its directory. Save first for package imports. Imported files are
read from disk. A `.jihoop` extension selects checked code.

Jem displays the first diagnostic and moves to its byte range only
when it belongs to this document. Click the status line to return to
the error. A diagnostic in another file identifies that file. An edit
or a tab switch invalidates the result. Esc cancels a running check.
The time limit is ten seconds. Check does not run the edited program.

The full compiler requests all five Jihoox services. The desktop builds
of JWC and Jem declare console, files, clock, threads and tasks so the
compiler can inherit its grant. In a custom build without the threads
grant, Jem can still edit and save. Check reports that it cannot start.
The Jihoox edition focuses on text and compiler checks. The Git panel,
image tabs, embedded Linux terminal, extensions and language server
remain in the Linux edition.

## Build and test on the host

Use Jihoop 0.30.0 or later with a matching Jihoox source tree alongside
Jem. Run these commands from the Jem checkout.

```sh
(cd ../jihoox && jihoop build sdk --offline)
jihoop fetch --locked
export JIHOOP_LIB="$PWD/../jihoox/out/sdk/lib"
jihoop build jihoox --offline -O3
jihoop test --offline native jihoox
```

The JX64 program is `out/jihoox/jem`. The desktop image provides
`/bin/jem`, `/bin/jihoop` and `/assets/gui` with the Gori regular, bold,
mono regular and mono bold fonts and their OFL license. The host tests
exercise the editing model and render offscreen. They need no display.
