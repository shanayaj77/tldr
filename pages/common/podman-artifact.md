# podman artifact

> Manage OCI artifacts.
> See also: `podman login`.
> More information: <https://docs.podman.io/en/latest/markdown/podman-artifact.1.html>.

- List OCI artifacts in the local store:

`podman artifact ls`

- Add a file to an artifact in the local store:

`podman artifact add {{quay.io/myartifact/mytxt:latest}} {{path/to/file}}`

- Pull an artifact from a registry:

`podman artifact pull {{quay.io/myartifact/mytxt:latest}}`

- Inspect an artifact:

`podman artifact inspect {{quay.io/myartifact/mytxt:latest}}`

- Push an artifact to a registry:

`podman artifact push {{quay.io/myartifact/mytxt:latest}}`

- Extract an artifact to a local path:

`podman artifact extract {{quay.io/myartifact/mytxt:latest}} {{path/to/directory}}`

- Remove an artifact from the local store:

`podman artifact rm {{quay.io/myartifact/mytxt:latest}}`
