# BLOOD — Keymap contract (v0.1)

Ogni tasto dichiarato qui ha un test in `src/keymap_tests.blood` e un comando
nell'enum `bloody.keymap.Command`. Nessuna keybind hardcodata fuori da
`src/keymap.blood`. Fuori scope = non implementato, non documentato.

## Normal

| Tasto | Comando |
|---|---|
| `h` `j` `k` `l` | movimento sinistra / giù / su / destra |
| `w` `b` `e` | parola avanti / indietro / fine parola |
| `gg` `G` | inizio file / fine file |
| `0` `$` | inizio riga / fine riga |
| `i` `a` `A` `I` `o` `O` | entra in Insert (varianti) |
| `x` | cancella carattere sotto cursore |
| `dd` `yy` `cc` | cancella / yank / cambia riga |
| `d` `y` `c` + motion | operatore su motion |
| `p` `P` | incolla dopo / prima |
| `u` `Ctrl-R` | undo / redo |
| `v` | Visual |
| `V` | Visual line (selezione per riga) |
| `Ctrl-V` | Visual-Block |
| `/` | fuzzy finder (overlay) |
| `:` | cmdline (overlay) |
| `H` `L` | buffer precedente / successivo |
| `Ctrl-W s` `Ctrl-W v` `Ctrl-W c` `Ctrl-W o` | split orizzontale / verticale / chiudi / resta |
| `Ctrl-W h j k l` | focus pane |
| `Esc` | torna a Normal / chiudi overlay |

## Insert

| Tasto | Comando |
|---|---|
| `Esc` | torna a Normal |
| caratteri stampabili | inserisci testo |
| `Enter` | nuova riga |
| `Backspace` | cancella indietro |
| bracketed paste | incolla testo |

## Visual / Visual-Block

| Tasto | Comando |
|---|---|
| `Esc` | torna a Normal |
| `h j k l` / motion | estendi selezione |
| `d` `y` `c` | operatore sulla selezione |
| `Ctrl-V` | passa tra Visual e Visual-Block |
| `I` (in Visual-Block) | inserisci su tutte le righe selezionate (multi-cursore per riga) |
| `V` | visual line (selezione per riga) |

Multi-cursor: nessun tasto di default per aggiungere cursori sopra/sotto in v0.1
(`Ctrl-N`/`Ctrl-X` non sono mappati).

## Cmdline (`:`)

| Comando | Azione |
|---|---|
| `:e <path>` | apri file (crea buffer se assente) |
| `:w` | salva |
| `:q` | chiudi vista / esci |
| `:bd` | chiudi buffer |
| `:bnext` `:bprev` | buffer successivo / precedente |

## Dashboard (overlay)

| Tasto | Comando |
|---|---|
| `j` `k` | scorri MRU |
| `Enter` | apri il file selezionato |
| `n` | nuovo file (Insert) |
| `/` | fuzzy finder |
| `q` | esci |
| `:e` | apri file |

## Picker (overlay)

| Tasto | Comando |
|---|---|
| caratteri | query fuzzy |
| `↑/↓` | scorri risultati |
| `Enter` | apri selezionato |
| `Esc` | chiudi |
