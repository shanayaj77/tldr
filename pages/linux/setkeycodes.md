# setkeycodes

> Load kernel scancode-to-keycode mapping table entries.
> See also: `getkeycodes`, `loadkeys`, `showkey`.
> More information: <https://manned.org/setkeycodes>.

- Map a scancode (in hexadecimal) to a keycode (in decimal):

`sudo setkeycodes {{e06f}} {{112}}`

- Map multiple scancodes to keycodes at once:

`sudo setkeycodes {{e06f}} {{112}} {{e06e}} {{113}}`

- Map a scancode to a keycode on a specific console device:

`sudo setkeycodes -C {{/dev/tty1}} {{e06f}} {{112}}`

- Display help:

`setkeycodes --help`

- Display version information:

`setkeycodes --version`
