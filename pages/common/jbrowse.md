# jbrowse

> Set up and manage JBrowse 2, a genome browser for visualizing DNA sequences and annotations.
> More information: <https://jbrowse.org/jb2/docs/cli/>.

- Display the version:

`jbrowse --version`

- Create a new JBrowse 2 installation in a directory:

`jbrowse create {{path/to/jbrowse2}}`

- Add a reference assembly from a FASTA file, copying it into the installation:

`jbrowse add-assembly {{genome.fa}} --load copy --out {{path/to/jbrowse2}}`

- Add a hosted reference assembly by genome name:

`jbrowse add-assembly --genome {{hg38}} --out {{path/to/jbrowse2}}`

- Add a track from an alignment or annotation file, copying it into the installation:

`jbrowse add-track {{reads.bam}} --load copy --out {{path/to/jbrowse2}}`

- Build a text index for searching track features:

`jbrowse text-index --out {{path/to/jbrowse2}}`

- Upgrade an existing installation to the latest JBrowse 2 release:

`jbrowse upgrade {{path/to/jbrowse2}}`
