# arthas-tt

> Record method calls and replay them later (time tunnel).
> See also: `arthas`, `arthas-watch`, `arthas-trace`.
> More information: <https://arthas.aliyun.com/en/doc/tt.html>.

- Record the calls of a method:

`tt -t {{class_pattern}} {{method_pattern}}`

- Record at most 3 calls of a method:

`tt -t {{class_pattern}} {{method_pattern}} -n 3`

- List all recorded calls:

`tt -l`

- Search recorded calls by method name:

`tt -s 'method.name=="{{method_name}}"'`

- Show the details of a recorded call:

`tt -i {{index}}`

- Replay a recorded call:

`tt -i {{index}} -p`

- Delete all recorded calls:

`tt --delete-all`
