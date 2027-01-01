# arthas-jad

> Decompile the specified loaded classes into source code.
> See also: `arthas`, `arthas-redefine`.
> More information: <https://arthas.aliyun.com/en/doc/jad.html>.

- Decompile a class:

`jad {{class_name}}`

- Print only the source code, without classloader information:

`jad --source-only {{class_name}}`

- Decompile a specific method of a class:

`jad {{class_name}} {{method_name}}`

- Decompile a method without line numbers:

`jad {{class_name}} {{method_name}} --lineNumber false`

- Decompile a class loaded by a specific classloader:

`jad {{class_name}} -c {{hashcode}}`

- Decompile a class and dump the class files to a directory:

`jad {{class_name}} -d {{path/to/directory}}`
