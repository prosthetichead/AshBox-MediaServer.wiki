edit the fstab file
```
sudo nano /etc/fstab
```

add a line to mount the new drive to the next available disk number in this case its disk2.
always identify the drive using its id not its mapped path.
```
/dev/disk/by-id/ata-WDC_WD10EACS-00D6B0_WD-WCAU40826834-part1   /mnt/disk2      ext4    defaults        0       0
```

reboot the server using
```
sudo reboot
```
