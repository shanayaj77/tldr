# bridge-mdb

> Manage the multicast group database of a Linux bridge.
> See also: `bridge`.
> More information: <https://manned.org/bridge-mdb>.

- Show all multicast group entries:

`bridge {{[m|mdb]}} {{[sh|show]}}`

- Show multicast group entries for a specific bridge:

`bridge {{[m|mdb]}} {{[sh|show]}} dev {{br0}}`

- Add a permanent multicast group entry:

`sudo bridge {{[m|mdb]}} {{[a|add]}} dev {{br0}} port {{ethX}} grp {{239.1.1.1}} permanent`

- Add a source-specific multicast group entry:

`sudo bridge {{[m|mdb]}} {{[a|add]}} dev {{br0}} port {{ethX}} grp {{239.1.1.1}} src {{192.168.1.10}}`

- Delete a multicast group entry:

`sudo bridge {{[m|mdb]}} {{[d|del]}} dev {{br0}} port {{ethX}} grp {{239.1.1.1}}`

- Display help:

`bridge {{[m|mdb]}} {{[h|help]}}`
