# C3 Extension for Zed

C3 language support for the [Zed editor](https://zed.dev).

## Features

- Syntax highlighting via [tree-sitter-c3](https://github.com/c3lang/tree-sitter-c3)
- Outline view
- Indentation rules
- Automatic LSP management via [c3ls](https://github.com/c3lang/c3ls) (downloads precompiled binaries or resolves `c3ls` from `PATH`)

## Custom `c3ls` binary

Set the path in Zed's `settings.json` (takes precedence over `PATH`):

```json
"lsp": {
  "c3ls": {
    "binary": {
      "path": "/path/to/c3ls",
      "arguments": []
    }
  }
}
```

## Development

To test locally:
1. Run `zeditor: install dev extension` in Zed.
2. Select this directory.

To update queries from upstream:
```bash
./scripts/update_grammar.sh
```
