# homectl update

> Change the settings of a user account and home directory using the systemd-homed service.
> See also: `homectl`.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/homectl.html>.

- Change the nice level of a user to 5 and set an environment variable for them:

`sudo homectl update {{username}} --nice=5 --setenv={{VARIABLE=value}}`

- Allow a FIDO2 security token to unlock a user's home directory:

`sudo homectl update {{username}} --fido2-device=auto`

- Add a recovery key to a user account:

`sudo homectl update {{username}} --recovery-key=yes`

- Add an SSH public key to a user's authorized keys:

`sudo homectl update {{username}} --ssh-authorized-keys={{path/to/key.pub}}`

- Use LUKS storage on this machine and CIFS storage on all other machines:

`sudo homectl update {{username}} --match=this --storage=luks --match=other --storage=cifs`

- Update a user account from a JSON user record file:

`sudo homectl update {{username}} --identity={{path/to/user.json}}`
