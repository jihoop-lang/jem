# Customize Jem

Jem reads its layout and controls from `apps.jem`. Changing a profile's base
keeps the same tab placement, sidebar, terminal split and command palette.
Omitted layout settings use Jem's defaults for every base.

To choose a profile without restarting, run **Alt+X** → `load-theme`, type
a name or a JSON path and press **Enter**. `reload-theme` reads that choice
again after a temporary preset or file edit. Run `load-theme` with a blank
answer to return to your launch settings. Jem keeps unsaved buffers, undo
history and running shells.

The commands `theme-iris` and `theme-light` temporarily load a built-in
profile with Jem's default layout.
`--check-theme NAME|FILE` validates the JSON, referenced assets and any
independent terminal profile without a display, shell or `init.jhp`.

## Choose a profile

Jem uses the first entry available, in order.

1. `--theme NAME` or `--theme PATH`
2. `JEM_THEME`
3. `$XDG_CONFIG_HOME/jem/theme.json`
4. `GUI_THEME`
5. `$XDG_CONFIG_HOME/gui/theme.json`
6. `iris`

The default configuration directory is `~/.config`. A name can be a preset
or an installed directory under `$XDG_CONFIG_HOME/gui/themes/NAME/theme.json`.
The `theme` field can also select an installed name or a built-in profile.
Asset paths are relative to the profile directory. Jem uses project-local
themes only when selected explicitly.

Use `~/.config/jem/theme.json` for Jem alone. In a shared file,
`overrides.jem` can choose a different base and override shared colors,
fonts, icons or drawing rules.

## Edit the layout

Each field in `apps.jem` is optional. Unknown keys, duplicate entries in
a group and values outside the accepted range produce a diagnostic.

| Field | Values and behavior |
| --- | --- |
| `tabs` | `top`, `bottom`, `left`, `right` or `hidden`. The last choice hides both tabs and toolbar. |
| `tab_width` | 160–360 px for a vertical rail, default 184. A narrow window temporarily uses top tabs. |
| `tab_height` | 28–72 px per vertical tab, default 36. Short windows keep room for the active tab. |
| `tab_indicator` | `block` (default), `line`, `plain` or `raised`. |
| `tab_close` | Show the close button on the active tab, default `true`. **Ctrl+W** remains available. |
| `raised_controls` | Use raised toolbar and Git buttons and framed selections in the tree and centered palette, default `false`. |
| `mode_badge` | Put the mode in a badge in a custom or compact status line, default `false`. |
| `toolbar` | Ordered array of `new`, `explorer`, `markdown`, `terminal`, `git`, `buffers` and `commands`. Omit actions to hide them. `[]` keeps only tabs. |
| `sidebar`, `sidebar_width` | `left` or `right`, 164–960 px. Use **Alt+E** to open it. Drag the inside edge to resize. |
| `row_height` | 24–60 px for file and outline rows. |
| `palette` | `center` opens a floating list below its search field. `bottom` opens the list above the footer. Arrow keys follow the visible order. |
| `status` | `classic`, `compact`, `hidden` or a nonempty group of `left` and/or `right` lists. |
| `font_size`, `line_gap` | 10–34 px and 0–16 extra px between source lines. **Ctrl+0** returns to the configured size. |
| `column_width` | Center a 260–2400 px source column including the gutter. The default `0` uses the available width. Long lines scroll horizontally. |
| `document_padding` | Reserve 0–144 px around the source column. The padding shrinks on narrow or short panes. |
| `line_numbers`, `indent_guides`, `highlight_line` | `true` or `false`. |
| `background_image`, `image_opacity` | A local image path and opacity from 0–100, default 18. The image fills the source pane and stays fixed while the text scrolls. |
| `terminal_panel`, `terminal_percent` | `bottom` or `right`, 20–75 percent. A narrow pane moves the terminal below the editor. Use **Ctrl+Shift+Backtick** to toggle the split. |
| `terminal_theme` | `inherit`, `jterm`, a preset, an installed name or a JSON path. |
| `colors` | Editor-specific roles from the next section. |

Choose status items from `mode`, `file`, `modified`, `position`, `selection`,
`encoding`, `size`, `zoom` and `theme`. The rightmost item has priority on
small windows. Prompts, confirmations and image controls can still appear
when the status line is hidden. Git temporarily uses a full-width top strip
for its workspace. **Alt+X** and **Alt+B** still work with every button hidden.

## Colors, fonts and icons

Shared `colors` set interface roles such as `background`, `surface`, `text`,
`selected` and `accent`. Use `#RGB` or `#RRGGBB`. Add editor roles under
`apps.jem.colors`.

| Area | Roles |
| --- | --- |
| Source | `caret`, `current_line`, `guide`, `gutter`, `match` |
| Jihoop and fenced code | `keyword`, `value`, `literal`, `comment`, `declaration`, `punctuation` |
| Markdown preview | `heading`, `link`, `quote`, `code`, `math` |
| Git diff | `added`, `removed` |

Set top-level `font` for interface text and `mono_font` for editor cells.
An explicit `mono_font` takes precedence over `JEM_FONT`. The `icons` table
maps individual icon names to image paths.

Shared `controls` style GUI widgets such as the buffer picker. Jem's own tab
strip uses `apps.jem.tab_indicator`. For raised controls, `metrics.depth`
sets the shadow height and `metrics.motion_ms` sets the release duration.
Set the duration to 0 to disable animation.

## Drawing rules

The `parts` table accepts `jem.tab`, `jem.tool` and `jem.command`. Rules
replace the background of each tab, toolbar button or command row. They
keep the original actions and pointer targets, including the tab close button.

Each rule requires `layers`, drawn in order. An empty array leaves the
background clear. Use `inset` for left, top, right and bottom padding and
`ink` for foreground color. Layers can specify `fill`, `edge`, `size`,
`inset`, `opacity`, `radius`, `stroke`, `path` and `when`. The states
`selected`, `hover` and `focused` apply to all three parts. Tabs and tools
also support `pressed`. On tabs, `accent` marks unsaved changes.

## Keep your shells running

By default embedded terminals inherit Jem's profile and monospaced font.
Set `terminal_theme` to `jterm` to use the standalone terminal's normal
profile lookup, including `JTERM_THEME`. A named theme or JSON path selects
a specific independent terminal profile. Independent profiles use
`apps.jterm` for the palette, cursor, padding and background. Jem still
owns the tab controls and panel layout.

## Reload safely

Use **Alt+X** → `reload-theme` after editing the file. **F5** in the text
editor also reloads trusted [Jihoop extensions](extensions.md). A bad theme
leaves the previous layout in place and explains the error in the footer
and on stderr. If the initial theme fails, Jem starts in Iris and retries
the original choice on reload.

Theme JSON cannot run commands. `--safe-mode` still accepts static themes
with extensions and the language server disabled.
