# tree-sitter query

> Search source files using a syntax tree query.
> See also: `tree-sitter`.
> More information: <https://tree-sitter.github.io/tree-sitter/cli/query>.

- Run a query against a source file:

`tree-sitter query {{path/to/query.scm}} {{path/to/source_file}}`

- Run a query against multiple source files:

`tree-sitter query {{path/to/query.scm}} {{path/to/file1}} {{path/to/file2}}`

- Order the query results by captures instead of matches:

`tree-sitter query --captures {{path/to/query.scm}} {{path/to/source_file}}`

- Run a query only over a specific range of rows:

`tree-sitter query --row-range {{start_row:end_row}} {{path/to/query.scm}} {{path/to/source_file}}`

- Print the time taken to execute a query:

`tree-sitter query --time {{path/to/query.scm}} {{path/to/source_file}}`

- Run a query using a parser from a specific grammar directory:

`tree-sitter query --grammar-path {{path/to/grammar_directory}} {{path/to/query.scm}} {{path/to/source_file}}`
