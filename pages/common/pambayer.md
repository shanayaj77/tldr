# pambayer

> Interpret a Bayer pattern from a digital camera sensor as a color image.
> See also: `cameratopam`.
> More information: <https://netpbm.sourceforge.net/doc/pambayer.html>.

- Convert a Bayer pattern image of the specified type to a color PAM image:

`pambayer -type={{1|2|3|4}} {{path/to/input.pam}} > {{path/to/output.pam}}`

- Convert without interpolating the missing color components, filling them with black instead:

`pambayer -type={{1|2|3|4}} -nointerpolate {{path/to/input.pam}} > {{path/to/output.pam}}`

- Convert a Bayer pattern image to PPM:

`pambayer -type={{1|2|3|4}} {{path/to/input.pam}} | pamtopnm > {{path/to/output.ppm}}`
