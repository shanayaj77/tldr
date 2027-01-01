# grub-kbdcomp

> Generate a GRUB keyboard layout file.
> More information: <https://man.archlinux.org/man/grub-kbdcomp.1>.

- Generate a GRUB keyboard layout file from the Dvorak layout:

`grub-kbdcomp {{[-o|--output]}} {{path/to/dvorak.gkb}} {{dvorak}}`

- Generate a GRUB keyboard layout file from the US layout with the Dvorak variant:

`grub-kbdcomp {{[-o|--output]}} {{path/to/keymap.gkb}} {{us}} {{dvorak}}`

- Generate a GRUB keyboard layout file in the GRUB layouts directory:

`sudo grub-kbdcomp {{[-o|--output]}} {{/boot/grub/layouts/dvorak.gkb}} {{dvorak}}`

- Display help:

`grub-kbdcomp {{[-h|--help]}}`

- Display version:

`grub-kbdcomp {{[-V|--version]}}`
