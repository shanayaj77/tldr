# helm completion

> Generate autocompletion scripts for Helm for the specified shell.
> More information: <https://helm.sh/docs/helm/helm_completion/>.

- Print the completion script for Bash, Zsh, fish, or PowerShell:

`helm completion {{bash|zsh|fish|powershell}}`

- Load Bash or Zsh completions into the current shell session:

`source <(helm completion {{bash|zsh}})>`

- Write the Bash completion script to a file loaded in every new session:

`helm completion bash > /etc/bash_completion.d/helm`

- Write the Zsh completion script to a file in the `fpath`:

`helm completion zsh > "${fpath[1]}/_helm"`

- Print the Bash completion script without descriptions:

`helm completion bash --no-descriptions`
