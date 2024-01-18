to list all drives by dev/   (do not use this to mount only to help workout the ID)
```
lsblk -p | grep "disk\|part"
```

List all drives by ID in a system with 
```
ls /dev/disk/by-id
```

display information about the drive id using (replace the drive ID with one in your list)
```
ls -la /dev/disk/by-id/ata-HGST_HDN728080ALE604_R6GPPDTY
```

the output will look something like this
```
lrwxrwxrwx 1 root root 9 Oct 13 23:34 /dev/disk/by-id/ata-WDC_WD10EACS-00D6B0_WD-WCAU40826834 -> ../../sdc
```
from this we can see that `/dev/sdc` is mapped to this physical drive.


Never use /dev/sdX as a long term solution for drive identification as these identifiers can and do change without warning due to other hardware changes, kernel upgrades, etc. The /dev/disk/by-id identifier is tied to that specific piece of hardware by drive model and serial number and will therefore never change. 
