# homectl passwd

> Change the password of a user account and home directory using the systemd-homed service.
> See also: `homectl`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/homectl.html>.

- Change the password of a specific user:

`sudo homectl passwd {{username}}`

- Change your own password:

`homectl passwd {{username}}`

- Change the password of a user on a remote host:

`sudo homectl passwd --host={{hostname}} {{username}}`

- Change the password of a user in a local container:

`sudo homectl passwd --machine={{container}} {{username}}`
