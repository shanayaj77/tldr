# virt-ls

> List files in a virtual machine or disk image.
> More information: <https://libguestfs.org/virt-ls.1.html>.

- List the files in a directory of a libvirt guest:

`virt-ls {{[-d|--domain]}} {{vm_name}} {{path/to/directory}}`

- Recursively list all files and directories in a libvirt guest:

`virt-ls {{[-R|--recursive]}} {{[-d|--domain]}} {{vm_name}} {{/}}`

- Show a long listing of a directory in a libvirt guest:

`virt-ls {{[-l|--long]}} {{[-d|--domain]}} {{vm_name}} {{path/to/directory}}`

- Show a recursive long listing of a directory in a disk image:

`virt-ls {{[-l|--long]}} {{[-R|--recursive]}} {{[-a|--add]}} {{path/to/image.qcow2}} {{path/to/directory}}`

- List all setuid or setgid programs in a libvirt guest:

`virt-ls {{[-l|--long]}} {{[-R|--recursive]}} {{[-d|--domain]}} {{vm_name}} {{/}} | grep '^- [42]'`

- Show a recursive long listing in CSV format:

`virt-ls {{[-l|--long]}} {{[-R|--recursive]}} {{[-d|--domain]}} {{vm_name}} {{path/to/directory}} --csv`
