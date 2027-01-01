# snakemake

> Run reproducible and scalable data analysis workflows defined in Snakefiles.
> See also: `snakefmt`.
> More information: <https://snakemake.readthedocs.io/en/stable/>.

- Run the workflow in the current directory using a specific number of cores:

`snakemake --cores {{4}}`

- Perform a dry run to see which jobs would be executed without running them:

`snakemake --cores {{4}} --dry-run`

- Run a workflow defined in a specific Snakefile:

`snakemake --cores {{4}} --snakefile {{path/to/Snakefile}}`

- Run a workflow up to a specific target file or rule:

`snakemake --cores {{4}} {{path/to/output_file}}`

- List all rules defined in the workflow:

`snakemake --list`

- Visualize the job DAG as a PDF file:

`snakemake --dag | dot -Tpdf > {{dag.pdf}}`

- Remove the lock on the working directory after an interrupted run:

`snakemake --unlock`

- Generate an HTML report of a completed workflow run:

`snakemake --report {{path/to/report.html}}`
