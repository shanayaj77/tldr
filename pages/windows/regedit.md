# regedit

> Edit the Windows registry using the graphical Registry Editor, and import or export registry data from the command line.
> See also: `reg`.
> More information: <https://ss64.com/nt/regedit.html>.

- Open the graphical Registry Editor:

`regedit`

- Import registry settings from a file:

`regedit {{path\\to\\file.reg}}`

- Import registry settings from a file without showing confirmation dialogs:

`regedit /s {{path\\to\\file.reg}}`

- Export the entire registry to a file:

`regedit /e {{path\\to\\file.reg}}`

- Export a specific registry key to a file:

`regedit /e {{path\\to\\file.reg}} {{key_name}}`

- Open an additional instance of the Registry Editor:

`regedit /m`
