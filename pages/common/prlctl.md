# prlctl

> Manage virtual machines with Parallels Desktop.
> More information: <https://download.parallels.com/desktop/v18/docs/en_US/Parallels%20Desktop%20Command-Line%20Reference/38169.htm>.

- List all virtual machines:

`prlctl list --all`

- Show detailed configuration information about a specific virtual machine:

`prlctl list --info {{vm_name}}`

- Create a virtual machine optimized for a specific OS type:

`prlctl create {{vm_name}} --ostype {{ubuntu}}`

- Start, stop, restart, or reset a virtual machine:

`prlctl {{start|stop|restart|reset}} {{vm_name}}`

- Execute a command inside a running virtual machine:

`prlctl exec {{vm_name}} {{command}}`

- List the snapshots of a virtual machine as a tree:

`prlctl snapshot-list {{vm_name}} --tree`

- Delete a virtual machine and all its files:

`prlctl delete {{vm_name}}`
