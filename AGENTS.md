# BLOOD (bloody) — Editor personale in Blood

Editor terminale personale, scritto in Blood (anomalyco/blood), ispirato a
https://github.com/codersauce/red ma ridotto alle sole funzioni usate davvero.
Lingua: codice, commenti, messaggi UI, dashboard e docs del prodotto in inglese.

Questo file è normativo: se una regola qui sotto confligge con un'improvvisazione,
vince questo file. Se una cosa non è verificabile, il risultato è BLOCKED, non un'invenzione.

## 0. Fonti verificate (prima di scrivere codice, leggi quelle del tuo slice)

- Linguaggio: https://github.com/anomalyco/blood — **riferimento READ-ONLY**.
  Non si edita, non si vendorizza e non ci si pusha. Il repo del prodotto è QUESTO.
  Pinned a una revision dichiarata dall'orchestratore nel brief. Pacchetti rilevanti:
  `pkg/fuzzy` (matcher/ranker per picker), `pkg/walk` (walk con .gitignore),
  `pkg/syntax` (lexer veloce, 13 linguaggi, NO Markdown), `pkg/tree_sitter`
  (alpha, grammatiche `.bstb` ABI 14/15), `pkg/jsonrpc` (trasporto-agnostico,
  il framing Content-Length stdio è compito nostro), `pkg/terminal`, `pkg/tui`.
- TUI: https://github.com/orhun/batatui — port Blood di Ratatui.
  Dipendenza via workspace sibling o `Dep { source: .Git { url: "https://github.com/orhun/batatui", ... }, allow_ffi: true }`,
  revision pinnata in `package.lock`. API confermate: `rect`, `Terminal.frame`,
  `Frame.render_widget` / `render_stateful_widget`, Layout con constraints,
  Text (Span/Line/Paragraph), `TestBackend`, `Application`/`run_app`,
  Options per mouse/focus/bracketed-paste. **Non esiste un widget textarea/editor:
  il widget di editing lo scriviamo noi** come StatefulWidget custom.
- Reference UX (NON da portare): https://github.com/codersauce/red
  (Rust, Helix mode, agenti, plugin Lua, git workspace, sessioni — tutto fuori scope).
- Metodo agenti: https://github.com/backnotprop/pstack
  (`skills/swarm/SKILL.md`, `skills/poteto-mode/SKILL.md`). Questo file ne codifica
  le regole essenziali; se il checkout pstack è disponibile, leggile in originale.

Blood è pre-alpha: niente backward compatibility tra versioni. Pinna la versione
esatta del compilatore (package/toolchain) e dichiarala in ogni brief.
Prima di usare qualsiasi simbolo Blood/batatui: `blood guide <topic>`,
`blood map --sig '...'`, `blood show ...`. Mai inventare API.

## 1. Scope v0.1 — solo questo

Must-have:
- Modal editing: Normal, Insert, Visual, Visual-Block. Niente altri modi.
- Buffer: open/close/switch (`:e :w :q :bd :bnext :bprev`), dirty flag, undo/redo base.
- Motion/operatori minimi documentati in `docs/KEYMAP.md` (hjkl e frecce, w/b/e, gg/G, 0/$,
  i/a/A/I/o/O, x, dd/yy/cc e operatori con motion, p/P, u/Ctrl-R, v, Ctrl-V).
  La keymap in docs è il contratto: ogni tasto dichiarato ha un test.
- Multi-cursor: aggiungi sopra/sotto (Ctrl-N/Ctrl-X), edita su tutti i cursori, Esc pulisce.
- Yank/paste con clipboard di sistema (vedi §5).
- Split pane **interni all'editor** (§4): tree di layout, crea/chiudi/focus/resize.
- Fuzzy finder `/` (slash, anche in Normal e dalla dashboard): `pkg/walk` + `pkg/fuzzy`, rispetta .gitignore. Solo lista + Enter.
- Relative line numbers sempre attive.
- Highlighting: fast path `pkg/syntax`; tree-sitter solo se lo spike (§7) trova le grammatiche.
- LSP client minimale: initialize, didOpen/didChange, diagnostics (contatore in status line),
  goto-definition se il server lo offre. Server esterni via stdio (es. marksman per Markdown,
  `blood lsp` per Blood), configurati in un file semplice, mai hardcodati in giro.
- **Status line in basso, sempre visibile**: `-- MODE -- | percorso [+dirty] | Ln Col |
  cursori: N | diagnostici: E/W | LSP: nome/stato | messaggio`.
  Riga separata sopra la status line per cmdline `:…` e messaggi. Niente git branch (fuori scope).
- Dashboard di avvio (nessun file aperto): wordmark BLOOD rosso/nero, MRU recenti
  (max 10, file di stato piccolo in XDG_STATE_HOME/blood/, niente session restore),
  azioni rapide (nuovo file, `/` fuzzy finder, quit), hint keymap essenziali.
- Tema unico "Blood": rosso su nero, grigi per il resto. I tone di `pkg/syntax`
  si mappano su sfumature di rosso/grigio. Nessun tema arcobaleno, nessun theme picker.

Esplicitamente FUORI scope (richiederlo = BLOCKED, non implementare "tanto per sicurezza"):
Helix mode, git integration, agenti AI nell'editor, plugin system, language pack/catalog,
tutorial/command-discovery UI, versione desktop, crash recovery/session persistence
(lo fa Zellij/tmux), rendering fancy del Markdown (tabelle/immagini/conceal),
**split nativi del terminale (Ghostty/tmux/Zellij) e qualsiasi controllo del terminale
ospitante**, qualsiasi complessità "ThePrimeagen-tier" non in lista.

## 2. Architettura fissata (non ridiscutere in parallelo)

- `src/main.blood` — entry, parsing args (file opzionali), avvio app.
- `src/buffer.blood` — testo come `Vec<str>` righe; cursore `(riga, colonna grapheme)`;
  invarianti UTF-8 solo al confine IO. Logica pura, testabile con MemFs.
- `src/editor.blood` — state machine dei 4 modi + overlay (cmdline, picker, dashboard
  sono overlay, NON modi di editing). Un solo enum `Mode`, stati illegali impossibili.
- `src/keymap.blood` — registro unico tasto→comando. Picker, dashboard e status line
  leggono da qui. Nessuna keybind hardcodata altrove.
- `src/view.blood` — StatefulWidget custom: righe, numeri relativi, selezioni,
  cursori multipli, scrolloff minimo. Solo rendering, nessuna logica di editing.
- `src/layout.blood` — albero split (leaf = vista su un buffer; split h/v; focus; resize).
- `src/finder.blood` — walk + fuzzy + lista buffer + MRU.
- `src/statusline.blood` — costruzione stringa status line + cmdline/messaggi.
- `src/dashboard.blood` — rendering + azioni rapide.
- `src/clipboard.blood` — OSC 52 + fallback (§5).
- `src/lsp_client.blood` — framing `Content-Length` su stdio + `pkg/jsonrpc`.
- `src/highlight.blood` — mappatura syntax/tree-sitter → Span con tema Blood.
- `src/theme.blood` — token colore unici. Nessun colore magico sparso nel codice.
- Test: sibling `*_tests.blood` per logica pura; per la UI `TestBackend` di batatui
  con asserzioni su frame 80x24 e su contenuto status line (testa comportamento, non dettagli).

Blood skill (obbligatoria): `pub`/`priv`, call site con `mut`/`move`,
`.len()`, `get_view`/`get_cloned`, `loop (i: u64 = 0) { continue(i+1) }`,
servizi dichiarati con `needs { ... }` / `fails { ... }`, `provide { ... }` nei test.
Niente `let mut`, niente API immaginarie. Inner loop: `blood test`.
Gate finale (§6): `blood check` + `blood lint` + `blood build`.

## 3. Workflow obbligatorio: 5 subagent in parallelo, poi merge reale

Ogni task di implementazione usa SEMPRE 5 subagent (principio pstack `swarm`:
Frame → Fan-out → Aggregate → Report). Anche per task piccoli: gli slice si
riducono, il numero no (slice vuoto = verifica/audit read-only con report scritto).

Fase 0 — Contratti gelati (orchestratore, prima del fan-out):
L'orchestratore atterra su un integration branch i soli contratti condivisi:
manifest/workspace, enum Mode, registro keymap (scheletro), token tema,
interfacce layout/statusline/buffer. I subagent implementano dietro questi
contratti; nessuno ridisegna un tipo condiviso nel proprio branch.

Fan-out — un subagent = un worktree = un branch = slice disgiunti:
- `git worktree add ../bloody-wt/<slice> -b feat/<slice> <SHA-base-pinnato>`
- A `core`: buffer.blood, editor.blood (modi, motion, operatori, undo, multi-cursor).
- B `shell`: main.blood, view.blood, statusline.blood, dashboard.blood, theme.blood.
- C `finder`: finder.blood (picker, buffer switch, MRU).
- D `layout`: layout.blood, clipboard.blood, integrazione keymap.
- E `lang`: highlight.blood, lsp_client.blood (con gli spike del §7 già risolti/falliti).
File fuori dal proprio slice: vietati in scrittura. File condivisi: solo l'orchestratore.
In OpenCode i worker sono subagent general-purpose nel proprio worktree
(mapping pstack per harness non-Cursor); modello ereditato dal padre salvo
indicazione esplicita dell'utente. Brief autonomi: ogni brief contiene il §8 compilato.

Aggregate + merge (solo l'orchestratore):
1. Legge ogni report; un report senza evidenze (output test/comandi) viene
   respawnato una volta con subagent fresco; alla seconda assenza = gap dichiarato.
   Un gap non è un pass. Worker caduto: si prosegue con N-1 annotandolo.
2. Rivedere personalmente ogni diff prima di accettarlo.
3. Merge sequenziale sull'integration branch, ordine dichiarato in Frame
   (dipendenze prima), UN branch alla volta. Dopo OGNI merge:
   `blood check && blood test && blood lint` + smoke headless/PTY.
4. Conflitto di merge: STOP. Vietati `--ours`/`--theirs` alla cieca e force-push
   su branch condivisi. Si assegna un fix a un subagent fresco sullo stesso branch
   slice (rebase sulla nuova base), poi si ri-tenta il merge.
5. Solo alla fine merge integration → `main`. Gate completo (§6) prima di dichiarare done.

Regole pstack incorporate: forma dei dati prima della logica; cambiamento più
piccolo che risolve il problema (niente astrazioni preventive); verifica
sull'artefatto vero, non "compila quindi funziona"; root cause, non rattoppi;
prima di chiudere rileggi il diff e taglia codice/astrazioni superflue (auto-deslop).

## 4. Split pane: solo interni all'editor

- Unici split supportati in v0.1: quelli interni, via Layout di batatui +
  albero in `layout.blood` (Ctrl-W s/v/c/o, focus con Ctrl-W hjkl, resize +/-).
  Leaf = vista su un buffer; cursori/selezioni per-vista, buffer condivisi tra viste.
- **Niente split nativi del terminale**: l'editor non crea, non controlla e non
  presume split di Ghostty/tmux/Zellij o di qualsiasi altro terminale ospitante.
  Nessuna shell-out per simulare tasti, nessuna keybind del terminale documentata
  come feature. Se l'utente splitta il terminale a mano sono istanze separate:
  non è un caso supportato né testato, e non deve rompere nulla (l'editor resta
  una normale app fullscreen a schermo alternativo).
- L'editor non deve mai richiedere o rilevare un terminale specifico per il layout:
  stessa UI in qualsiasi terminale UTF-8, tmux, Zellij o SSH inclusi.

## 5. Clipboard

1. OSC 52 in scrittura su yank (sequenza standard dei terminali moderni).
   Lettura OSC 52 su paste, con fallback.
2. Fallback via processi `std.sys.Process` con argomenti separati (mai stringhe shell):
   macOS `pbcopy`/`pbpaste`, poi `wl-copy`/`wl-paste`, poi `xclip`/`xsel`.
3. Paste da terminale in Insert: bracketed paste (Options di batatui).
4. Yank scrive SEMPRE anche nel registro interno: l'editor deve funzionare
   anche con clipboard di sistema assente, segnalandolo in status line.

## 6. Verifica (gate, in quest'ordine)

- Inner loop per slice: `blood test` (targeted) nel proprio worktree.
- Smoke UI headless per slice con rendering: frame plain/TestBackend 80x24
  salvato nel report del worker.
- Gate finale di merge: `blood check && blood test && blood lint && blood build`,
  più PTY smoke: avvio senza file (dashboard), `:e`, typing, `:w`, quit.
- `package.lock` committato con revisioni pinnate di batatui e dei pkg Blood.
- Report finale dell'orchestratore: tabella slice/branch/SHA/verdetto,
  ordine di merge, esiti gate, gap dichiarati, prossimo passo più piccolo.

## 7. Spike obbligatori prima di promettere (slice E, esiti nel report)

1. Compat consumer: un mini-package che usa batatui come da CONTRIBUTING upstream
   compila e gira con la versione Blood pinnata? Se no → BLOCKED con errore esatto,
   si rivaluta `pkg/tui` di Blood. Non si patcha batatui in silenzio.
2. Tree-sitter: esistono/producibili grammatiche `.bstb` per Markdown e Blood?
   Se no → fallback `pkg/syntax` (Markdown: plain + heading emphasis custom minima
   in highlight.blood) e si registra ISSUES. Niente FFI C extra senza approvazione.
3. LSP: framing stdio verso `blood lsp` e marksman funziona con `pkg/jsonrpc`?
   Se no → editor utilizzabile con LSP off, status line lo dichiara. Non inventare server.

## 8. Template brief per subagent (compilare integralmente)

    GOAL: <una frase: cosa deve esistere a fine slice>
    BASE: <SHA pinnato>  BRANCH: feat/<slice>  WORKTREE: ../bloody-wt/<slice>
    OWNED (scrivi SOLO qui): <elenco file>
    FORBIDDEN: file condivisi, branch altrui, upstream anomalyco/blood e batatui in scrittura
    READ FIRST: AGENTS.md §2/§7 pertinenti; `blood guide ...` / `blood map --sig ...`;
                file upstream indicati: <pkg/fuzzy README, batatui src/layout.blood, ...>
    DO: <slice concreto, contratto da rispettare, spike se applicabile>
    VERIFY: <comandi esatti + smoke atteso; incolla output nel report>
    REPORT: PASS | ISSUES | BLOCKED — con evidenze (test, frame headless, SHA commit).
            BLOCKED richiede il motivo esatto e cosa sbloccherebbe. Mai dichiarare
            PASS su codice non eseguito.

## 9. Criteri di accettazione v0.1 (uno per must-have, tutti testati)

Aprire/salvare/chiudere/cambiare file; 4 modi con transizioni tastiera testate;
operatori su motion; multi-cursor edita su più righe; split interni crea/focus/chiudi/resize;
finder apre il file giusto da query fuzzy; yank finisce nella clipboard di sistema
(OSC52 o pbcopy/wl-copy verificato a mano nel PTY smoke);
numeri relativi corretti a ogni scroll; status line aggiornata a ogni cambio modo/buffer;
dashboard mostra MRU reali; diagnostica LSP appare nel contatore (o LSP:off dichiarato);
nessuna regressione fuori scope: nessun riferimento a git/agent/plugin/split nativi nel codice.
