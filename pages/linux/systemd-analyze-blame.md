# systemd-analyze blame

> List all running units, ordered by the time they took to initialize.
> See also: `systemd-analyze`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html#systemd-analyze%20blame>.

- List all running units, ordered by the time they took to initialize:

`systemd-analyze blame`

- Show only the 10 slowest units:

`systemd-analyze blame | head --lines {{10}}`

- Show the full list without piping the output into a pager:

`systemd-analyze --no-pager blame`
