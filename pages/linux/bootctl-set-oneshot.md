# bootctl set-oneshot

> Set a boot entry as the default for the next boot only.
> See also: `bootctl`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/bootctl.html>.

- Show available boot loader entries and their IDs:

`bootctl list`

- Set a boot entry as the default for the next boot only:

`sudo bootctl set-oneshot {{entry_id}}`

- Set the currently booted entry as the default for the next boot:

`sudo bootctl set-oneshot @current`

- Set a boot entry matching a `glob` as the default for the next boot:

`sudo bootctl set-oneshot {{arch-linux*}}`

- Clear the one-shot boot entry:

`sudo bootctl set-oneshot ""`
