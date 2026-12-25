# BLOOD — Keymap contract (v0.1)

Everything declared here is implemented and tested (in `src/keymap_tests.blood`
and/or `src/editor_tests.blood` / `src/main.blood` tests). The key registry
lives in `src/keymap.blood`; editor dispatch lives in `src/editor.blood`.
Out of scope = not implemented, not documented.

## Normal

| Key | Command |
|---|---|
| `h` `j` `k` `l` / arrows | left / down / up / right |
| `w` `b` `e` | next word / previous word / word end |
| `gg` | first line |
| `G` | start of last line (column 0) |
| `0` `$` | line start / line end |
| `i` `a` `A` `I` `o` `O` | enter Insert (variants) |
| `x` | delete char under cursor |
| `dd` `yy` `cc` | delete / yank / change line |
| `d` `y` `c` + motion | operator on motion (`dG`/`yG`/`cG` extend to end of file) |
| `p` `P` | paste after / before |
| `u` `Ctrl-R` | undo / redo (full snapshot: text, cursors, register, dirty, mode, anchor) |
| `v` | Visual |
| `V` | Visual line |
| `Ctrl-V` | Visual-Block |
| `/` | fuzzy finder (overlay) |
| `:` | cmdline (overlay) |
| `H` `L` | previous / next buffer |
| `Ctrl-W s` `Ctrl-W v` `Ctrl-W c` `Ctrl-W o` | split horizontal / vertical / close pane / only pane |
| `Ctrl-W h j k l` | focus pane |
| `Ctrl-W +` / `Ctrl-W -` | resize pane |
| `Esc` | Normal; clear extra cursors and pending operator |

## Insert

| Key | Command |
|---|---|
| `Esc` | back to Normal (extra cursors collapse to the first) |
| printable characters | insert text |
| `Enter` | newline (at every cursor) |
| `Backspace` | delete backwards (at every cursor) |
| arrows | move cursors |
| `/` | fuzzy finder (overlay) |
| bracketed paste | paste text at the cursor(s) |

## Visual / Visual-Block

| Key | Command |
|---|---|
| `Esc` | back to Normal, cursor restored to the pre-visual position |
| `h j k l` / arrows / motions | extend selection |
| `gg` | extend selection to the first line (Visual-Block keeps its column) |
| `G` | extend selection to the last line (Visual-Block keeps its column; Visual/V-line extend to the end of the last line) |
| `d` `x` `y` `c` | delete / delete / yank / change selection |
| `u` `Ctrl-R` | undo / redo (restores the selection as it was) |
| `Ctrl-V` | toggle between Visual and Visual-Block |
| `I` (Visual-Block only) | block insert: one cursor per selected line at the left edge; typing applies live on every line. No fake cursors are drawn on secondary rows in Insert (Neovim-style) |

Multi-cursor: no default keys add cursors above/below in v0.1
(`Ctrl-N`/`Ctrl-X` are not mapped; `Buffer.add_cursor_below/above` exist as API).
Cursors are always unique — colliding cursors merge.

## Cmdline (`:`)

| Command | Action |
|---|---|
| `:e <path>` | open file (reopens the cached copy if open before) |
| `:w` | save |
| `:w <path>` | save as path |
| `:wq` / `:wq!` | save and quit (`:wq` quits only if the save succeeds) |
| `:q` / `:qa` | quit — blocked while unsaved changes exist (loaded or cached), with `E: unsaved changes (use :w to save or :q! to discard)` |
| `:q!` / `:qa!` | force quit, discard unsaved changes |
| `:home` / `:h` | back to the dashboard: editor unloads, buffers stay open in cache (unsaved unnamed buffer blocks this) |
| `:bd` | close buffer |
| `:bnext` `:bprev` | next / previous buffer |
| `Esc` | cancel cmdline |

## Dashboard (overlay)

| Key | Command |
|---|---|
| `j` `k` / arrows | move menu selection |
| `Enter` | activate selected menu item (Find File / New File / Quit) |
| `n` | new file (name prompt) |
| `/` | fuzzy finder |
| `q` | quit (blocked while unsaved changes exist) |
| `:` | cmdline (e.g. `:e <path>`, `:home`) |

If cached buffers have unsaved changes, the dashboard shows a persistent line:
`E: unsaved: <names> (reopen with :e <name>, then save with :w)`.

## Name prompt (overlay, new file)

| Key | Command |
|---|---|
| printable characters | append to name |
| `Backspace` | delete last character |
| `Enter` | confirm (starts editing in Insert) |
| `Esc` | cancel, back to dashboard |

## Picker (overlay)

| Key | Command |
|---|---|
| printable characters | fuzzy query |
| `Backspace` | edit query |
| `↓` / `Ctrl-N` | next result |
| `↑` | previous result |
| `Enter` | open selected |
| `Esc` | close picker |
