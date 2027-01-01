# bridge-fdb

> Manage the forwarding database of a Linux bridge.
> See also: `bridge`.
> More information: <https://manned.org/bridge-fdb>.

- Show all forwarding database entries:

`bridge {{[f|fdb]}} {{[sh|show]}}`

- Show forwarding database entries for a specific bridge:

`bridge {{[f|fdb]}} {{[sh|show]}} br {{br0}}`

- Add a static forwarding database entry:

`sudo bridge {{[f|fdb]}} add {{ff:ff:ff:ff:ff:ff}} dev {{ethX}} static`

- Delete a forwarding database entry:

`sudo bridge {{[f|fdb]}} {{[d|del]}} {{ff:ff:ff:ff:ff:ff}} dev {{ethX}}`

- Look up a forwarding database entry for a specific bridge port:

`bridge {{[f|fdb]}} get {{ff:ff:ff:ff:ff:ff}} brport {{ethX}}`

- Flush all dynamic forwarding database entries on a bridge:

`sudo bridge {{[f|fdb]}} flush dev {{br0}} dynamic`

- Display help:

`bridge {{[f|fdb]}} {{[h|help]}}`
