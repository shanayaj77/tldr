# helm search

> Search for Helm charts in repositories and the Artifact Hub.
> More information: <https://helm.sh/docs/helm/helm_search/>.

- Search repositories for charts matching a keyword:

`helm search repo {{keyword}}`

- Search repositories for charts matching a keyword, including pre-release versions:

`helm search repo {{keyword}} --devel`

- Search repositories for charts matching a version constraint:

`helm search repo {{keyword}} --version {{version_constraint}}`

- Search repositories using a `regex`:

`helm search repo {{keyword}} {{[-r|--regexp]}}`

- Show all versions of each matching chart:

`helm search repo {{keyword}} {{[-l|--versions]}}`

- Search the Artifact Hub for charts matching a keyword:

`helm search hub {{keyword}}`

- Search the Artifact Hub and print the results as JSON:

`helm search hub {{keyword}} {{[-o|--output]}} json`
