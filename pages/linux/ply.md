# ply

> Dynamically instrument the Linux kernel to aggregate and extract user-defined data.
> See also: `bpftrace`.
> More information: <https://wkz.github.io/ply/ply.1.html>.

- Display version:

`ply --version`

- Run a ply program from a file:

`sudo ply {{path/to/program.ply}}`

- Print the name, PID and path of every file opened on the system:

`sudo ply '{{kprobe:SyS_openat { print(comm, pid, str(arg1)); }}}'`

- Count all system calls, grouped by function:

`sudo ply '{{kprobe:SyS_* { @[caller] = count(); }}}'`

- Record the distribution of the return value of `read`:

`sudo ply '{{kretprobe:SyS_read { @["dist"] = quantize(retval); }}}'`

- Run a program until a command exits, then stop tracing:

`sudo ply --command {{command}} {{path/to/program.ply}}`

- Check that a program compiles, without instrumenting the system:

`ply --dry-run {{path/to/program.ply}}`
