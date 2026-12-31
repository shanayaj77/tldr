# mtd

> Interact with Memory Technology Device partitions on OpenWrt.
> See also: `sysupgrade`, `firstboot`.
> More information: <https://openwrt.org/docs/techref/mtd>.

- Write an image to an MTD partition:

`mtd write {{path/to/image.bin}} {{partition}}`

- Erase an MTD partition:

`mtd erase {{partition}}`

- Unlock an MTD partition before writing:

`mtd unlock {{partition}}`

- Write an image and reboot when finished:

`mtd -r write {{path/to/image.bin}} {{partition}}`

- Verify a written image against a partition:

`mtd verify {{path/to/image.bin}} {{partition}}`

- Dump a partition to a file:

`mtd dump {{partition}} > {{path/to/output.bin}}`
