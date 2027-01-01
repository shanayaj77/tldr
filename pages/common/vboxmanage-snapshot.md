# VBoxManage snapshot

> Take, restore, list and delete snapshots of a virtual machine.
> More information: <https://www.virtualbox.org/manual/ch08.html#vboxmanage-snapshot>.

- Take a snapshot of a virtual machine:

`VBoxManage snapshot {{uuid|vm_name}} take {{snapshot_name}}`

- Take a snapshot of a running virtual machine without pausing it:

`VBoxManage snapshot {{uuid|vm_name}} take {{snapshot_name}} --live`

- List the snapshots of a virtual machine:

`VBoxManage snapshot {{uuid|vm_name}} list`

- Restore a virtual machine to a snapshot:

`VBoxManage snapshot {{uuid|vm_name}} restore {{snapshot_name}}`

- Restore a virtual machine to its current snapshot:

`VBoxManage snapshot {{uuid|vm_name}} restorecurrent`

- Rename a snapshot:

`VBoxManage snapshot {{uuid|vm_name}} edit {{snapshot_name}} --name {{new_name}}`

- Delete a snapshot:

`VBoxManage snapshot {{uuid|vm_name}} delete {{snapshot_name}}`
