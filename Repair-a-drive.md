To see your disks use `lsblk`

If you can see your drive thats good, run `sudo fdisk -l` to see if the system can use it.


Run this command to attempt to repair bad superblocks on the drive.

`fsck /dev/sda1` (replace /dev/sda1 with the drive you want to fix).

When it asks to repair blocks select yes by pressing 'y'

Allow fsck to repair all bad blocks.