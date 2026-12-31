# arm-none-eabi-gcc

> Cross-compile C and C++ code for bare-metal Arm Cortex-M and Cortex-R microcontrollers.
> Part of the Arm GNU Toolchain.
> More information: <https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain>.

- Compile a C source file into an executable for a Cortex-M4 microcontroller:

`arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb {{path/to/source.c}} -o {{path/to/output.elf}}`

- Compile with debug symbols and no optimization, for debugging:

`arm-none-eabi-gcc -g -O0 -mcpu=cortex-m0 -mthumb {{path/to/main.c}} -o {{path/to/main.elf}}`

- Compile a source file into an object file without linking:

`arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -c {{path/to/source.c}} -o {{path/to/output.o}}`

- Link object files into an executable using a linker script:

`arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -T {{path/to/linker.ld}} {{path/to/object1.o path/to/object2.o ...}} -o {{path/to/output.elf}}`

- Link with the smaller newlib-nano C library and stub system calls:

`arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb --specs=nano.specs --specs=nosys.specs {{path/to/source.c}} -o {{path/to/output.elf}}`

- Display the version of the compiler:

`arm-none-eabi-gcc --version`
