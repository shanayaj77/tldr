# lxc image

> Manage images for LXD instances.
> More information: <https://canonical.com/lxd/docs/latest/reference/manpages/lxc/image/>.

- List all images:

`lxc image list`

- List images matching a specific string:

`lxc image list {{ubuntu}}`

- List images in CSV format:

`lxc image list --format {{csv}}`

- Show the properties of a specific image:

`lxc image show {{image}}`

- Copy an image from a remote server:

`lxc image copy {{image}} {{remote}}:`

- Delete a specific image:

`lxc image delete {{image}}`
