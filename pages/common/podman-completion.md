# podman completion

> Generate shell completion scripts.
> More information: <https://docs.podman.io/en/latest/markdown/podman-completion.1.html>.

- Generate a Bash completion script:

`podman completion bash`

- Load Bash completion into the current session:

`source <(podman completion bash)`

- Write Bash completion to a file for all sessions:

`podman completion --file {{/etc/bash_completion.d/podman}} bash`

- Generate a Zsh completion script:

`podman completion zsh`

- Load Fish completion into the current session:

`podman completion fish | source`

- Generate a PowerShell completion script:

`podman completion powershell`
