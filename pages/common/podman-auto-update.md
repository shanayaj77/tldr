# podman auto-update

> Automatically update containers based on available image updates.
> More information: <https://docs.podman.io/en/latest/markdown/podman-auto-update.1.html>.

- Check for available updates without applying them:

`podman auto-update --dry-run`

- Update containers that are configured for automatic updates:

`podman auto-update`

- Check for updates to containers using a specific image:

`podman auto-update --dry-run --filter ancestor={{quay.io/example/web:latest}}`

- Update containers belonging to a deployment, selected by a label:

`podman auto-update --filter label={{com.example.deploy.repository=example/web}}`

- Show pending updates in a custom format:

`podman auto-update --dry-run --format "\{\{.Image\}\} \{\{.Updated\}\}"`
