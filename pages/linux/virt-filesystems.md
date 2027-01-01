# virt-filesystems

> List filesystems, partitions, block devices, and LVM volumes in a virtual machine or disk image.
> More information: <https://libguestfs.org/virt-filesystems.1.html>.

- List the filesystems in a disk image:

`virt-filesystems {{[-a|--add]}} {{path/to/image.qcow2}}`

- List the filesystems in a libvirt guest:

`virt-filesystems {{[-d|--domain]}} {{vm_name}}`

- List filesystems with extra details and human-readable sizes:

`virt-filesystems {{[-a|--add]}} {{path/to/image.qcow2}} {{[-l|--long]}} {{[-h|--human-readable]}}`

- List partitions instead of filesystems:

`virt-filesystems {{[-a|--add]}} {{path/to/image.qcow2}} --partitions`

- List everything, including filesystems, partitions, block devices, and LVM volumes, with UUIDs:

`virt-filesystems {{[-a|--add]}} {{path/to/image.qcow2}} --all {{[-l|--long]}} --uuid`

- List filesystems in CSV format:

`virt-filesystems {{[-a|--add]}} {{path/to/image.qcow2}} --csv`
