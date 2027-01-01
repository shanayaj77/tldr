# pamhue

> Shift the hue of every pixel in a Netpbm image.
> See also: `pambrighten`.
> More information: <https://netpbm.sourceforge.net/doc/pamhue.html>.

- Shift the hue of each pixel 120 degrees clockwise:

`pamhue -huechange={{120}} {{path/to/image.ppm}} > {{path/to/output.ppm}}`

- Shift the hue of each pixel 120 degrees counterclockwise:

`pamhue -huechange={{-120}} {{path/to/image.ppm}} > {{path/to/output.ppm}}`

- Shift the hue by a fractional number of degrees:

`pamhue -huechange={{45.5}} {{path/to/image.ppm}} > {{path/to/output.ppm}}`
