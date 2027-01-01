# CALL

> Call one batch program from another without stopping the parent program.
> See also: `goto`.
> More information: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/call>.

- Call another batch program:

`CALL {{path/to/program.bat}}`

- Call another batch program, passing it arguments:

`CALL {{path/to/program.bat}} {{arg1}} {{arg2}}`

- Call a label inside the current batch program:

`CALL :{{label}}`
