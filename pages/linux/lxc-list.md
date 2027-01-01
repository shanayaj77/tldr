# lxc list

> List LXD instances.
> More information: <https://canonical.com/lxd/docs/latest/reference/manpages/lxc/list/>.

- List all instances:

`lxc list`

- List instances whose name starts with a specific string:

`lxc list {{web}}`

- List only running instances:

`lxc list {{status=running}}`

- List instances from all projects:

`lxc list --all-projects`

- List instances in CSV format:

`lxc list --format {{csv}}`

- List instances showing only the name, state, and IP addresses:

`lxc list --columns {{ns46}}`
