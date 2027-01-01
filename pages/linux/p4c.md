# p4c

> Reference compiler for the P4 programming language.
> Compile P4-14 and P4-16 programs for software switches and other targets.
> More information: <https://p4lang.github.io/p4c/getting_started.html>.

- Compile a P4-16 program for the BMv2 `simple_switch` using the `v1model` architecture:

`p4c --target bmv2 --arch v1model {{path/to/program.p4}}`

- Compile a P4-14 program for the BMv2 `simple_switch`:

`p4c --target bmv2 --arch v1model --std p4-14 {{path/to/program.p4}}`

- Generate a P4Runtime P4Info file while compiling:

`p4c --target bmv2 --arch v1model --p4runtime-files {{path/to/p4info.txt}} {{path/to/program.p4}}`

- Compile using a specific backend and write the output to a file:

`p4c -b bmv2-ss-p4org {{path/to/program.p4}} -o {{path/to/output.json}}`

- Add a directory to the include search path:

`p4c --target bmv2 --arch v1model -I {{path/to/include}} {{path/to/program.p4}}`

- Display the supported target and architecture pairs:

`p4c --target-help`
