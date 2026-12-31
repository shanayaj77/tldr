# nroff

> Format documents with groff for terminal (TTY) devices.
> See also: `groff`, `troff`.
> More information: <https://manned.org/nroff>.

- Format a document for the terminal:

`nroff {{path/to/document.roff}}`

- Format a man page using the man macro package:

`nroff -man {{path/to/manpage.1}}`

- Format a document using a specific output device:

`nroff -T {{utf8}} {{path/to/document.roff}}`

- Start page numbering at a specific page:

`nroff -n {{3}} {{path/to/document.roff}}`

- Show the `groff` command that would be run, without executing it:

`nroff -V {{path/to/document.roff}}`

- Display help:

`nroff --help`

- Display version information:

`nroff --version`
