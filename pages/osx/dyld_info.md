# dyld_info

> Display information used by dyld in Mach-O binaries.
> See also: `otool`, `install_name_tool`.
> More information: <https://keith.github.io/xcode-man-pages/dyld_info.1.html>.

- Display the default information for a binary (platform, segments, and linked dylibs):

`dyld_info {{path/to/binary}}`

- Display the dylibs a binary depends on:

`dyld_info -dependents {{path/to/binary}}`

- Display all dylibs a binary is linked against:

`dyld_info -linked_dylibs {{path/to/binary}}`

- Display the exported symbols of a binary:

`dyld_info -exports {{path/to/binary}}`

- Display the imported symbols of a binary:

`dyld_info -imports {{path/to/binary}}`

- Display the UUID of a binary:

`dyld_info -uuid {{path/to/binary}}`

- Display dependency information for a specific architecture in a universal binary:

`dyld_info -arch {{arm64}} -dependents {{path/to/binary}}`
