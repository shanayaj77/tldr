# git rename-file

> Rename a file or directory and ensure Git recognizes the change, regardless of filesystem case-sensitivity.
> See also: `git mv`.
> Part of `git-extras`.
> More information: <https://github.com/tj/git-extras/blob/main/Commands.md#git-rename-file>.

- Rename a file:

`git rename-file {{old_filename}} {{new_filename}}`

- Rename a directory:

`git rename-file {{old_directory}} {{new_directory}}`

- Rename a file changing only its case:

`git rename-file {{README.md}} {{Readme.md}}`
