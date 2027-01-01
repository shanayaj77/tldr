# virt-builder

> Build virtual machine images quickly from OS templates.
> More information: <https://libguestfs.org/virt-builder.1.html>.

- List the available OS templates:

`virt-builder {{[-l|--list]}}`

- Show the installation notes for a template:

`virt-builder --notes {{fedora-41}}`

- Build a virtual machine image from a template:

`virt-builder {{fedora-41}}`

- Build a virtual machine image with a custom output file and format:

`virt-builder {{fedora-41}} {{[-o|--output]}} {{path/to/image.qcow2}} --format qcow2`

- Build a virtual machine image and set its hostname and root password:

`virt-builder {{fedora-41}} --hostname {{vm.example.com}} --root-password password:{{password}}`

- Build a virtual machine image and install packages in it:

`virt-builder {{fedora-41}} --install {{package1,package2,...}}`
