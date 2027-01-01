# ATTRIB

> Display or change file attributes.
> More information: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/attrib>.

- Display the attributes of a file:

`ATTRIB {{path/to/file}}`

- Mark a file as read-only:

`ATTRIB +R {{path/to/file}}`

- Clear the read-only attribute from all files in a directory and its subdirectories:

`ATTRIB -R {{path/to/directory}}/*.* /S`
