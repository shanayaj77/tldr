# virt-df

> Display free space on virtual machine filesystems.
> More information: <https://libguestfs.org/virt-df.1.html>.

- Display disk usage for all libvirt guests:

`virt-df`

- Display human-readable disk usage for a libvirt guest:

`virt-df {{[-d|--domain]}} {{vm_name}} {{[-h|--human-readable]}}`

- Display disk usage for a disk image:

`virt-df {{[-a|--add]}} {{path/to/image.qcow2}}`

- Display disk usage for a libvirt guest in CSV format:

`virt-df {{[-d|--domain]}} {{vm_name}} --csv`

- Display inode usage instead of block usage for a libvirt guest:

`virt-df {{[-d|--domain]}} {{vm_name}} {{[-i|--inodes]}}`
