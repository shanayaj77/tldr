# onehost

> Manage OpenNebula hosts (physical nodes that run virtual machines).
> Some subcommands such as `create`, `delete`, `enable`, `disable`, `show`, and `rename` have their own usage documentation.
> More information: <https://docs.opennebula.io/7.2/product/cluster_configuration/hosts_and_clusters/hosts/>.

- List all hosts:

`onehost list`

- Create a new host using the KVM drivers:

`onehost create {{host01}} --im kvm --vm kvm`

- Show information about a host:

`onehost show {{0}}`

- Enable a host:

`onehost enable {{0}}`

- Disable a host:

`onehost disable {{0}}`
