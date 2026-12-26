# BLOOD — a personal terminal editor in Blood

A minimal modal editor (Normal / Insert / Visual / Visual-Block) on batatui.
Single wine-on-black theme. See `AGENTS.md` for the contract and
`docs/KEYMAP.md` for keys.

## Build and test

```sh
blood check bloody        # package typecheck/ownership (global `blood check` fails on an upstream batatui bug)
blood test                # 147 unit tests
blood build -o ./bloody
./scripts/smoke.sh        # check + test + build + headless frame + PTY smoke
```

## Usage

```sh
./bloody                  # dashboard (MRU max 10 in $XDG_STATE_HOME/blood/mru)
./bloody file.txt         # open a file
./bloody --frame 80 24    # render a headless 80x24 frame and exit
```

Commands: `:e <path>`, `:w`, `:w <path>`, `:wq`, `:wq!`, `:q`, `:q!`, `:qa`, `:qa!`,
`:bd`, `:bnext`, `:bprev`, `:home` / `:h` (back to the dashboard).

- Quit guards: `:q` / `:qa` (and `q` on the dashboard) are blocked while unsaved
  changes exist — in the loaded buffer or in the buffer cache — with
  `E: unsaved changes (use :w to save or :q! to discard)`.
  `:q!` / `:qa!` force-quit and discard. `:wq` quits only if the save succeeds.
- Visual: `v` (char), `V` (line), `Ctrl-V` (block, `I` inserts on every selected
  line). Undo (`u`) and redo (`Ctrl-R`) restore the pre-edit state exactly,
  including mode and selection anchor — also when pressed inside Visual.
- `G` lands at the start of the last line; operators with `G` (`dG`, …) still
  extend to the end of the file.
- Buffers: `H` / `L` for previous / next buffer.
- Internal splits: `Ctrl-W s` (horizontal, stacked) and `Ctrl-W v`
  (vertical, side by side); `:q` (or `Ctrl-W c`) closes the focused
  pane — on the last pane it quits, guarded against unsaved changes like
  `:qa` — `Ctrl-W o` only pane (named buffers in other panes are flushed to
  the buffer cache, never discarded), focus `Ctrl-W h j k l`, resize
  `Ctrl-W +` / `Ctrl-W -`. `:bd` refuses to delete a dirty buffer
  (`:bd!` forces). Panes are independent: each keeps its own buffer, cursor
  and scroll, and `:e` in a pane opens the file only there.
- Fuzzy finder `f` in Normal and on the dashboard (walk respects `.gitignore`
  + `pkg/fuzzy`). `/` in Normal/Visual is in-file search instead: type the
  pattern, Enter jumps to the next match, `n`/`N` repeat it, and every match
  stays highlighted in all panes (block cursor is not painted on matches).
  Matching is smartcase: a lowercase pattern matches any case, a pattern
  with uppercase letters matches exactly;
  `Esc` in Normal/Visual turns the highlight off (the pattern is kept, `n`/`N`
  turn it back on). In Insert `/` is a plain character.
- Dashboard: wordmark + wine ascii art, menu (Find File / New File / Quit via
  `j`/`k` + Enter), MRU (max 10), `n` new file, `f` finder, `q` quit (guarded).
  If cached buffers have unsaved changes, a persistent line shows their names:
  `E: unsaved: <names> (reopen with :e <name>, then save with :w)`.
- `:home` unloads the editor back to the dashboard but keeps buffers open in
  the in-memory cache (unsaved edits included); an unsaved unnamed buffer
  blocks `:home` instead, since it has no name to come back to.
- Multi-cursor: block-insert (`I` in Visual-Block) edits every selected line
  live and in sync; cursors are always unique (collisions merge). No fake
  cursors are drawn on secondary rows in Insert (Neovim block-insert style) —
  the typed text appearing on every line is the feedback. Adding cursors
  above/below exists as an API in `buffer.blood` (`add_cursor_below` /
  `add_cursor_above`); no default keys in v0.1.

## Theme

One wine palette lives in `src/theme.blood` (no magic colors elsewhere):

- `wine` #802e42 — primary wine (same RGB as the dashboard ascii art):
  status line band, current-line highlight, borders, dirty marker, warnings.
- `wine_bright` #93304a — selection, active tab, active picker/dashboard row.
- Plum #2a1626 — inactive tabs only.
- Every message starting with `E:` renders in bold red accent everywhere;
  other messages keep their normal style.

## LSP

Config in `$XDG_CONFIG_HOME/bloody/lsp.conf` (default `~/.config/bloody/lsp.conf`),
one line per extension: `<ext>=<program> [args...]` (`*=` for all).

```
blood=blood lsp
md=marksman server
```

The client sends `initialize` + `didOpen` on open, pumps server notifications
in the UI loop, and shows `diagnostics: E/W | LSP: name` in the status line.
Without config: `LSP: off`. `didChange` on save and goto-definition are not
wired yet (see `ISSUES.md`).

## Clipboard

`yank` always writes the internal register first, then tries OSC 52 and
falls back to system processes (`pbcopy`, `wl-copy`, `xclip`/`xsel`).
`paste` uses the internal register and the process fallbacks (it does not read
the OSC 52 response).

## Layout

`src/main.blood` entry/loop/integration, `buffer.blood` + `editor.blood`
editing, `view.blood` rendering, `layout.blood` splits, `finder.blood` fuzzy,
`clipboard.blood` OSC52 + fallback, `highlight.blood` syntax,
`lsp_client.blood` + `lsp_session.blood` LSP, `statusline.blood`,
`dashboard.blood`, `theme.blood`, `keymap.blood`.
Details and gaps in `ISSUES.md`, spikes in `docs/SPIKES.md`.
