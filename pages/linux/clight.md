# clight

> Automatically adjust screen brightness and temperature based on ambient light.
> See also: `redshift`.
> More information: <https://github.com/FedeDP/Clight>.

- Start the daemon:

`clight`

- Start the daemon with a specific webcam or ambient light sensor device:

`clight --device {{video0}}`

- Start the daemon with custom day and night screen temperatures:

`clight --day-temp {{6500}} --night-temp {{3500}}`

- Start the daemon with a custom location for sunrise and sunset times:

`clight --lat {{45.4642}} --lon {{9.19}}`

- Start the daemon without gamma correction and screen dimming:

`clight --no-gamma --no-dimmer`

- Run the calibration wizard to tune the sensor curve:

`clight --wizard`

- Display the version:

`clight --version`
