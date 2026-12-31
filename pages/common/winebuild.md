# winebuild

> Generate the assembly and object files needed to build Wine DLLs and executables.
> More information: <https://manned.org/winebuild>.

- Build an assembly file for a DLL from a `.spec` or `.def` file:

`winebuild --dll --export {{path/to/spec_file}} --output {{path/to/output_file}}`

- Build an assembly file for an executable:

`winebuild --exe --filename {{module_name}} --output {{path/to/output_file}}`

- Build a `.def` file from a spec file:

`winebuild --def --export {{path/to/spec_file}}`

- Build a static import library from a spec file:

`winebuild --implib --export {{path/to/spec_file}} --output {{path/to/library.a}}`

- Generate 64-bit code:

`winebuild -m64 --dll --export {{path/to/spec_file}}`
