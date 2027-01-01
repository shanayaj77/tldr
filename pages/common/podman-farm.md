# podman farm

> Farm out builds to machines running Podman for different architectures.
> See also: `podman build`.
> More information: <https://docs.podman.io/en/latest/markdown/podman-farm.1.html>.

- List farms:

`podman farm list`

- Create a farm:

`podman farm create {{farm_name}}`

- Create a farm with connections to build machines:

`podman farm create {{farm_name}} {{connection1}} {{connection2}}`

- Add connections to an existing farm:

`podman farm update --add {{connection1}},{{connection2}} {{farm_name}}`

- Set a farm as the default farm:

`podman farm update --default {{farm_name}}`

- Build an image on a farm and bundle it into a manifest list:

`podman farm build --farm {{farm_name}} -t {{image}} {{path/to/context}}`

- Remove a farm:

`podman farm remove {{farm_name}}`
