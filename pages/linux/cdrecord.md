# cdrecord

> Record data to CDs or DVDs.
> Some invocations of cdrecord can cause destructive actions, such as erasing all the data on a disc.
> More information: <https://manned.org/cdrecord>.

- List available optical drives:

`cdrecord -scanbus`

- Perform a test burn of an ISO image without writing to the disc:

`cdrecord -dummy dev={{/dev/cdrom}} {{file.iso}}`

- Burn an ISO image to a disc:

`cdrecord dev={{/dev/cdrom}} {{file.iso}}`

- Burn an ISO image to a disc, ejecting the disc once done (some recorders require this):

`cdrecord -eject dev={{/dev/cdrom}} {{file.iso}}`

- Burn an audio CD from WAV files:

`cdrecord dev={{/dev/cdrom}} -audio {{track1.wav track2.wav}}`

- Erase a rewritable disc:

`cdrecord -blank=fast dev={{/dev/cdrom}}`
