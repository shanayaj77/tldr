# openstack

> Unified command-line client for OpenStack cloud services.
> Some subcommands such as `help`, `image`, `server`, `volume`, `flavor`, `network`, `subnet`, and `port` have their own usage documentation.
> More information: <https://docs.openstack.org/python-openstackclient/latest/cli/man/openstack.html>.

- Display the version:

`openstack --version`

- List available commands:

`openstack --help`

- Display help for a specific command:

`openstack help {{command}}`

- Run a command against a cloud defined in `clouds.yaml`:

`openstack --os-cloud {{cloud_name}} server list`

- Authenticate with explicit credentials and display a server's details:

`openstack --os-auth-url {{auth_url}} --os-project-name {{project_name}} --os-username {{username}} --os-password {{password}} server show {{server_name}}`

- Run a command in a specific region:

`openstack --os-region-name {{region_name}} server list`

- Print shell completion functions:

`openstack complete`

- Run a command with verbose output:

`openstack --verbose server list`
