# pamlevels

> Apply a "levels" transformation to a Netpbm image.
> See also: `pnmnorm`, `pamrecolor`.
> More information: <https://netpbm.sourceforge.net/doc/pamlevels.html>.

- Brighten an image by setting a darker white point:

`pamlevels -from1 black -to1 black -from2 white:0.9 -to2 white {{path/to/input.ppm}} > {{path/to/output.ppm}}`

- Adjust the white point of an image:

`pamlevels -from1 black -to1 black -from2 rgbi:0.9/0.83/0.80 -to2 white {{path/to/input.ppm}} > {{path/to/output.ppm}}`

- Set a lighter black point:

`pamlevels -from1 white:0.06 -to1 black -from2 white -to2 white {{path/to/input.ppm}} > {{path/to/output.ppm}}`
