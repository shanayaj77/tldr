# zapier deprecate

> Mark a non-production version of an integration as deprecated, with removal by a certain date.
> More information: <https://github.com/zapier/zapier-platform/blob/main/packages/cli/docs/cli.md#deprecate>.

- Deprecate a version on a given date:

`zapier deprecate {{version}} {{yyyy-mm-dd}}`

- Deprecate a version because of a security vulnerability:

`zapier deprecate {{version}} {{yyyy-mm-dd}} --reason security_vulnerability`

- Deprecate a version without a confirmation prompt:

`zapier deprecate {{version}} {{yyyy-mm-dd}} --force`

- Display additional debug output:

`zapier deprecate {{version}} {{yyyy-mm-dd}} {{[-d|--debug]}}`
