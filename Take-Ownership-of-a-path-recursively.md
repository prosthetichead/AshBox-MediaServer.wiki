
Recursively chown user and group and recursively chmod to 775/664

```
sudo chown -R ash:ash /path/to/dir
sudo chmod -R a=,a+rX,u+w,g+w /path/to/dir
```