# Spike §7 — slice E (lang)

Toolchain: `blood 0.0.20 (#23ed0b36, store vintage #c0ae8ad1)`, pin deps in `package.lock`.

## Spike 2 — grammatiche `.bstb` per Markdown e Blood

**Esito: FAIL (nessuna grammatica disponibile) → fallback `pkg/syntax`.**

Comandi eseguiti nel worktree `feat/lang2`:

```sh
blood map tree_sitter --sig
# error: no directory, package or namespace named 'tree_sitter'

find . -name "*.bstb"
# (nessun risultato)

grep -rn "tree_sitter\|bstb" package.lock package.blood .blood
# (nessun risultato)

blood guide packages | grep -i tree
# - `tree_sitter`: runs Tree-sitter grammars, with incremental edits
```

`pkg/tree_sitter` esiste nell'ecosistema Blood ma non è tra le dipendenze
pinnate (`package.blood` ha `syntax`, `jsonrpc`, `fuzzy`, `walk`, `batatui`) e
non ci sono artefatti `.bstb` né per Markdown né per Blood nel workspace/store
locale. Inoltre `pkg/syntax` non include Markdown tra i suoi `Lang` (10
linguaggi: Blood, Rust, WebScript, Python, Shell, JSON, C, SQL, Diff, Plain).

Conseguenze implementate in `src/highlight.blood`:

- tutti i linguaggi supportati usano `pkg/syntax` (`lex_line` + stato cross-line);
- Markdown (`is_markdown_path`) usa fallback plain con enfasi minima sulle
  heading (`highlight_markdown_line`: righe che iniziano con `#` in
  `theme.accent()`, il resto `theme.base()`);
- nessun FFI C extra e nessuna grammatica inventata.

Gap da registrare in `ISSUES.md` (file non owned da questa slice): grammatiche
`.bstb` Markdown/Blood non disponibili al pin corrente; highlighting Markdown
limitato al fallback.

## Spike 3 — framing stdio `Content-Length` verso `blood lsp`

**Esito: PASS.**

`blood lsp` accetta frame `Content-Length: <bytes>\r\n\r\n<body>` su stdin e
risponde con lo stesso framing. Verifica reale eseguita con un client Python
usa-e-getta (stessi byte prodotti da `encode_frame`/`initialize_frame`):

```sh
python3 - <<'EOF'
import subprocess, json
def frame(obj):
    b = json.dumps(obj).encode()
    return b"Content-Length: %d\r\n\r\n" % len(b) + b
msgs = frame({"jsonrpc":"2.0","id":1,"method":"initialize","params":{"processId":None,"rootUri":"file:///tmp","capabilities":{}}})
msgs += frame({"jsonrpc":"2.0","method":"initialized","params":{}})
msgs += frame({"jsonrpc":"2.0","id":2,"method":"shutdown","params":None})
msgs += frame({"jsonrpc":"2.0","method":"exit"})
p = subprocess.run(["blood","lsp"], input=msgs, stdout=subprocess.PIPE, stderr=subprocess.PIPE, timeout=20)
print("rc", p.returncode); print(p.stdout[:1200])
EOF
```

Output (ridotto):

```
rc 0
b'Content-Length: 343\r\n\r\n{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"positionEncoding":"utf-16","textDocumentSync":{"openClose":true,"change":1,"save":{"includeText":false}},"hoverProvider":true,"definitionProvider":true,"documentSymbolProvider":true,"workspaceSymbolProvider":true,"foldingRangeProvider":true},"serverInfo":{"name":"blood","version":"0.0.20"}}}Content-Length: 38\r\n\r\n{"jsonrpc":"2.0","id":2,"result":null}'
```

Quindi:

- `Content-Length` in byte UTF-8 + `\r\n\r\n` è il framing corretto per `blood lsp`;
- `pkg/jsonrpc` resta transport-agnostico: encode/decode del frame sono in
  `src/lsp_client.blood`, i payload JSON-RPC passano da `jsonrpc` e `std.json`;
- il parsing dei frame è coperto da test unitari su stringhe (frame completo,
  body incompleto, header lowercase, length invalido, byte trailing);
- `shutdown` risponde `result: null` e il server termina con exit code 0.

Limite attuale al momento dello spike: la connessione processo/stdio (spawn
`blood lsp` o `marksman` e loop di lettura) non era wired in questa slice; le
funzioni di framing, costruzione messaggi (`initialize`, `didOpen`,
`didChange`) e parsing `textDocument/publishDiagnostics` erano pure e
testate, pronte per l'integrazione nell'editor.

**Aggiornamento (stato successivo, verdetto spike invariato)**: la connessione
processo/stdio è ora wired — `Session.start` in `src/lsp_session.blood`
spawna il server e invia `initialize` (+ `didOpen` pendente), il loop UI in
`src/main.blood` pompa la sessione a ogni giro (`Session.pump`, contatori
diagnostici in status line), riavvia la sessione al cambio buffer e la ferma
all'uscita. Restano non cablati: l'invio di `didChange` (esiste solo il
builder `did_change_frame`, testato; il wrapper `Session.change` è stato
rimosso come codice morto finché il loop non lo chiama — niente refresh
diagnostici al salvataggio) e goto-definition (nessuna richiesta/risposta
definition nel loop). Vedi `ISSUES.md`.
