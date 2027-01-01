# tabs

> Set tab stops on the terminal.
> See also: `stty`.
> More information: <https://manned.org/tabs>.

- Reset tab stops to the standard interval of every 8 columns:

`tabs -8`

- Set tab stops at specific columns:

`tabs {{1,11,21}}`

- Set tab stops at a regular interval of every 5 columns:

`tabs -{{5}}`

- Clear all tab stops:

`tabs -0`

- Use a predefined tab stop layout for a programming language:

`tabs -{{c|f|p}}`

- Show a ruler with the expected and actual tab stops without changing them:

`tabs -d -n {{1,11,21}}`
