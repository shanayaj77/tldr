# bootctl set-sysfail

> Set a boot entry to use in case of a system failure.
> See also: `bootctl`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/bootctl.html>.

- Show available boot loader entries and their IDs:

`bootctl list`

- Set a boot entry to use in case of a system failure:

`sudo bootctl set-sysfail {{entry_id}}`

- Set the currently booted entry as the system failure entry:

`sudo bootctl set-sysfail @current`

- Set a boot entry matching a `glob` as the system failure entry:

`sudo bootctl set-sysfail {{arch-linux*}}`

- Clear the system failure boot entry:

`sudo bootctl set-sysfail ""`
