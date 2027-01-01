# tree-sitter generate

> Generate a parser from a grammar.
> See also: `tree-sitter`.
> More information: <https://tree-sitter.github.io/tree-sitter/cli/generate>.

- Generate a parser from the `grammar.js` file in the current directory:

`tree-sitter generate`

- Generate a parser from a specific grammar file:

`tree-sitter generate {{path/to/grammar.js}}`

- Generate a parser for the latest supported ABI version:

`tree-sitter generate --abi latest`

- Generate only `grammar.json` and `node-types.json`, without the C parser:

`tree-sitter generate --no-parser`

- Generate a parser into a custom output directory:

`tree-sitter generate --output {{path/to/directory}}`

- Show the debug log while generating a parser:

`tree-sitter generate --log`
