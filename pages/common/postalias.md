# postalias

> Postfix alias database maintenance.
> Create, update, query, or delete entries in Postfix alias databases.
> See also: `postmap`.
> More information: <https://www.postfix.org/postalias.1.html>.

- Create or update an alias database from its source file using the default database type:

`sudo postalias {{/etc/aliases}}`

- Create or update an alias database with a specific database type:

`sudo postalias {{hash|btree|cdb|dbm|lmdb}}:{{path/to/aliases}}`

- Query an alias database for an alias and print its mapped value:

`postalias -q {{alias}} {{hash|btree|cdb|dbm|lmdb}}:{{path/to/aliases}}`

- Delete an alias from an alias database:

`sudo postalias -d {{alias}} {{hash|btree|cdb|dbm|lmdb}}:{{path/to/aliases}}`

- Print all entries from an alias database:

`postalias -s {{hash|btree|cdb|dbm|lmdb}}:{{path/to/aliases}}`

- Add entries from `stdin` to an existing alias database without truncating it:

`echo "{{alias}}: {{user@example.com}}" | sudo postalias -i {{hash|btree|cdb|dbm|lmdb}}:{{path/to/aliases}}`
