# tarsnap-keyregen

> Generate a new Tarsnap key file compatible with an existing one, for re-encrypting backups.
> See also: `tarsnap-recrypt`.
> More information: <https://www.tarsnap.com/man-tarsnap-keyregen.1.html>.

- Generate a new key file compatible with an existing key file:

`tarsnap-keyregen --keyfile {{path/to/new_key_file}} --oldkey {{path/to/old_key_file}} --user {{user_email}} --machine {{machine_name}}`

- Encrypt the new key file with a passphrase (it will be requested twice):

`tarsnap-keyregen --keyfile {{path/to/new_key_file}} --oldkey {{path/to/old_key_file}} --user {{user_email}} --machine {{machine_name}} --passphrased`

- Limit the memory used by the passphrase key derivation function:

`tarsnap-keyregen --keyfile {{path/to/new_key_file}} --oldkey {{path/to/old_key_file}} --user {{user_email}} --machine {{machine_name}} --passphrase-mem {{max_memory_in_bytes}}`

- Limit the time used by the passphrase key derivation function:

`tarsnap-keyregen --keyfile {{path/to/new_key_file}} --oldkey {{path/to/old_key_file}} --user {{user_email}} --machine {{machine_name}} --passphrase-time {{max_time_in_seconds}}`

- Print the version:

`tarsnap-keyregen --version`
