# lxc file

> Manage files in LXD instances.
> More information: <https://canonical.com/lxd/docs/latest/reference/manpages/lxc/file/>.

- Push a file into an instance:

`lxc file push {{path/to/local_file}} {{instance_name}}/{{path/to/remote_file}}`

- Pull a file from an instance:

`lxc file pull {{instance_name}}/{{path/to/remote_file}} {{path/to/local_directory}}`

- Edit a file in an instance:

`lxc file edit {{instance_name}}/{{path/to/file}}`

- Delete a file in an instance:

`lxc file delete {{instance_name}}/{{path/to/file}}`

- Push a directory into an instance recursively:

`lxc file push --recursive {{path/to/local_directory}} {{instance_name}}/{{path/to/remote_directory}}`

- Create any missing parent directories when pushing a file:

`lxc file push --create-dirs {{path/to/local_file}} {{instance_name}}/{{path/to/remote_file}}`
