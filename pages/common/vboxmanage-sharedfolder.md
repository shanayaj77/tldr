# VBoxManage sharedfolder

> Share folders on the host with a virtual machine.
> More information: <https://www.virtualbox.org/manual/ch08.html#vboxmanage-sharedfolder>.

- Share a folder on the host with a virtual machine:

`VBoxManage sharedfolder add {{uuid|vm_name}} --name {{shared}} --hostpath {{path/to/folder}}`

- Share a folder read-only:

`VBoxManage sharedfolder add {{uuid|vm_name}} --name {{shared}} --hostpath {{path/to/folder}} --readonly`

- Share a folder and mount it automatically inside the guest:

`VBoxManage sharedfolder add {{uuid|vm_name}} --name {{shared}} --hostpath {{path/to/folder}} --automount`

- Share a folder temporarily, until the virtual machine is shut down:

`VBoxManage sharedfolder add {{uuid|vm_name}} --name {{shared}} --hostpath {{path/to/folder}} --transient`

- Remove a shared folder from a virtual machine:

`VBoxManage sharedfolder remove {{uuid|vm_name}} --name {{shared}}`
