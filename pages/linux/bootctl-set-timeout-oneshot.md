# bootctl set-timeout-oneshot

> Set the boot loader menu timeout for the next boot only.
> See also: `bootctl`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/bootctl.html>.

- Set the boot loader menu timeout for the next boot to 10 seconds:

`sudo bootctl set-timeout-oneshot 10`

- Set the boot loader menu timeout for the next boot to one minute:

`sudo bootctl set-timeout-oneshot 1min`

- Hide the boot loader menu for the next boot:

`sudo bootctl set-timeout-oneshot menu-hidden`

- Always show the boot loader menu on the next boot:

`sudo bootctl set-timeout-oneshot menu-force`

- Revert to the boot loader's default menu timeout for the next boot:

`sudo bootctl set-timeout-oneshot ""`
