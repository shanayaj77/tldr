# tree-sitter test

> Run a parser's corpus tests.
> See also: `tree-sitter`.
> More information: <https://tree-sitter.github.io/tree-sitter/cli/test>.

- Run all tests for the parser in the current directory:

`tree-sitter test`

- Run only the tests whose names match a `regex`:

`tree-sitter test --include {{regex}}`

- Skip the tests whose names match a `regex`:

`tree-sitter test --exclude {{regex}}`

- Update the expected output of the tests with the current parser output:

`tree-sitter test --update`

- Run the tests for a parser in a specific grammar directory:

`tree-sitter test --grammar-path {{path/to/grammar_directory}}`

- Show only the total parsing statistics when running the tests:

`tree-sitter test --stat total-only`
