# git-repo

> Repo complements Git by simplifying work across multiple repositories.
> See also: `git`.
> More information: <https://source.android.com/docs/setup/reference/repo>.

- Initialize a new client from a manifest repository:

`repo init -u {{https://android.googlesource.com/platform/manifest}}`

- Download and update all projects:

`repo sync`

- Start a new topic branch in a project:

`repo start {{branch_name}} {{project}}`

- Show the status of the working tree in each project:

`repo status`

- Upload the current branch for review:

`repo upload --current-branch`

- Run a command in every project:

`repo forall -c {{command}}`
