# pamgauss

> Create a two-dimensional Gaussian function as a PAM image.
> More information: <https://netpbm.sourceforge.net/doc/pamgauss.html>.

- Create a Gaussian image of the specified size and standard deviation:

`pamgauss {{width}} {{height}} -sigma={{number}} > {{path/to/output.pam}}`

- Create a Gaussian image using the whole dynamic range of the output:

`pamgauss {{width}} {{height}} -sigma={{number}} -maximize > {{path/to/output.pam}}`

- Create a grayscale Gaussian convolution kernel for use with `pnmconvol`:

`pamgauss {{7}} {{7}} -sigma={{0.5}} -maximize -tupletype={{GRAYSCALE}} | pamtopnm > {{path/to/kernel.pgm}}`
