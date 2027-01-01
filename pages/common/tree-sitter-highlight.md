# tree-sitter highlight

> Highlight a source file using its grammar's highlight queries.
> See also: `tree-sitter`.
> More information: <https://tree-sitter.github.io/tree-sitter/cli/highlight>.

- Highlight a source file in the terminal:

`tree-sitter highlight {{path/to/source_file}}`

- Generate highlighted output as an HTML document:

`tree-sitter highlight --html {{path/to/source_file}}`

- Generate highlighted HTML with a line-number column:

`tree-sitter highlight --html --layout line-numbers {{path/to/source_file}}`

- Generate highlighted HTML with the colors inlined in the markup:

`tree-sitter highlight --html --style inline {{path/to/source_file}}`

- Check that the highlighting captures conform strictly to the standards:

`tree-sitter highlight --check {{path/to/source_file}}`

- Highlight a file using a specific language scope:

`tree-sitter highlight --scope {{source.python}} {{path/to/source_file}}`
