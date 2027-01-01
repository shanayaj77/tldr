# onehost create

> Create a new OpenNebula host.
> See also: `onehost`.
> More information: <https://docs.opennebula.io/7.2/product/cluster_configuration/hosts_and_clusters/hosts/>.

- Create a host using the KVM information and virtualization drivers:

`onehost create {{host01}} --im kvm --vm kvm`

- Create a host using the short driver options:

`onehost create {{host01}} -i kvm -v kvm`

- Create a host and add it to a cluster:

`onehost create {{host01}} --im kvm --vm kvm --cluster {{my_cluster}}`

- Create a host from a template file:

`onehost create {{host01}} --im kvm --vm kvm {{path/to/template}}`
