# mpifort

> Open MPI Fortran wrapper compiler.
> See also: `mpicc`.
> More information: <https://docs.open-mpi.org/en/main/man-openmpi/man1/ompi-wrapper-compiler.1.html>.

- Compile a source code file into an object file:

`mpifort -c {{path/to/file}}.f90`

- Link an object file and make an executable:

`mpifort -o {{executable}} {{path/to/object_file}}.o`

- Compile and link source code in a single command:

`mpifort -o {{executable}} {{path/to/file}}.f90`

- Display the command line that would be used to compile a file, without compiling it:

`mpifort --showme {{path/to/file}}.f90`

- Display the Open MPI version:

`mpifort --showme:version`
