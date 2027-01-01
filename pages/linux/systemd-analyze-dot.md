# systemd-analyze dot

> Generate a dependency graph of systemd units in Graphviz dot format.
> See also: `systemd-analyze`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html#systemd-analyze%20dot%20%5Bpattern...%5D>.

- Plot a dependency graph and convert it to an SVG file:

`systemd-analyze dot | dot -T {{svg}} >{{path/to/file.svg}}`

- Plot the dependencies of units matching a pattern:

`systemd-analyze dot '{{*.target}}'`

- Show only ordering dependencies:

`systemd-analyze dot --order`

- Show only requirement dependencies:

`systemd-analyze dot --require`

- Plot the dependencies between target units only, and convert them to an SVG file:

`systemd-analyze dot --from-pattern='{{*.target}}' --to-pattern='{{*.target}}' | dot -T {{svg}} >{{path/to/file.svg}}`
