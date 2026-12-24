# Review Git changes across repositories

From the parent of your checkouts, run `jem/out/jem --git` or press
**Alt+G** in the editor or terminal. **Alt+X** → `workspace-git` also works in
safe mode. Jem uses Git on PATH. Open trusted workspaces because Git can
run configured filters, hooks and credential helpers.

![Jem showing 14 example worktrees and a diff with Korean text](@/git.png)

Jem looks in its starting directory and one level below it, including hidden
directories and linked worktrees. It skips directory symlinks. The dashboard
refreshes in the background about two seconds after each scan while visible.
**G** refreshes immediately. Ahead and behind counts use local upstream
references. Use the terminal to fetch if you need newer information.

## Review shortcuts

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

## Compare against a checkpoint

Press **B** before starting another tool.
Jem remembers each HEAD and the saved contents of already changed and untracked
files in memory. **V** toggles between the read-only comparison and ordinary
status. **Shift+B** forgets the checkpoint. The comparison shows net file
changes, including edits committed since the checkpoint, regardless of who
made them. Staging alone and unsaved editor text do not change those bytes.
The checkpoint disappears on exit. Capture allows 8 MiB per file and 32 MiB
in total and refuses changed nested worktrees.

## Commit and push

C commits the entire index of each marked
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
