# bootctl set-default

> Set a boot entry as the default for all future boots.
> See also: `bootctl`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/bootctl.html>.

- Show available boot loader entries and their IDs:

`bootctl list`

- Set a boot entry as the default:

`sudo bootctl set-default {{entry_id}}`

- Set the currently booted entry as the default:

`sudo bootctl set-default @current`

- Set a boot entry matching a `glob` as the default:

`sudo bootctl set-default {{arch-linux*}}`

- Make the entry used for the next boot the default for all future boots:

`sudo bootctl set-default @oneshot`

- Clear the default boot entry:

`sudo bootctl set-default ""`
