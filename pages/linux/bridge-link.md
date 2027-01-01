# bridge-link

> Show and configure bridge port attributes.
> See also: `bridge`.
> More information: <https://manned.org/bridge-link>.

- Show the configuration of all bridge ports:

`bridge {{[l|link]}} {{[sh|show]}}`

- Show the configuration of a specific bridge port:

`bridge {{[l|link]}} {{[sh|show]}} dev {{ethX}}`

- Set the STP path cost of a bridge port:

`sudo bridge {{[l|link]}} {{[s|set]}} dev {{ethX}} cost {{100}}`

- Set the STP priority of a bridge port:

`sudo bridge {{[l|link]}} {{[s|set]}} dev {{ethX}} priority {{32}}`

- Set the STP state of a bridge port to forwarding:

`sudo bridge {{[l|link]}} {{[s|set]}} dev {{ethX}} state forwarding`

- Enable or disable MAC address learning on a bridge port:

`sudo bridge {{[l|link]}} {{[s|set]}} dev {{ethX}} learning {{on|off}}`

- Display help:

`bridge {{[l|link]}} {{[h|help]}}`
