# IF

> Perform conditional processing in batch programs.
> See also: `echo`, `goto`.
> More information: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/if>.

- Run a command only if a file exists:

`IF EXIST {{path/to/file}} {{command}}`

- Run a command only if the first argument matches a value:

`IF %1=={{value}} {{command}}`

- Run a command only if the previous program returned an error:

`IF ERRORLEVEL {{1}} {{command}}`
