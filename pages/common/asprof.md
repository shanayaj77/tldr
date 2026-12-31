# asprof

> Profile a running Java application with Async-profiler, collecting CPU, allocation, or lock profiles.
> More information: <https://github.com/async-profiler/async-profiler>.

- Profile a Java process for 30 seconds and write a flame graph to a file:

`asprof -d {{30}} -f {{path/to/flamegraph.html}} {{pid}}`

- Start CPU profiling until explicitly stopped:

`asprof start {{pid}}`

- Stop profiling and write the collected profile to a file:

`asprof stop -f {{path/to/output.html}} {{pid}}`

- Profile memory allocations instead of CPU time:

`asprof -e {{alloc}} -d {{30}} -f {{path/to/output.html}} {{pid}}`

- Profile with wall-clock timing:

`asprof -e {{wall}} -d {{30}} -f {{path/to/output.html}} {{pid}}`

- List the profiling events supported by the target JVM:

`asprof list {{pid}}`

- Display version information:

`asprof --version`
