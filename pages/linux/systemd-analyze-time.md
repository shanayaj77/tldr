# systemd-analyze time

> Show how long the system took to boot, split into firmware, loader, kernel, initrd and userspace phases.
> See also: `systemd-analyze`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html#systemd-analyze%20time>.

- Show how long the system took to boot:

`systemd-analyze time`

- Show the boot time (time is the default command, so it can be omitted):

`systemd-analyze`

- Show the boot time of a system rooted at a different directory:

`systemd-analyze --root={{path/to/root}} time`
