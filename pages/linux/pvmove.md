# pvmove

> Move allocated physical extents from one physical volume to another.
> See also: `lvm`.
> More information: <https://manned.org/pvmove>.

- Move all allocated physical extents off a physical volume:

`sudo pvmove {{/dev/sdb1}}`

- Move all allocated physical extents from one physical volume to another:

`sudo pvmove {{/dev/sdb1}} {{/dev/sdc1}}`

- Move only the physical extents belonging to a specific logical volume:

`sudo pvmove {{[-n|--name]}} {{lvol1}} {{/dev/sdb1}} {{/dev/sdc1}}`

- Move a range of physical extents off a physical volume:

`sudo pvmove {{/dev/sdb1}}:{{1000-1999}}`

- Abort a move in progress:

`sudo pvmove --abort`
