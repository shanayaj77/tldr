# helm get

> Get extended information about a release.
> More information: <https://helm.sh/docs/helm/helm_get/>.

- Download all information for a release:

`helm get all {{release_name}}`

- Download the values file for a release:

`helm get values {{release_name}}`

- Download all (computed) values for a release:

`helm get values {{release_name}} {{[-a|--all]}}`

- Download the manifest for a release:

`helm get manifest {{release_name}}`

- Download the notes for a release:

`helm get notes {{release_name}}`

- Download the hooks for a release:

`helm get hooks {{release_name}}`

- Download the metadata for a release:

`helm get metadata {{release_name}}`

- Download the values file for a specific revision of a release:

`helm get values {{release_name}} --revision {{revision}}`
