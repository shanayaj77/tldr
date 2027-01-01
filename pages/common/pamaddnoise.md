# pamaddnoise

> Add noise to a Netpbm image.
> More information: <https://netpbm.sourceforge.net/doc/pamaddnoise.html>.

- Add the default Gaussian noise to an image:

`pamaddnoise {{path/to/image.pam}} > {{path/to/output.pam}}`

- Add impulse ("salt and pepper") noise to an image:

`pamaddnoise -type {{impulse}} {{path/to/image.pam}} > {{path/to/output.pam}}`

- Add Gaussian noise with a specific random seed, for repeatable results:

`pamaddnoise -seed {{42}} {{path/to/image.pam}} > {{path/to/output.pam}}`
