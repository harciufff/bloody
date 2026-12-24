# ISSUES — gap dichiarati

- `blood check` / `blood lint` senza argomenti falliscono per un errore upstream nella
  dipendenza batatui (`batatui.main` al pin 148b86ce: `provide { std.sys.Host }` non
  ammesso dentro un package dipendenza). Il nostro codice passa con
  `blood check bloody` e `blood lint bloody`. Non si patcha batatui.
- Spike 2 (tree-sitter `.bstb` Markdown/Blood): FAIL → fallback `pkg/syntax` + heading
  Markdown minime (docs/SPIKES.md). Spike 3 (LSP framing stdio): PASS.
- LSP: implementati initialize/didOpen/didChange e contatore diagnostics; goto-definition
  non ancora cablato (nessuna richiesta/risposta definition nel loop).
- Clipboard: yank scrive OSC52 + fallback con registro interno; la lettura del sistema
  su paste passa dai fallback processo, non dalla risposta OSC52 su stdin.
- Visual-Block: selezione e operatori trattati come selezione lineare (niente edit
  rettangolare per-colonna).
- Multi-buffer in memoria con dirty conservato; `:bd` chiude il buffer attivo.
