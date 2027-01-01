# bootctl set-timeout

> Set the boot loader menu timeout.
> See also: `bootctl`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/bootctl.html>.

- Set the boot loader menu timeout to 10 seconds:

`sudo bootctl set-timeout 10`

- Set the boot loader menu timeout to one minute:

`sudo bootctl set-timeout 1min`

- Hide the boot loader menu and boot the default entry immediately:

`sudo bootctl set-timeout menu-hidden`

- Always show the boot loader menu without a timeout:

`sudo bootctl set-timeout menu-force`

- Revert to the boot loader's default menu timeout:

`sudo bootctl set-timeout ""`
