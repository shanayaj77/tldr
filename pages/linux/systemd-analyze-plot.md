# systemd-analyze plot

> Create a graphic showing when each system service started and how long its initialization took.
> See also: `systemd-analyze`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html#systemd-analyze%20plot>.

- Create an SVG file showing when each system service started:

`systemd-analyze plot >{{path/to/file.svg}}`

- Print the raw timing data as a table:

`systemd-analyze plot --table`

- Print the raw timing data as compact JSON:

`systemd-analyze plot --json=short`

- Print the raw timing data as pretty-printed JSON:

`systemd-analyze plot --json=pretty`
