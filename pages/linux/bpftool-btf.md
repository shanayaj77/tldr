# bpftool-btf

> Inspect BPF Type Format (BTF) data.
> See also: `bpftool`.
> More information: <https://manned.org/bpftool-btf>.

- List all loaded BTF objects:

`bpftool btf list`

- Show information about a specific BTF object:

`bpftool btf show id {{123}}`

- Dump the BTF types of a BTF object:

`bpftool btf dump id {{123}}`

- Dump the BTF types of a BPF map's key:

`bpftool btf dump map id {{123}} key`

- Dump the BTF types of a BPF program:

`bpftool btf dump prog id {{456}}`

- Dump the BTF data from a file as C code:

`bpftool btf dump file {{path/to/file}} format c`

- Generate a C header from the kernel's BTF data:

`bpftool btf dump file /sys/kernel/btf/vmlinux format c > {{vmlinux.h}}`
