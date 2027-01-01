# lxc launch

> Create and start LXD instances from images.
> More information: <https://canonical.com/lxd/docs/latest/reference/manpages/lxc/launch/>.

- Create and start a container from an image:

`lxc launch {{image}} {{instance}}`

- Create and start a container with configuration from a file:

`lxc launch {{image}} {{instance}} < {{path/to/config.yaml}}`

- Create and start a virtual machine with 4 vCPUs and 4 GiB of RAM:

`lxc launch {{image}} {{instance}} --vm --config limits.cpu=4 --config limits.memory=4GiB`

- Create and start an ephemeral container:

`lxc launch {{image}} {{instance}} --ephemeral`

- Create and start a container in a specific storage pool:

`lxc launch {{image}} {{instance}} --storage {{pool}}`

- Create and start a container with a specific profile:

`lxc launch {{image}} {{instance}} --profile {{profile}}`
