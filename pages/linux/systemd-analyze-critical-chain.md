# systemd-analyze critical-chain

> Print a tree of the time-critical chain of units that delayed the boot.
> See also: `systemd-analyze`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html#systemd-analyze%20critical-chain%20%5BUNIT...%5D>.

- Print the time-critical chain of bootup units:

`systemd-analyze critical-chain`

- Print the time-critical chain for a specific unit:

`systemd-analyze critical-chain {{default.target}}`

- Print the time-critical chains for several units:

`systemd-analyze critical-chain {{default.target}} {{multi-user.target}}`
