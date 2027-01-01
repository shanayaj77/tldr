# llm aliases

> Manage model aliases.
> More information: <https://llm.datasette.io/en/stable/help.html#llm-aliases-help>.

- List current aliases:

`llm aliases list`

- List current aliases as JSON:

`llm aliases list --json`

- Set an alias for a model:

`llm aliases set {{alias}} {{model_id}}`

- Set an alias for the first model matching a query string:

`llm aliases set {{alias}} {{[-q|--query]}} {{query_string}}`

- Remove an alias:

`llm aliases remove {{alias}}`

- Print the path to the `aliases.json` file:

`llm aliases path`
