# Work in the terminal panel

Click **>_** to start a shell. Run `pwd` and compare its output with the directory you launched Jem from. Shift-click **>_** twice to hide and restore the panel without restarting the shell.

![A Jem terminal below the source](@/terminal.png)

With Jihoop on your path, run this in the panel. Even while scaling
an image in the other pane, Jem can process a burst of keystrokes
between repaints.

```sh
jihoop run -e 'fn square(n) = n * n; println([for n in 1..=4 => square(n)])'
```

You should see `[1, 4, 9, 16]`. Change `4` to `5` and run it again.
For a guided lesson in the panel, enter `jihoop learn`.

To move the panel to the right or use a separate terminal theme,
set `terminal_panel` or `terminal_theme` in [the editor profile](appearance.md).

## Focus and sessions

| Keys or control | Action | Alt+X command |
| --- | --- | --- |
| Ctrl+Backtick or >_ | Switch between the last editor and terminal, starting one if needed | `terminal` |
| Ctrl+Shift+Backtick or Shift-click >_ | Show or hide the terminal below the editor | `toggle-terminal-panel` |
| Ctrl+Shift+T | Start another independent shell | `new-terminal` |

Click either pane or press Ctrl+Backtick to
move focus. Drag the divider to resize. **Hide** keeps the session running.
Short windows temporarily show only the focused buffer. A green tab dot means
the program is running. A gray dot means it exited. You can still read
and copy the output. Press **Enter** to restart the same program in its tab.

## Shell and clipboard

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

## Run the current file

Alt+R comes from the [example configuration](start.md). [Define a command](extensions.md) to pass arguments to a program directly.
