# distrobox

> Use any Linux distribution inside your terminal in a container. Install & use packages inside it while tightly integrating with the host OS, sharing storage (`home` directory) and hardware.
> Some subcommands such as `create`, `enter`, `list`, `upgrade`, `stop`, and `rm` have their own usage documentation.
> See also: `distrobox-export`, `distrobox-host-exec`.
> More information: <https://github.com/89luca89/distrobox>.

- Create a Distrobox container using the Ubuntu image:

`distrobox create {{container_name}} {{[-i|--image]}} {{ubuntu:latest}}`

- Enter a Distrobox container:

`distrobox enter {{container_name}}`

- Enter a Distrobox container and run a command at login:

`distrobox enter {{container_name}} -- {{sh -l}}`

- List all Distrobox containers:

`distrobox list`

- Upgrade a container using the container's native package manager:

`distrobox upgrade {{container_name}}`

- Stop a Distrobox container:

`distrobox stop {{container_name}}`

- Remove a Distrobox container:

`distrobox rm {{container_name}}`
