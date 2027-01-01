# virt-login-shell

> Execute a shell inside the LXC container matching the current username.
> Note: It cannot be run by root.
> More information: <https://libvirt.org/manpages/virt-login-shell.html>.

- Join the container matching the current username:

`virt-login-shell`

- Run a command inside the container instead of an interactive shell:

`virt-login-shell -c {{command}}`

- Run a command with arguments inside the container:

`virt-login-shell -c '{{command}} {{argument}}'`

- Display help:

`virt-login-shell {{[-h|--help]}}`

- Display the version:

`virt-login-shell {{[-V|--version]}}`
