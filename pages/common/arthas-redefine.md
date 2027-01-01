# arthas-redefine

> Load external class files and redefine the loaded classes in the JVM.
> See also: `arthas`, `arthas-jad`.
> More information: <https://arthas.aliyun.com/en/doc/redefine.html>.

- Redefine a class from a compiled class file:

`redefine {{path/to/file.class}}`

- Redefine multiple class files at once:

`redefine {{path/to/file1.class}} {{path/to/file2.class}}`

- Redefine a class and its inner class:

`redefine {{path/to/Test.class}} {{path/to/Test\$Inner.class}}`

- Redefine a class loaded by a specific classloader:

`redefine -c {{hashcode}} {{path/to/file.class}}`

- Redefine a class using the classloader class name:

`redefine --classLoaderClass {{class_loader_class}} {{path/to/file.class}}`
