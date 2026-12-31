# koji list-builds

> List builds.
> More information: <https://docs.pagure.org/koji/>.

- List all builds:

`koji list-builds`

- List builds for a specific package:

`koji list-builds --package {{package}}`

- List builds by a specific owner:

`koji list-builds --owner {{owner}}`

- List builds in a specific state:

`koji list-builds --state {{state}}`

- List builds without printing the header information:

`koji list-builds --quiet`
