# homectl create

> Create a user account and home directory using the systemd-homed service.
> See also: `homectl`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/homectl.html>.

- Create a user account and home directory:

`sudo homectl create {{username}}`

- Create a user with a real name, in a group, and with 500 MiB of disk space:

`sudo homectl create {{username}} --real-name="{{full_name}}" --member-of={{group}} --disk-size=500M`

- Create a user on a USB storage device with a limit of 500 concurrent tasks:

`sudo homectl create {{username}} --real-name="{{full_name}}" --image-path={{path/to/device}} --tasks-max=500`

- Create a user with LUKS encrypted storage:

`sudo homectl create {{username}} --storage=luks`

- Create a user from a JSON user record file:

`sudo homectl create --identity={{path/to/user.json}}`
