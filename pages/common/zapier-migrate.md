# zapier migrate

> Migrate users from one version of an integration to another.
> More information: <https://github.com/zapier/zapier-platform/blob/main/packages/cli/docs/cli.md#migrate>.

- Migrate all users from one version to another:

`zapier migrate {{from_version}} {{to_version}}`

- Migrate a percentage of users to a new version:

`zapier migrate {{from_version}} {{to_version}} {{percent}}`

- Migrate a specific user's Zaps to a new version:

`zapier migrate {{from_version}} {{to_version}} --user {{user@example.com}}`

- Migrate a user's Zaps across all their accounts:

`zapier migrate {{from_version}} {{to_version}} --account {{account@example.com}}`

- Migrate users without confirmation prompts:

`zapier migrate {{from_version}} {{to_version}} {{[-y|--yes]}}`

- Display additional debug output:

`zapier migrate {{from_version}} {{to_version}} {{[-d|--debug]}}`
