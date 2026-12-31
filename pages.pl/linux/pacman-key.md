# pacman-key

> Skrypt opakowujący dla GnuPG używany do zarządzania pękiem kluczy pacmana.
> Zobacz także: `pacman`.
> Więcej informacji: <https://manned.org/pacman-key>.

- Zainicjalizuj pęk kluczy pacmana:

`sudo pacman-key --init`

- Dodaj domyślne klucze Arch Linuksa:

`sudo pacman-key --populate`

- Wyświetl klucze z pęku publicznego:

`pacman-key {{[-l|--list-keys]}}`

- Dodaj podane klucze:

`sudo pacman-key {{[-a|--add]}} {{ścieżka/do/klucza.gpg}}`

- Pobierz klucz z serwera kluczy:

`sudo pacman-key {{[-r|--recv-keys]}} "{{user_id|imię|email}}"`

- Wyświetl odcisk podanego klucza:

`pacman-key {{[-f|--finger]}} "{{user_id|imię|email}}"`

- Podpisz zaimportowany klucz lokalnie:

`sudo pacman-key --lsign-key "{{user_id|imię|email}}"`

- Usuń podany klucz:

`sudo pacman-key {{[-d|--delete]}} "{{user_id|imię|email}}"`
