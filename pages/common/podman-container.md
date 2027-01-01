# podman container

> Manage containers.
> See also: `podman ps`, `podman run`.
> More information: <https://docs.podman.io/en/latest/markdown/podman-container.1.html>.

- List containers:

`podman container {{[ls|list]}}`

- List all containers, including stopped ones:

`podman container ls {{[-a|--all]}}`

- Check if a container exists in local storage:

`podman container exists {{container_name}}`

- Remove all stopped containers:

`podman container prune`

- Remove all stopped containers without asking for confirmation:

`podman container prune {{[-f|--force]}}`

- Clean up a container's network and mountpoints:

`podman container cleanup {{container_name}}`
