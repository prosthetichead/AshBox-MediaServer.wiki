# Map the Windows user to the local Linux user 
this is useful for Win10 users who log into their systems with a Microsoft account.   

* Create a file at /etc/samba/smbusers  
```
sudo nano /etc/samba/smbusers
```

* Map the local Linux user to the Windows user by adding the conversion to the file. For example:
```
ash = ash@outlook.com
john = "John Smith"
```

* add a reference to the map in /etc/samba/smb.conf in the [global] section:
```
username map = /etc/samba/smbusers
```

* Restart smbd   
```
sudo service smbd restart
```