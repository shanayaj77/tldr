# qemu-system-arm

> Emulate the `arm` architecture.
> More information: <https://www.qemu.org/docs/master/system/arm/virt.html>.

- Boot a kernel emulating the `arm` architecture:

`qemu-system-arm -M virt -kernel {{kernel_image}} -nographic`

- Boot a kernel with a specific CPU model and amount of memory:

`qemu-system-arm -M virt -cpu {{cortex-a15}} -m {{1024}} -kernel {{kernel_image}} -nographic`

- Boot a kernel with a device tree and kernel command line:

`qemu-system-arm -M virt -kernel {{kernel_image}} -dtb {{device_tree.dtb}} -append {{console=ttyAMA0}} -nographic`

- List the supported machine types:

`qemu-system-arm {{[-M|-machine]}} help`

- List the supported CPU models:

`qemu-system-arm -cpu help`

- Exit non-graphical QEMU:

`<Ctrl a><x>`
