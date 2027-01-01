# bridge-monitor

> Monitor bridge state changes continuously.
> See also: `bridge`.
> More information: <https://manned.org/bridge-monitor>.

- Monitor all bridge state changes:

`bridge {{[mo|monitor]}} all`

- Monitor only bridge port changes:

`bridge {{[mo|monitor]}} link`

- Monitor only forwarding database changes:

`bridge {{[mo|monitor]}} fdb`

- Monitor only VLAN changes:

`bridge {{[mo|monitor]}} vlan`

- Monitor with timestamps:

`bridge {{[-t|--timestamp]}} {{[mo|monitor]}}`

- Replay bridge state changes from a saved event file:

`bridge {{[mo|monitor]}} {{[f|file]}} {{path/to/file}}`

- Display help:

`bridge {{[mo|monitor]}} {{[h|help]}}`
