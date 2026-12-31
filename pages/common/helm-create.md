# helm create

> Create a new chart directory with common chart files.
> More information: <https://helm.sh/docs/helm/helm_create/>.

- Create a new chart in the current directory:

`helm create {{chart_name}}`

- Create a new chart at a specific path:

`helm create {{path/to/chart_name}}`

- Create a new chart from a starter scaffold:

`helm create {{chart_name}} {{[-p|--starter]}} {{starter_name}}`

- Create a new chart from a starter scaffold at an absolute path:

`helm create {{chart_name}} {{[-p|--starter]}} {{/absolute/path/to/starter}}`
