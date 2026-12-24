# BLOOD — editor terminale personale in Blood

Editor modale minimale (Normal / Insert / Visual / Visual-Block) su batatui.
Tema unico rosso/nero. Vedi `AGENTS.md` per il contratto e `docs/KEYMAP.md` per i tasti.

## Build e test

```sh
blood check bloody        # typecheck/ownership del package (blood check globale fallisce per bug upstream batatui)
blood test                # 108 unit test
blood build -o ./bloody
./scripts/smoke.sh        # check + test + build + frame headless + PTY smoke
```

## Uso

```sh
./bloody                  # dashboard (MRU max 10 in $XDG_STATE_HOME/blood/mru)
./bloody file.txt         # apri file
./bloody --frame 80 24    # frame headless 80x24 ed esci
```

Comandi: `:e <path>`, `:w`, `:w <path>`, `:wq`, `:q`, `:q!`, `:qa`, `:bd`, `:bnext`, `:bprev`.
Split: `Ctrl-W s` / `Ctrl-W v` / `Ctrl-W c` / `Ctrl-W o`.
Fuzzy finder `Ctrl-P` (walk rispetta `.gitignore` + `pkg/fuzzy`).

## LSP

Config in `$XDG_CONFIG_HOME/bloody/lsp.conf` (default `~/.config/bloody/lsp.conf`),
una riga per estensione: `<ext>=<programma> [argomenti...]` (`*=` per tutte).

```
blood=blood lsp
md=marksman server
```

Il client invia `initialize` + `didOpen` all'apertura e `didChange` su `:w`,
mostra `diagnostici: E/W | LSP: nome` nella status line. Senza config: `LSP: off`.

## Struttura

`src/main.blood` entry/loop/integrazione, `buffer.blood`+`editor.blood` editing,
`view.blood` rendering, `layout.blood` split, `finder.blood` fuzzy, `clipboard.blood`
OSC52+fallback, `highlight.blood` sintassi, `lsp_client.blood`+`lsp_session.blood` LSP,
`statusline.blood`, `dashboard.blood`, `theme.blood`, `keymap.blood`.
Dettagli e gap in `ISSUES.md`, spike in `docs/SPIKES.md`.
