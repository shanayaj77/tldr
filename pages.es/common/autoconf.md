# autoconf

> Genera scripts de configuración para configurar automáticamente paquetes de código fuente de software.
> Más información: <https://manned.org/autoconf>.

- Generar un script de configuración a partir de `configure.ac` (si está presente) o `configure.in` y guardar este script en `configure`:

`autoconf`

- Generar un script de configuración a partir de la plantilla especificada; muestra el resultado en `stdout`:

`autoconf {{archivo_de_plantilla}}`

- Generar un script de configuración a partir de la plantilla especificada (aunque el archivo de entrada no haya cambiado) y escribir el resultado en un archivo:

`autoconf {{[-f|--force]}} {{[-o|--output]}} {{archivo_de_salida}} {{archivo_de_plantilla}}`
