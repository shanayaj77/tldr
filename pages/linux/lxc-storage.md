# lxc storage

> Manage storage pools and volumes for LXD.
> More information: <https://canonical.com/lxd/docs/latest/reference/manpages/lxc/storage/>.

- List all storage pools:

`lxc storage list`

- Create a storage pool using the dir driver:

`lxc storage create {{pool}} {{dir}}`

- Create a storage pool from a configuration file:

`lxc storage create {{pool}} {{dir}} < {{path/to/config.yaml}}`

- Show the configuration of a storage pool:

`lxc storage show {{pool}}`

- Show the resources available to a storage pool:

`lxc storage show {{pool}} --resources`

- Set a configuration key for a storage pool:

`lxc storage set {{pool}} {{key}} {{value}}`
