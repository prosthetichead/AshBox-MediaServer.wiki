the /etc/fstab file for merge FS must include these options for qbittorrent to work with mergeFS
else all your torrents will error.



```
allow_other,use_ino,cache.files=partial,dropcacheonclose=true,category.create=mfs
```