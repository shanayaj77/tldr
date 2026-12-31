# oras

> Push, pull and manage OCI artifacts in container registries.
> More information: <https://oras.land/docs/commands/use_oras_cli/>.

- List available subcommands:

`oras help`

- Show the installed ORAS version:

`oras version`

- Log in to a registry interactively:

`oras login {{registry.example.com}}`

- Push a file to a registry as an OCI artifact:

`oras push {{registry.example.com/repository:tag}} {{path/to/file}}`

- Pull all files from an OCI artifact:

`oras pull {{registry.example.com/repository:tag}}`

- Copy an artifact between two registries:

`oras cp {{registry.example.com/repository:tag}} {{other-registry.example.com/repository:tag}}`

- Fetch and display an artifact's manifest as prettified JSON:

`oras manifest fetch --pretty {{registry.example.com/repository:tag}}`

- Tag an existing artifact with a new tag:

`oras tag {{registry.example.com/repository:1.0}} {{1.1}}`
