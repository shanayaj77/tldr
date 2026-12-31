# helm show

> Display information about a chart.
> More information: <https://helm.sh/docs/helm/helm_show/>.

- Show all information of a chart:

`helm show all {{chart}}`

- Show the chart's definition:

`helm show chart {{chart}}`

- Show the chart's values:

`helm show values {{chart}}`

- Show the chart's README:

`helm show readme {{chart}}`

- Show the chart's CRDs:

`helm show crds {{chart}}`

- Show the values of a specific version of a chart:

`helm show values {{chart}} --version {{version}}`
