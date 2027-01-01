# homectl resize

> Change the disk space assigned to a home directory using the systemd-homed service.
> See also: `homectl`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/homectl.html>.

- Grow a home directory to 100 GiB:

`sudo homectl resize {{username}} 100G`

- Shrink a home directory to 50 GiB:

`sudo homectl resize {{username}} 50G`

- Give a home directory all available disk space:

`sudo homectl resize {{username}} max`

- Shrink a home directory to the smallest possible size:

`sudo homectl resize {{username}} min`

- Change the disk space of a home directory on a remote host:

`sudo homectl resize --host={{hostname}} {{username}} 100G`
