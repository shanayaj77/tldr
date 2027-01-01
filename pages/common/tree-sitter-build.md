# tree-sitter build

> Compile a parser into a dynamically-loadable library.
> See also: `tree-sitter`.
> More information: <https://tree-sitter.github.io/tree-sitter/cli/build>.

- Compile the parser in the current directory:

`tree-sitter build`

- Compile the parser in a specific grammar directory:

`tree-sitter build {{path/to/grammar_directory}}`

- Compile the parser to a specific output file:

`tree-sitter build --output {{path/to/parser.so}}`

- Compile the parser as a WebAssembly module:

`tree-sitter build --wasm`

- Compile the parser with debug flags enabled:

`tree-sitter build --debug`
