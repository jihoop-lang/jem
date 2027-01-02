# Jem

Edit code, run it in a terminal and review Git changes in one Linux window.

- [Start Jem](start.md)
- [Examples](#examples)

## Guides

- [Files and buffers](editing.md) ![](@/jihoop/folder.svg) Switch between open files, find text and pick up where you left off.
- [Customize Jem](appearance.md) Move tabs, choose toolbar buttons and give the terminal its own theme.
- [Terminal sessions](terminal.md) ![](@/jihoop/computer.svg) Keep a shell under your code, switch focus and return to a running build.
- [Git workspace](git.md) ![](@/jihoop/branch.svg) Compare worktrees, inspect a diff and review what will go into a commit.

## Examples

Follow a file from the first run to a review, or open a picture alongside its source.

### Edit Markdown

![Jem with the file tree, source text and live preview](@/markdown-preview.png)

Use **Alt+E** for the file tree, **Ctrl+Shift+M** for the preview and
**Ctrl+Shift+O** to jump to a heading. [Edit Markdown →](editing.md#markdown-preview)

### Run hello.jhp

![Jem with hello.jhp and its terminal output](@/terminal.png)

The example binds Alt+R to run the current file. [Get started →](start.md)

### Fix a comparison

![The compiler explains why a condition needs ==](@/quick-fix.png)

Press Ctrl+. to review the reason and the proposed edit. [Try a quick fix →](editing.md#try-a-quick-fix)

### Review changes

![Jem showing worktrees and a Korean diff](@/git.png)

Press Alt+G, select a file and press Enter for a larger diff. [Git workspace →](git.md)

### Inspect an image

![Image tab with zoom controls](@/images.png)

Use 1 for actual size or F to fit the window. [Image tabs →](images.md)

## Resources

- [Jihoop commands](extensions.md) Bind your own commands to keys and reload them with F5.
- [Image tabs](images.md) Zoom, pan and pause a GIF without changing the file.
- [Troubleshooting](troubleshooting.md) Restore the example shortcuts and find unsaved buffers.
- [jterm](https://jihoop-lang.github.io/jterm/) The terminal behind the panel.
- [GitHub ↗](https://github.com/jihoop-lang/jem) Browse the Jem source, examples and test plan.
