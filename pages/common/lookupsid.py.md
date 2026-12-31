# lookupsid.py

> Enumerate domain (and local) users and groups from their SIDs by RID cycling over MS-LSARPC.
> Part of the Impacket suite.
> More information: <https://github.com/fortra/impacket>.

- Enumerate users and groups via RID cycling:

`lookupsid.py {{domain}}/{{username}}:{{password}}@{{target}}`

- Limit the RID range to enumerate:

`lookupsid.py {{domain}}/{{username}}:{{password}}@{{target}} {{2000}}`

- Enumerate without a password (null session):

`lookupsid.py -no-pass {{username}}@{{target}}`

- Authenticate with NTLM hashes instead of a password:

`lookupsid.py -hashes {{LM_Hash}}:{{NT_Hash}} {{domain}}/{{username}}@{{target}}`

- Enumerate domain SIDs via the domain controller:

`lookupsid.py -domain-sids {{domain}}/{{username}}:{{password}}@{{target}}`

- Specify the domain controller IP:

`lookupsid.py -dc-ip {{domain_controller_ip}} {{domain}}/{{username}}:{{password}}@{{target}}`
