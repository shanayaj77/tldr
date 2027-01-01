# arthas-vmtool

> Get instances of a class in the JVM and force garbage collection.
> See also: `arthas`.
> More information: <https://arthas.aliyun.com/en/doc/vmtool.html>.

- List up to 10 instances of a class:

`vmtool --action getInstances --className {{class_name}} --limit 10`

- List instances of a class loaded by a specific classloader:

`vmtool --action getInstances -c {{hashcode}} --className {{class_name}}`

- List instances and run an expression on them:

`vmtool --action getInstances --className {{class_name}} --express '{{expression}}'`

- List the names of all non-daemon threads:

`vmtool --action getInstances --className java.lang.Thread --limit -1 --express 'instances.{? #this.daemon == false}.{name}'`

- Force garbage collection:

`vmtool --action forceGc`

- Analyze heap usage, showing the top 5 classes and top 3 objects:

`vmtool --action heapAnalyze --classNum 5 --objectNum 3`

- Analyze the reference chain of a class:

`vmtool --action referenceAnalyze --className {{class_name}} --objectNum 5 --backtraceNum 3`
