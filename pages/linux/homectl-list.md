# homectl list

> List home directories managed by the systemd-homed service.
> See also: `homectl`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/homectl.html>.

- List all home directories:

`homectl list`

- List all home directories (list is the default command, so it can be omitted):

`homectl`

- List home directories without the column headers and footer:

`homectl list --no-legend`

- List home directories on a remote host:

`homectl list --host={{hostname}}`

- List home directories in a local container:

`homectl list --machine={{container}}`
