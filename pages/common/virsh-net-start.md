# virsh net-start

> Start a previously defined inactive virtual network.
> More information: <https://libvirt.org/manpages/virsh.html>.

- Start a virtual network:

`sudo virsh net-start {{network}}`

- Start the default virtual network:

`sudo virsh net-start default`

- Start a network on a specific hypervisor connection:

`sudo virsh {{[-c|--connect]}} {{qemu:///system}} net-start {{network}}`

- Start a network identified by its UUID:

`sudo virsh net-start {{network_uuid}}`

- Start a network and list active networks to confirm it is running:

`sudo virsh net-start {{network}} && virsh net-list`
