# pdisk

> Edit Apple partition maps on disks.
> See also: `diskutil`, `fdisk`.
> More information: <https://keith.github.io/xcode-man-pages/pdisk.8.html>.

- List the partition tables of all available drives:

`pdisk --list`

- List the partition table of a specific device:

`pdisk --list {{/dev/disk}}`

- Edit the partition table of a device interactively:

`pdisk {{/dev/disk}}`

- Open a device read-only, without writing to it:

`pdisk --readonly {{/dev/disk}}`

- Show HFS volume names instead of partition names when listing:

`pdisk --fname --list {{/dev/disk}}`

- Display help:

`pdisk --help`

- Display version:

`pdisk --version`
