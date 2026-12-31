# autopasswd

> Change a user's password non-interactively.
> More information: <https://manned.org/autopasswd>.

- Change the password of a user:

`autopasswd {{username}} {{new_password}}`

- Change the password of the root user:

`autopasswd root {{new_password}}`

- Change the password of a user as root:

`sudo autopasswd {{username}} {{new_password}}`

- Show the help of `passwd`, since arguments are passed through to it:

`autopasswd -h`
