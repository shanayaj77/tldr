# tarsnap-keymgmt

> Generate subsets of Tarsnap key files with limited permissions.
> See also: `tarsnap`.
> More information: <https://www.tarsnap.com/man-tarsnap-keymgmt.1.html>.

- Create a key file that can only list and extract archives:

`tarsnap-keymgmt --outkeyfile {{path/to/new_key_file}} -r {{path/to/key_file}}`

- Create a key file that can only create archives:

`tarsnap-keymgmt --outkeyfile {{path/to/new_key_file}} -w {{path/to/key_file}}`

- Create a key file that can delete individual archives (implies read permission):

`tarsnap-keymgmt --outkeyfile {{path/to/new_key_file}} -d {{path/to/key_file}}`

- Create a key file that can delete all archives, but not individual ones:

`tarsnap-keymgmt --outkeyfile {{path/to/new_key_file}} --nuke {{path/to/key_file}}`

- Create a key file with read and write permissions, encrypted with a passphrase (it will be requested twice):

`tarsnap-keymgmt --outkeyfile {{path/to/new_key_file}} -r -w --passphrased {{path/to/key_file}}`

- Print the machine number associated with a key file:

`tarsnap-keymgmt --print-key-id {{path/to/key_file}}`

- Print the permissions of a key file:

`tarsnap-keymgmt --print-key-permissions {{path/to/key_file}}`
