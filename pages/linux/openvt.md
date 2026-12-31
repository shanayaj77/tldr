# openvt

> Start a program on a new virtual terminal (VT).
> See also: `chvt`.
> More information: <https://manned.org/openvt>.

- Run a command on the first free virtual terminal:

`openvt {{command}}`

- Run a command on a specific virtual terminal:

`openvt -c {{2}} {{command}}`

- Switch to the new virtual terminal when starting the command:

`openvt -s {{command}}`

- Run a login shell on a new virtual terminal:

`openvt -l`

- Wait for the command to complete:

`openvt -w {{command}}`

- Display version information:

`openvt -V`
