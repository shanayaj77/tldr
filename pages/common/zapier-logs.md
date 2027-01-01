# zapier logs

> Print recent logs for an integration.
> More information: <https://github.com/zapier/zapier-platform/blob/main/packages/cli/docs/cli.md#logs>.

- Print recent logs:

`zapier logs`

- Print logs for a specific version:

`zapier logs --version {{version}}`

- Print only error logs:

`zapier logs --status error`

- Print only console logs:

`zapier logs --type console`

- Print logs with extra detail, like request and response bodies:

`zapier logs --detailed`

- Limit the number of logs returned:

`zapier logs --limit {{number}}`

- Display additional debug output:

`zapier logs {{[-d|--debug]}}`
