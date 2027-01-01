# VBoxManage storagectl

> Add, remove and configure storage controllers of a virtual machine.
> More information: <https://www.virtualbox.org/manual/ch08.html#vboxmanage-storagectl>.

- Add a SATA storage controller to a virtual machine:

`VBoxManage storagectl {{uuid|vm_name}} --name {{SATA}} --add sata`

- Add an NVMe storage controller to a virtual machine:

`VBoxManage storagectl {{uuid|vm_name}} --name {{NVMe}} --add pcie --controller NVMe`

- Rename a storage controller:

`VBoxManage storagectl {{uuid|vm_name}} --name {{old_name}} --rename {{new_name}}`

- Set the number of ports on a storage controller:

`VBoxManage storagectl {{uuid|vm_name}} --name {{SATA}} --portcount {{4}}`

- Enable host I/O caching for a storage controller:

`VBoxManage storagectl {{uuid|vm_name}} --name {{SATA}} --hostiocache on`

- Remove a storage controller from a virtual machine:

`VBoxManage storagectl {{uuid|vm_name}} --name {{SATA}} --remove`
