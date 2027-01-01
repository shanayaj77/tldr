# virt-host-validate

> Validate that a host is configured to run libvirt hypervisor drivers.
> More information: <https://libvirt.org/manpages/virt-host-validate.html>.

- Check support for all hypervisor drivers:

`sudo virt-host-validate`

- Check support for QEMU/KVM only:

`sudo virt-host-validate qemu`

- Check support for LXC containers only:

`sudo virt-host-validate lxc`

- Check support for the bhyve hypervisor only:

`sudo virt-host-validate bhyve`

- Only show output for checks that do not pass:

`sudo virt-host-validate {{[-q|--quiet]}}`

- Display the version:

`virt-host-validate {{[-v|--version]}}`
