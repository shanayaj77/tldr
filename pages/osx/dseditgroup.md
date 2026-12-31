# dseditgroup

> Edit groups in Directory Services on macOS.
> More information: <https://keith.github.io/xcode-man-pages/dseditgroup.8.html>.

- Show the details of a group, including its members:

`dseditgroup -o read {{group_name}}`

- Create a new group:

`sudo dseditgroup -o create {{group_name}}`

- Add a user to a group:

`sudo dseditgroup -o edit -a {{username}} -t user {{group_name}}`

- Remove a user from a group:

`sudo dseditgroup -o edit -d {{username}} -t user {{group_name}}`

- Delete a group:

`sudo dseditgroup -o delete {{group_name}}`

- Check whether a user is a member of a group:

`dseditgroup -o checkmember -m {{username}} {{group_name}}`

- Check whether the current user is a member of a group:

`dseditgroup -o checkmember {{group_name}}`
