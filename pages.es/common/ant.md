# ant

> Apache Ant: compila y gestiona proyectos basados en Java.
> Más información: <https://ant.apache.org/manual/index.html>.

- Compilar un proyecto con el archivo de compilación predeterminado `build.xml`:

`ant`

- Compilar un proyecto usando un archivo de compilación distinto de `build.xml`:

`ant {{[-f|-buildfile]}} {{archivo_de_compilación.xml}}`

- Mostrar información sobre los posibles objetivos de este proyecto:

`ant {{[-p|-projecthelp]}}`

- Mostrar información de depuración:

`ant {{[-d|-debug]}}`

- Ejecutar todos los objetivos que no dependan de objetivos fallidos:

`ant {{[-k|-keep-going]}}`
