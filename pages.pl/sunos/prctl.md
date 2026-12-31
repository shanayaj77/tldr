# prctl

> Pobieraj lub ustawiaj kontrolę zasobów uruchomionych procesów, zadań i projektów.
> Więcej informacji: <https://www.unix.com/man-page/sunos/1/prctl>.

- Sprawdź limity procesów i uprawnienia:

`prctl {{process_id}}`

- Sprawdź limity procesów i uprawnienia w formacie przetwarzalnym przez maszynę:

`prctl -P {{process_id}}`

- Uzyskaj określony limit dla uruchomionego procesu:

`prctl -n process.max-file-descriptor {{process_id}}`
