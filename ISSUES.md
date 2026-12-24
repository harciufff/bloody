# ISSUES — gap dichiarati

- `blood check` senza argomenti fallisce per un errore upstream nella dipendenza
  batatui (`batatui.main` al pin 148b86ce: `provide { std.sys.Host }` non ammesso
  dentro un package dipendenza). Il nostro codice passa `blood check bloody`.
  Non si patcha batatui: si usa `blood check bloody` nei gate finché non è risolto
  upstream o si passa a `pkg/tui` (spike 1 comunque PASS come consumer).
- Spike 2 (tree-sitter `.bstb` Markdown/Blood) e spike 3 (LSP framing stdio):
  da eseguire nella slice E.
