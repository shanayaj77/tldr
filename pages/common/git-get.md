# git get

> Clone a repository into a subdirectory of a configured directory.
> Part of `git-extras`.
> More information: <https://github.com/tj/git-extras/blob/main/Commands.md#git-get>.

- Configure the directory to clone repositories into:

`git config --global --add git-extras.get.clone-path {{path/to/directory}}`

- Clone a repository into a subdirectory of the configured directory:

`git get {{https://github.com/owner/repository}}`

- Clone a repository into a nested subdirectory mirroring the URL structure:

`git get --nested {{https://github.com/owner/repository}}`
