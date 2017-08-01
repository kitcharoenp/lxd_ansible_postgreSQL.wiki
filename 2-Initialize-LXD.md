# Initial configuration
Before you can create containers, you need to tell LXD a little bit about your storage and network needs.
This is all done with:
```
sudo lxd init
Name of the storage backend to use (dir or zfs) [default=dir]:
Would you like LXD to be available over the network (yes/no) [default=no]? yes
```