# VBoxManage guestcontrol

> Run programs and manage files inside a running virtual machine.
> More information: <https://www.virtualbox.org/manual/ch08.html#vboxmanage-guestcontrol>.

- Run a command inside the guest and wait for it to finish:

`VBoxManage guestcontrol {{uuid|vm_name}} run --exe {{/bin/ls}} --username {{username}} --password {{password}} -- {{/bin/ls}} -l`

- Start a program inside the guest without waiting for it to finish:

`VBoxManage guestcontrol {{uuid|vm_name}} start --exe {{/usr/bin/firefox}} --username {{username}} --password {{password}} -- {{/usr/bin/firefox}}`

- Copy a file from the host to the guest:

`VBoxManage guestcontrol {{uuid|vm_name}} copyto --target-directory {{/home/user}} --username {{username}} --password {{password}} {{path/to/file}}`

- Copy a file from the guest to the host:

`VBoxManage guestcontrol {{uuid|vm_name}} copyfrom --username {{username}} --password {{password}} {{/home/user/file}} {{path/to/host_directory}}`

- Create a directory inside the guest:

`VBoxManage guestcontrol {{uuid|vm_name}} mkdir --parents --username {{username}} --password {{password}} {{/home/user/new_directory}}`

- Show information about a file inside the guest:

`VBoxManage guestcontrol {{uuid|vm_name}} stat --username {{username}} --password {{password}} {{/home/user/file}}`

- List the running processes inside the guest:

`VBoxManage guestcontrol {{uuid|vm_name}} list processes`
