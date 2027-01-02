# automake

> Generación automatizada de Makefiles para proyectos de software que usan los estándares de GNU.
> Más información: <https://www.gnu.org/software/automake/manual/automake.html#automake-Invocation>.

- Ejecutar automake para regenerar los Makefiles tras editar `Makefile.am`:

`automake`

- Generar `Makefile.in` para un proyecto no GNU (modo foreign):

`automake --foreign`

- Añadir salida detallada para depuración:

`automake {{[-v|--verbose]}}`

- Añadir los archivos estándar que falten (INSTALL, COPYING, depcomp, etc.):

`automake {{[-a|--add-missing]}}`

- Mostrar ayuda:

`automake --help`
