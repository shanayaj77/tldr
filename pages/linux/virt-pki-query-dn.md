# virt-pki-query-dn

> Extract the Distinguished Name from a PEM certificate.
> More information: <https://libvirt.org/manpages/virt-pki-query-dn.html>.

- Display the Distinguished Name of a certificate:

`virt-pki-query-dn {{path/to/certificate.pem}}`

- Display the Distinguished Name of the libvirt server certificate:

`virt-pki-query-dn /etc/pki/libvirt/servercert.pem`

- Display help:

`virt-pki-query-dn {{[-h|--help]}}`

- Display the version:

`virt-pki-query-dn {{[-V|--version]}}`
