# VBoxManage storageattach

> Attach and detach storage media to and from a virtual machine.
> More information: <https://www.virtualbox.org/manual/ch08.html#vboxmanage-storageattach>.

- Attach a hard disk image to a virtual machine:

`VBoxManage storageattach {{uuid|vm_name}} --storagectl {{SATA}} --port {{0}} --device {{0}} --type hdd --medium {{path/to/disk.vdi}}`

- Attach an ISO image as a DVD drive:

`VBoxManage storageattach {{uuid|vm_name}} --storagectl {{IDE}} --port {{1}} --device {{0}} --type dvddrive --medium {{path/to/image.iso}}`

- Attach an empty DVD drive to a virtual machine:

`VBoxManage storageattach {{uuid|vm_name}} --storagectl {{IDE}} --port {{1}} --device {{0}} --type dvddrive --medium emptydrive`

- Detach the medium from a device:

`VBoxManage storageattach {{uuid|vm_name}} --storagectl {{SATA}} --port {{0}} --device {{0}} --medium none`

- Make an attached disk hot-pluggable:

`VBoxManage storageattach {{uuid|vm_name}} --storagectl {{SATA}} --port {{0}} --device {{0}} --hotpluggable on`
