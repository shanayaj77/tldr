# dnf needs-restarting

> Check whether a reboot is required or processes and services need restarting after package updates.
> Provided by the `dnf5-plugins` package.
> More information: <https://dnf5.readthedocs.io/en/latest/dnf5_plugins/needs_restarting.8.html>.

- Check whether a reboot is required after package updates:

`dnf needs-restarting`

- List the processes that need restarting:

`dnf needs-restarting --processes`

- List the processes that need restarting, excluding those handled by systemd services:

`dnf needs-restarting --processes --exclude-services`

- List the systemd services that need restarting:

`dnf needs-restarting --services`

- Check whether a reboot is required and output the result as JSON:

`dnf needs-restarting --json`

- List the systemd services that need restarting as JSON:

`dnf needs-restarting --services --json`
