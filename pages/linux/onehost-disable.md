# onehost disable

> Disable an OpenNebula host, stopping the scheduler from deploying new virtual machines on it.
> See also: `onehost`, `onehost enable`.
> More information: <https://docs.opennebula.io/7.2/product/cluster_configuration/hosts_and_clusters/hosts/>.

- Disable a host by ID:

`onehost disable {{0}}`

- Disable a host by name:

`onehost disable {{host01}}`

- Disable multiple hosts:

`onehost disable {{0,1}}`
