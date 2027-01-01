# virt-cat

> Display files in a virtual machine or disk image.
> More information: <https://libguestfs.org/virt-cat.1.html>.

- Display a file from a libvirt guest:

`virt-cat {{[-d|--domain]}} {{vm_name}} {{path/to/file}}`

- Display a file from a disk image:

`virt-cat {{[-a|--add]}} {{path/to/image.qcow2}} {{path/to/file}}`

- Display multiple files from a libvirt guest:

`virt-cat {{[-d|--domain]}} {{vm_name}} {{path/to/file1}} {{path/to/file2}}`

- Display a log file from a libvirt guest and show only the last lines:

`virt-cat {{[-d|--domain]}} {{vm_name}} {{/var/log/yum.log}} | tail`

- Display a file from a disk image with an explicitly specified format:

`virt-cat --format {{raw}} {{[-a|--add]}} {{path/to/image.img}} {{path/to/file}}`
