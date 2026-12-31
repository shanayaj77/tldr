# networkctl label

> Show numerical IPv6 address selection labels from the kernel.
> This is the same information as `ip addrlabel` (see RFC 3484).
> More information: <https://www.freedesktop.org/software/systemd/man/latest/networkctl.html#label>.

- Show the address selection labels:

`networkctl label`

- Do not ellipsize the output:

`networkctl label {{[-l|--full]}}`

- Print output without the legend (column headers and footer):

`networkctl label --no-legend`

- Do not pipe output into a pager:

`networkctl label --no-pager`

- Output the address selection labels in JSON format:

`networkctl label --json={{short|pretty|off}}`
