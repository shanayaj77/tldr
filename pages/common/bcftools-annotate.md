# bcftools annotate

> Add or remove annotations in VCF and BCF files.
> See also: `bcftools`.
> More information: <https://samtools.github.io/bcftools/bcftools.html#annotate>.

- Remove specific annotations:

`bcftools annotate {{[-x|--remove]}} ID,INFO/DP,FORMAT/DP {{path/to/input.vcf.gz}}`

- Add annotations from a BCF file without overwriting existing values:

`bcftools annotate {{[-a|--annotations]}} {{path/to/source.bcf}} {{[-c|--columns]}} ID,QUAL,+TAG {{path/to/input.bcf}}`

- Add annotations from a tab-delimited file:

`bcftools annotate {{[-a|--annotations]}} {{path/to/annotations.tsv.gz}} {{[-h|--header-lines]}} {{path/to/annotations.hdr}} {{[-c|--columns]}} CHROM,POS,REF,ALT,-,TAG {{path/to/input.vcf}}`

- Rename annotations according to a map file:

`bcftools annotate {{--rename-annots}} {{path/to/rename.txt}} {{path/to/input.vcf.gz}}`

- Remove all INFO fields and all FORMAT fields except GT and PL:

`bcftools annotate {{[-x|--remove]}} INFO,^FORMAT/GT,FORMAT/PL {{path/to/input.vcf}}`
