# varlinkctl

> Introspect and invoke Varlink services.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/varlinkctl.html>.

- Show information about a service:

`varlinkctl info {{/run/systemd/resolve/io.systemd.Resolve}}`

- List interfaces implemented by a service:

`varlinkctl list-interfaces {{/run/systemd/resolve/io.systemd.Resolve}}`

- List methods implemented by a service:

`varlinkctl list-methods {{/run/systemd/resolve/io.systemd.Resolve}}`

- Show the interface definition of a service:

`varlinkctl introspect {{/run/systemd/resolve/io.systemd.Resolve}} {{io.systemd.Resolve}}`

- Call a method on a service:

`varlinkctl call {{/run/systemd/resolve/io.systemd.Resolve}} {{io.systemd.Resolve.ResolveHostname}} '{{"name":"systemd.io","family":2}}'`

- Call a method and print the reply as pretty JSON:

`varlinkctl call {{/run/systemd/resolve/io.systemd.Resolve}} {{io.systemd.Resolve.ResolveHostname}} '{{"name":"systemd.io","family":2}}' --json=pretty`

- List Varlink services registered on the system:

`varlinkctl list-registry`

- Validate a Varlink interface definition file:

`varlinkctl validate-idl {{path/to/interface.varlink}}`
