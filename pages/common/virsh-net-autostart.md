# virsh net-autostart

> Configure a virtual network to start automatically at boot.
> More information: <https://libvirt.org/manpages/virsh.html>.

- Enable autostart for a virtual network:

`sudo virsh net-autostart {{network}}`

- Enable autostart for the default virtual network:

`sudo virsh net-autostart default`

- Disable autostart for a virtual network:

`sudo virsh net-autostart {{network}} --disable`

- Enable autostart for a network on a specific hypervisor connection:

`sudo virsh {{[-c|--connect]}} {{qemu:///system}} net-autostart {{network}}`

- Enable autostart for a network identified by its UUID:

`sudo virsh net-autostart {{network_uuid}}`
