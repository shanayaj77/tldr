# tack

> Test terminfo entries and terminal capabilities interactively.
> More information: <https://manned.org/tack>.

- Test the terminfo entry for the current terminal:

`tack`

- Test the terminfo entry for a specific terminal type:

`tack {{xterm-256color}}`

- Test without sending the terminal initialization strings:

`tack -i`

- Override the terminfo settings for basic terminal functions:

`tack -t`

- Display version information:

`tack -V`
