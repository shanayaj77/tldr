# bridge-vlan

> Manage the VLAN filter list of a Linux bridge.
> See also: `bridge`.
> More information: <https://manned.org/bridge-vlan>.

- Show VLAN configuration for all bridge ports:

`bridge {{[v|vlan]}} {{[sh|show]}}`

- Show VLAN configuration for a specific bridge port:

`bridge {{[v|vlan]}} {{[sh|show]}} dev {{ethX}}`

- Add a VLAN to a bridge port:

`sudo bridge {{[v|vlan]}} {{[a|add]}} vid {{vlan_id}} dev {{ethX}}`

- Add a VLAN as the untagged PVID of a bridge port:

`sudo bridge {{[v|vlan]}} {{[a|add]}} vid {{vlan_id}} dev {{ethX}} pvid untagged`

- Delete a VLAN from a bridge port:

`sudo bridge {{[v|vlan]}} {{[d|del]}} vid {{vlan_id}} dev {{ethX}}`

- Set the STP state of a VLAN to forwarding:

`sudo bridge {{[v|vlan]}} {{[s|set]}} vid {{vlan_id}} dev {{ethX}} state forwarding`

- Display help:

`bridge {{[v|vlan]}} {{[h|help]}}`
