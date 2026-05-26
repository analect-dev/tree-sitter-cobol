# tree-sitter-cobol

A fork of [yutaro-sakamoto/tree-sitter-cobol](https://github.com/yutaro-sakamoto/tree-sitter-cobol) — a COBOL85 grammar for [tree-sitter](https://tree-sitter.github.io/) — patched for N-API and `tree-sitter@0.21.x` compatibility.

The upstream grammar's syntax rules are based on [opensource-cobol](https://github.com/yutaro-sakamoto/opensource-cobol) and tested against the [NIST COBOL85 test suite](https://www.itl.nist.gov/div897/ctg/cobol_form.htm). All credit for the grammar itself goes to Yutaro Sakamoto and the upstream contributors.

## What this fork changes

The upstream npm package ships with a NAN-based native binding that is ABI-incompatible with `tree-sitter@0.21.x`. This fork replaces the NAN binding with an N-API (`node-addon-api`) binding so the grammar can be loaded by the same `tree-sitter` runtime that [analect-backend](https://github.com/analect-dev/analect-backend) uses for all other languages.

## Usage

Consumed by `analect-backend` as a git submodule under `vendor/tree-sitter-cobol` with a `file:` dependency. `npm install` runs `node-gyp-build || node-gyp rebuild` to produce the native binding.

## License

MIT — see [LICENSE](./LICENSE). Upstream copyright is preserved; the file is otherwise the standard tree-sitter MIT template.
