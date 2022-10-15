Use gdisk to create a new partition and filesystem. Run `sudo gdisk /dev/sdX` (replacing sdX with your drive)

Once gdisk is loaded use the following sequence to create one large partition spanning the entire drive
* `o` - creates a new EMPTY GPT partition table
  - Proceed? (Y/N) - Y
* `n` - creates a new partition
  - Partition number (1-128, default 1): `1`
  - First sector (34-15628053134, default = 2048) or {+-}size{KMGTP}: `leave blank`
  - Last sector (2048-15628053134, default = 15628053134) or {+-}size{KMGTP}: `leave blank`
  - Hex code or GUID (L to show codes, Enter = 8300): `8300`
* `p` - (optional) validate 1 large partition to be created
* `w` - writes the changes made

Now create a filesystem on that newly created partition
```
sudo mkfs.ext4 /dev/sdX1
```

new drive is now formatted and ready to store data.