# BLOOD (bloody) — Editor personale in Blood

Editor terminale personale, scritto in Blood (anomalyco/blood), ispirato a
https://github.com/codersauce/red ma ridotto alle sole funzioni usate davvero.
Lingua: codice, commenti, messaggi UI, dashboard e docs del prodotto in inglese
(`README.md` incluso). Questo file interno resta in italiano.

Questo file è normativo: se una regola qui sotto confligge con un'improvvisazione,
vince questo file. Se una cosa non è verificabile, il risultato è BLOCKED, non un'invenzione.

## Regole generali (sempre valide, per ogni task)

1. **Cambiamento più piccolo che risolve il problema.** Niente refactor, astrazioni
   preventive, riscritture di file condivisi o "migliorie" fuori scope per un fix
   locale. Se il task lascia una scelta aperta, prendi l'opzione più semplice e
   dichiarala in una riga nella risposta finale.
2. **Domanda/consiglio ≠ modifica.** A una domanda si risponde, non si edita.
   Si edita solo quando viene chiesto un cambiamento. Le correzioni esplicite
   dell'utente restano attive finché non vengono revocate.
3. **Fonti prima del codice.** Prima di usare qualsiasi simbolo/API Blood o
   batatui: `blood guide <topic>`, `blood map --sig '...'`, `blood show ...`.
   Mai inventare API. upstream (anomalyco/blood, batatui) è READ-ONLY: mai
   editarlo, vendorizzarlo, patcharlo in silenzio o pusharci.
4. **Forma dei dati prima della logica; root cause, non rattoppi.** Prima di
   chiudere rileggi il diff intero e taglia codice/astrazioni superflue
   (auto-deslop): niente codice morto lasciato in giro.
5. **Evidenza prima della conclusione.** Verifica con esecuzione vera
   (`blood test`, check/smoke pertinente — §6) e riporta l'output. Mai
   dichiarare PASS su codice non eseguito. Un gap dichiarato non è un pass;
   se una cosa non è verificabile il risultato è BLOCKED con il motivo esatto.
6. **Contratti unici, niente duplicazioni.** Colori solo dai token di
   `theme.blood` (nessun RGB magico altrove), keybind solo da `keymap.blood`,
   messaggi `E:` rossi solo via `message_style`, guardie quit/avvisi unsaved
   solo via gli helper di `main.blood`. Una regola = una fonte.
7. **Test col contratto.** Ogni comportamento dichiarato (keymap, comandi,
   guardie, palette) ha un test che lo fissa; test su comportamento, non su
   dettagli interni. Per helper con `needs { Env, Fs }` testa le funzioni pure
   esposte invece di cablare servizi multipli nei test (§2).
8. **Lingua.** Docs/codice/UI di prodotto in inglese (`README.md`, `docs/`,
   stringhe UI); questo file è l'unico documento interno in italiano.
9. **Git e pinning.** `package.lock` con revisioni pinnate committato; mai
   `--ours`/`--theirs` ciechi, mai force-push su branch condivisi, mai commit
   o push non richiesti esplicitamente dall'utente.
10. **Scope è scope (§1).** Richieste fuori scope = BLOCKED da dichiarare,
    non implementazioni "tanto per sicurezza" (niente git/agent/plugin,
    niente split nativi del terminale, niente cursori finti in Insert).

## 0. Fonti verificate (prima di scrivere codice, leggi quelle del tuo slice)

- Linguaggio: https://github.com/anomalyco/blood — **riferimento READ-ONLY**.
  Non si edita, non si vendorizza e non ci si pusha. Il repo del prodotto è QUESTO.
  Pacchetti rilevanti: `pkg/fuzzy` (matcher/ranker per picker), `pkg/walk` (walk con
  .gitignore), `pkg/syntax` (lexer veloce, 13 linguaggi, NO Markdown), `pkg/tree_sitter`
  (alpha, grammatiche `.bstb` ABI 14/15), `pkg/jsonrpc` (trasporto-agnostico,
  il framing Content-Length stdio è compito nostro), `pkg/terminal`, `pkg/tui`.
- TUI: https://github.com/orhun/batatui — port Blood di Ratatui, dipendenza pinnata
  in `package.lock`. API confermate: `rect`, `Terminal.frame`,
  `Frame.render_widget` / `render_stateful_widget`, Layout con constraints,
  Text (Span/Line/Paragraph), `TestBackend`, `Application`/`run_app`,
  Options per mouse/focus/bracketed-paste. **Non esiste un widget textarea/editor:
  il widget di editing lo scriviamo noi** come StatefulWidget custom.
- Reference UX (NON da portare): https://github.com/codersauce/red
  (Rust, Helix mode, agenti, plugin Lua, git workspace, sessioni — tutto fuori scope).
- Metodo agenti: https://github.com/backnotprop/pstack (solo come riferimento
  per slice grandi, vedi §3; per task piccoli il workflow è diretto, vedi §3).

Blood è pre-alpha: niente backward compatibility tra versioni.
Prima di usare qualsiasi simbolo Blood/batatui: `blood guide <topic>`,
`blood map --sig '...'`, `blood show ...`. Mai inventare API.

## 1. Scope v0.1 — solo questo

Must-have:
- Modal editing: Normal, Insert, Visual, Visual-Block. Niente altri modi.
- Buffer: open/close/switch (`:e :w :q :qa :bd :bnext :bprev`), dirty flag.
- Cmdline `:home` / `:h`: torna alla dashboard **scaricando l'editor**
  (buffer vuoto, `has_file = false`), ma i buffer restano aperti in cache/lista
  (`App.buffers`/`buffer_names`, modifiche incluse) e si riaprono da lì.
  Un buffer senza nome e dirty blocca `:home` con
  `E: unsaved new buffer (use :w name)`: non ha chiave di cache per ritrovarlo.
- Guardie di uscita: `:q` chiude il **pannello focale** (sull'ultimo pannello
  equivale a uscire), `:qa` esce dall'app; entrambi (e `q` in dashboard) sono
  bloccati se esistono modifiche non salvate (buffer caricato, slot pannelli
  **o** cache) con messaggio
  `E: unsaved changes (use :w to save or :q! to discard)` — su disco resta la
  versione vecchia, la cache è RAM volatile. Chiudere un pannello con file
  con nome dirty lo flusha in cache (recuperabile); con buffer senza nome
  dirty è bloccato come `:home`. `:q!` / `:qa!` forzano e scartano.
  `:wq` salva e poi chiude il pannello/chiude l'app solo se il salvataggio
  riesce; `:wq!` forza. Stessa logica per `Ctrl-W c`.
  `:bd` su buffer dirty è bloccato con
  `E: unsaved changes (use :w to save or :bd! to discard)` (stile E89 di Vim);
  `:bd!` forza e rimuove anche la cache e gli slot con lo stesso nome.
- Dashboard: se ci sono buffer dirty in cache, riga persistente (calcolata a
  ogni disegno da `App.unsaved_names`, non un messaggio transitorio):
  `E: unsaved: <nomi> (reopen with :e <name>, then save with :w)`.
- Motion/operatori in `docs/KEYMAP.md`: hjkl e frecce, w/b/e, gg/G, 0/$,
  i/a/A/I/o/O, x, dd/yy/cc e operatori con motion, p/P, u/Ctrl-R, v, Ctrl-V.
  Regole stabilite:
  - `G` atterra a **inizio ultima riga** (colonna 0); gli operatori con `G`
    (`dG`/`yG`/`cG`) estendono comunque la destinazione a fine file.
  - In Visual/Visual-Block `G` come estremo di selezione arriva a **fine
    ultima riga** (altrimenti l'ultima riga resterebbe fuori dalla copia) e
    `gg` estende la selezione a inizio file, anche verso l'alto; selezioni
    da inizio-riga a inizio-riga copiano/cancellano righe intere, e il
    registro multi-riga include le righe intermedie. Eccezione Visual-Block:
    `G`/`gg` mantengono **sempre** la colonna del blocco, anchor a inizio
    riga incluso (il rettangolo non si allarga in orizzontale; le righe
    intere dall'alto si copiano con `V`+`G`).
  - `Esc` da Visual/Visual-Block/`V` ripristina il cursore alla posizione
    pre-visual (`visual_origin`, salvato anche negli snapshot undo).
  - Ogni tasto dichiarato in KEYMAP ha un test.
- Undo/redo **fedeli allo snapshot**: `u`/`Ctrl-R` ripristinano testo, cursori,
  registro, dirty, **modo e anchor** — undo dopo un edit in Visual/Visual-Block
  riporta la selezione, non atterra in Normal. `u`/`Ctrl-R` funzionano anche
  in Visual/Visual-Block (in Insert restano testo/controlli normali).
- Multi-cursor:
  - `I` in Visual-Block crea un cursore per riga al bordo sinistro; la sessione
    edita in sincrono su tutte le righe (typing, backspace, newline, frecce).
  - Invariante stile Zed: i cursori sono **sempre unici** — se due collidono
    si fondono (`dedupe_cursors` in `buffer.blood`), mai edit doppio sullo
    stesso spot.
  - **Rendering stile Neovim**: in Insert non si disegnano cursori finti sulle
    righe secondarie (niente glifi `│` inseriti, niente celle colorate, niente
    shift del testo). Solo la barra terminale vera sulla primaria, posata dal
    caller; sulle secondarie il feedback è il testo che compare dal vivo.
    La barra "a linea tra caratteri" stile GUI non è riproducibile in griglia
    terminale senza nascondere glifi o shiftare le righe: vietato simularla.
  - Nessun tasto di default per aggiungere cursori sopra/sotto: solo API
    `Buffer.add_cursor_below/above` (testate), `Ctrl-N`/`Ctrl-X` non mappati.
- Yank/paste con clipboard di sistema (vedi §5).
- Split pane **interni all'editor** (§4): tree di layout, crea/chiudi/focus/resize.
- Fuzzy finder `f` (solo Normal e dashboard; in Insert `f` resta testo):
  `pkg/walk` + `pkg/fuzzy`. `/` in Normal/Visual è ricerca nel file
  (prompt dedicato, `n`/`N` per ripetere, substring semplice smartcase
  per v0.1,
  tutte le occorrenze evidenziate in ogni pannello con `search_hl`, cursore
  non dipinto sulle celle delle match — barra terminale Insert invariata;
  `Esc` in Normal/Visual spegne l'evidenza (`hlsearch = false`, pattern
  conservato per `n`/`N` che la riaccendono al salto);
  in Insert `/` è un carattere normale.
  rispetta .gitignore. Solo lista + Enter. Da dashboard `f` apre il finder
  (non è un comando "riapri il non salvato": i file con nome si riaprono da lì
  perché `App.open` pesca la copia in cache).
- Relative line numbers sempre attive.
- Highlighting: `pkg/syntax`; tree-sitter solo se lo spike (§7) trova grammatiche.
- LSP client minimale: initialize, didOpen/didChange, diagnostics (contatore in
  status line), goto-definition se il server lo offre. Server esterni via stdio
  (es. marksman per Markdown, `blood lsp` per Blood), configurati in un file
  semplice, mai hardcodati in giro.
- Status line in basso, sempre visibile, banda **vino** (`statusbar_bg()`):
  badge modo | percorso [edited] | diagnostici | LSP | posizione.
  Segmento showcmd a sinistra della diagnostica, separato da `│`: mostra la
  combinazione in corso (pending/`^W`) o l'ultima sequenza completata
  (operatori `dG`/`dd`, singoli `G`/`x`, frecce `<Down>`, `^Ws`…) finché non
  premi un altro tasto (`Editor.cmd_display` + `last_cmd`).
  Riga separata sopra per cmdline `:…` e messaggi. Niente git branch (fuori scope).
- Messaggi: **ogni messaggio che inizia con `E:` è reso in accent rosso bold**
  ovunque compaia (riga messaggi editing e dashboard, helper `message_style`
  in `main.blood`); gli altri messaggi mantengono lo stile precedente.
- Dashboard di avvio (nessun file aperto): wordmark, ascii art vino
  (`theme.wine()`), menu Find File / New File / Quit (`j`/`k` + Enter, `n`, `f`, `q`),
  MRU recenti max 10 in XDG_STATE_HOME/blood/mru, niente session restore.
- Tema unico "Blood" — token in `theme.blood`, nessun colore magico fuori da lì:
  - vino principale `wine()` **#802e42** (128,46,66) — lo stesso RGB dell'ascii
    art in dashboard: banda statusline, riga corrente (tutta, sfondo compreso),
    numero di riga corrente, bordi, dirty marker, avvisi.
  - `wine_bright()` **#93304a** — selezione Visual/Visual-Block, riga attiva
    in picker/dashboard, tab attiva: deve restare distinguibile dalla riga
    corrente in vino (rapporto texture insufficiente = bug, vedi test tema).
  - prugna #2a1626 — solo tab inattive; mai per selezione
    o superfici attive (era 1.17:1 vs fondo: invisibile).
  - `search_hl` ambra `#ffe6a3` su nero bold — evidenziazione occorrenze
    ricerca, distinta da selezione e riga corrente.
  - rosso `#ff4258` per errori/badge Normal; rosa per errori diagnostica su
    vino (`diag_error`: contrasto del rosso pieno sul vino è 2.59:1, troppo poco).

Esplicitamente FUORI scope (richiederlo = BLOCKED, non implementare "tanto per sicurezza"):
Helix mode, git integration, agenti AI nell'editor, plugin system, language pack/catalog,
tutorial/command-discovery UI, versione desktop, crash recovery/session persistence
(lo fa Zellij/tmux), rendering fancy del Markdown (tabelle/immagini/conceal),
**split nativi del terminale (Ghostty/tmux/Zellij) e qualsiasi controllo del terminale
ospitante**, cursori multicursore disegnati finti in Insert, qualsiasi complessità
"ThePrimeagen-tier" non in lista.

## 2. Architettura fissata (non ridiscutere in parallelo)

- `src/main.blood` — entry, parsing args (file opzionali), loop terminale,
  integrazione App (buffer multipli/cache, cmdline, guardie quit, `:home`).
- `src/main.blood` inoltre: `has_unsaved`/`unsaved_names`/`unsaved_warning`/
  `quit_blocked` (unica fonte per guardie e avviso dashboard), `message_style`
  (unica fonte per il rosso degli `E:`), `sync_active_pane`/`load_pane`/
  `propagate_live`/`retag_active_pane` (stato per-pannello) e
  `pane_quit`/`only_pane`/`split_pane`/`focus_move` (operazioni pannelli).
- `src/buffer.blood` — testo come `Vec<str>` righe; cursore `(riga, colonna)`;
  logica pura, testabile con MemFs. Invariante cursori unici centralizzata qui.
- `src/editor.blood` — state machine dei 4 modi + overlay (cmdline, picker e
  dashboard sono overlay, NON modi di editing). Snapshot undo/redo completi
  (testo, cursori, registro, dirty, modo, anchor).
- `src/keymap.blood` — registro unico tasto→comando. Picker, dashboard e
  status line leggono da qui. Nessuna keybind hardcodata altrove.
- `src/view.blood` — StatefulWidget custom: righe, numeri relativi, selezioni,
  cursori multipli, scrolloff minimo. Solo rendering, nessuna logica di editing.
  In Insert non disegna cursori secondari (vedi §1).
- `src/layout.blood` — albero split (leaf = vista su un buffer; split h/v; focus; resize).
- `src/finder.blood` — walk + fuzzy + lista buffer + MRU.
- `src/statusline.blood` — costruzione stringa status line + draw segmenti.
- `src/dashboard.blood` — rendering + azioni rapide (`theme.wine()` per l'art).
- `src/clipboard.blood` — OSC 52 + fallback (§5).
- `src/lsp_client.blood` — framing `Content-Length` su stdio + `pkg/jsonrpc`.
- `src/lsp_session.blood` — sessione LSP avviata/pompata dal loop in main.
- `src/highlight.blood` — mappatura syntax/tree-sitter → Span con tema Blood.
- `src/theme.blood` — token colore unici (valori in §1). Nessun RGB sparso altrove:
  fuori da `theme.blood` i colori si prendono dai token (eccezione storica: nessuno).
- Test: sibling `*_tests.blood` per logica pura; per la UI frame batatui con
  asserzioni su celle/contenuto (testa comportamento, non dettagli).
  Nota servizi: i test sono root; `provide` multiplo/annidato non è supportato —
  per helper con `needs { Env, Fs }` testa direttamente le funzioni pure
  esposte (es. `App.go_home`, `App.quit_blocked`) invece di cablare tutto.

Blood skill (obbligatoria): `pub`/`priv`, call site con `mut`/`move`,
`.len()`, `get_view`/`get_cloned`, `loop (i: u64 = 0) { continue(i+1) }`,
servizi dichiarati con `needs { ... }` / `fails { ... }`, `provide { ... }` nei test.
Niente `let mut` (i locali sono mutabili finché non prestati), niente API immaginarie.
Inner loop: `blood test`.

## 3. Workflow

**Task piccoli/medi: diretto, un agente, diff minimo.** Niente swarm obbligatorio:
una modifica ben circoscritta si fa in un file (o pochi), si aggiustano/aggiungono
i test del contratto toccato e si verifica con `blood test`. Non toccare codice
estraneo "tanto per sicurezza", niente astrazioni preventive, niente riscritture
di file condivisi per un fix locale.

**Slice grandi paralleli (su richiesta esplicita)**: swarm stile pstack
(Frame → Fan-out → Aggregate → Report), un subagent = un worktree = un branch,
slice disgiunti, contratti condivisi solo all'orchestratore, brief da §8.
Mapping slice suggerito: A `core` (buffer/editor), B `shell` (main/view/
statusline/dashboard/theme), C `finder`, D `layout`/`clipboard`, E `lang`
(highlight, lsp_client/lsp_session).

Merge (solo chi orchestra, quando si usano branch):
1. Rivedere personalmente ogni diff; report senza evidenze = gap dichiarato, non un pass.
2. Merge sequenziale sull'integration branch, un branch alla volta; dopo OGNI merge
   `blood test` (+ check/build del §6) e smoke pertinente.
3. Conflitto di merge: STOP. Vietati `--ours`/`--theirs` ciechi e force-push
   su branch condivisi; fix su un branch fresco e si ritenta.
4. Gate completo (§6) prima di dichiarare done.

Regole incorporate: forma dei dati prima della logica; verifica sull'artefatto vero,
non "compila quindi funziona"; root cause, non rattoppi; prima di chiudere rileggi
il diff e taglia codice/astrazioni superflue (auto-deslop).

## 4. Split pane: solo interni all'editor

- Unici split supportati in v0.1: quelli interni, via Layout di batatui +
  albero in `layout.blood` (creazione split solo via chord classiche
  `Ctrl-W s/v` — niente alias cmdline `:sh`/`:sv`, rimossi: versione
  opinionated a sole chord; `:q`/Ctrl-W c chiudono il pannello focale
  senza mai distruggere buffer con nome (flush in cache + propagazione alle
  finestre sullo stesso file), Ctrl-W o flusha i buffer con nome degli altri
  pannelli in cache e blocca solo su unnamed dirty altrui, focus con Ctrl-W
  hjkl per geometria anche annidati, resize Ctrl-W +/-).
  Stato per-pannello stile Neovim in
  `main.blood`: `PaneState` per pane (buffer+cursori+anchor salvati in
  `App.panes`, scroll in `App.views`), l'editor globale è il pannello in
  focus — `sync_active_pane`/`load_pane` a ogni cambio focus, `:e`/nuovo file
  agiscono solo sul pannello focale, i pannelli non focali si disegnano dal
  loro slot in Normal **senza alcun cursore dipinto** (`BufferView.active`).
  Leaf = vista con stato proprio: cursori e scroll per-pannello; le finestre
  sullo stesso buffer (stesso `group` in `PaneState`) condividono il testo in
  tempo reale via `propagate_live` (chiamata dopo ogni tasto, paste e
  salvataggio), file diversi restano indipendenti.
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

- Inner loop: `blood test` (147 test al momento di questo aggiornamento; il
  numero cambia, conta che siano tutti verdi e che i nuovi contratti abbiano test).
- Typecheck del package: `blood check bloody` (il `blood check` globale fallisce
  per un bug upstream in batatui — errore nel pacchetto in `.blood/pkgs/`, non in
  `src/`; verificato anche su HEAD pulito. Non patchare la dipendenza in silenzio).
- Smoke: `./scripts/smoke.sh` (check + test + build + frame headless + PTY smoke).
- Frame UI: asserzioni su frame batatui nei test (TestBackend), es. contenuto
  status line, selezione, avviso unsaved in dashboard.
- `package.lock` committato con revisioni pinnate di batatui e dei pkg Blood.

## 7. Spike obbligatori prima di promettere (slice E, esiti nel report)

1. Compat consumer: un mini-package che usa batatui come da CONTRIBUTING upstream
   compila e gira con la versione Blood pinnata? Se no → BLOCKED con errore esatto,
   si rivaluta `pkg/tui` di Blood. Non si patcha batatui in silenzio.
2. Tree-sitter: esistono/producibili grammatiche `.bstb` per Markdown e Blood?
   Se no → fallback `pkg/syntax` (Markdown: plain + heading emphasis custom minima
   in highlight.blood) e si registra ISSUES. Niente FFI C extra senza approvazione.
3. LSP: framing stdio verso `blood lsp` e marksman funziona con `pkg/jsonrpc`?
   Se no → editor utilizzabile con LSP off, status line lo dichiara. Non inventare server.

## 8. Template brief per subagent (compilare integralmente, solo per swarm §3)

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
operatori su motion; `G` a inizio ultima riga con `dG` a fine file; undo/redo
fedeli inclusa selezione Visual/Visual-Block; block-insert `I` edita tutte le
righe con cursori unici e nessun cursore finto disegnato in Insert; split interni;
finder; ricerca `/` smartcase con evidenziazione in tutti i pannelli ed Esc che
la spegne; yank in clipboard di sistema; numeri relativi; status line vino aggiornata;
dashboard con MRU reali, `:home` che scarica l'editor tenendo i buffer in cache,
avviso unsaved persistente coi nomi; `:q`/`:qa` bloccati senza salvare con
messaggio `E:` rosso ovunque (anche `:wq` che fallisce il salvataggio non esce);
diagnostica LSP nel contatore (o LSP:off dichiarato); palette vino applicata in
status line, tabline, riga corrente, dashboard; nessuna regressione fuori scope:
nessun riferimento a git/agent/plugin/split nativi nel codice.
