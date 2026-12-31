# procstat

> Muestra información detallada sobre los procesos en FreeBSD.
> Más información: <https://man.freebsd.org/cgi/man.cgi?query=procstat>.

- Muestra los descriptores de archivo de un proceso específico:

`procstat fds {{process_id}}`

- Muestra las asignaciones de memoria virtual de un proceso:

`procstat vm {{process_id}}`

- Muestra los argumentos de un proceso:

`procstat arguments {{process_id}}`

- Muestra los límites de recursos de un proceso:

`procstat rlimit {{process_id}}`
