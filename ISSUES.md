# ISSUES — gap dichiarati

- `blood check` senza argomenti fallisce per un errore upstream nella dipendenza
  batatui (`batatui.main` al pin 148b86ce: `provide { std.sys.Host }` non ammesso
  dentro un package dipendenza). Il nostro codice passa `blood check bloody`.
  Non si patcha batatui: si usa `blood check bloody` nei gate finché non è risolto
  upstream o si passa a `pkg/tui` (spike 1 comunque PASS come consumer).
- Spike 2 (tree-sitter `.bstb` Markdown/Blood) e spike 3 (LSP framing stdio):
  da eseguire nella slice E.
- Integrazione UI rimasta aperta dopo il merge: split pane non ancora cablati
  nel loop di `main.blood` (Ctrl-W s/v/c/o e focus), multi-buffer reale
  (`:bnext`/`:bprev` oggi ciclano la MRU), LSP process wiring (framing e
  messaggi testati in unità, nessun server avviato), clipboard non cablata
  su yank/paste dell'editor, highlight non ancora usato da view.blood.
- Spike 2 (tree-sitter .bstb): FAIL → fallback pkg/syntax + heading Markdown
  minime (dettagli docs/SPIKES.md). Spike 3 (LSP framing stdio): PASS.
