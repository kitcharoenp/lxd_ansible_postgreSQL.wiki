# Welcome to the LXD_Ansible_PostgreSQL wiki!
# What's LXD?
[LXD](https://linuxcontainers.org/lxd/introduction/) is a next generation system container manager. It offers a user experience similar to virtual machines but using Linux containers instead.

This configuration is used when your LXD containers need to exist on the same IP subnet as other devices on the local network. Furthermore, we want to be able to SSH into the Host and/or any of the Containers from within the local network. So, for this example

* Local Network: 10.10.10.0
* Broadcast: 255.255.255.0

Host and Container Addresses:
* – LXD Host (Server): 10.10.10.13
* – Container #1: 10.10.10.131

### Getting the packages
Read more this [link](https://linuxcontainers.org/lxd/getting-started-cli/)

#### Ubuntu 16.04 LTS
To install the LTS branch of LXD, run:
```
sudo apt install lxd lxd-client
sudo apt install bridge-utils
```
### Storage backends ZFS
[Stéphane Graber](https://insights.ubuntu.com/2016/03/16/lxd-2-0-installing-and-configuring-lxd-212/) is the technical lead for LXD at Canonical Ltd . His recommendation is **ZFS** as it supports all the features LXD needs to offer the fastest and most reliable container experience. This includes per-container disk quotas, immediate snapshot/restore, optimized migration (send/receive) and instant container creation from an image
To use ZFS with LXD, you first need ZFS on your system.
If using Ubuntu 16.04, simply install it with:
```
sudo apt install zfsutils-linux
```

### Creating and using container
Creating your first container **(pg1)** is as simple as:
```
lxc launch ubuntu:16.04 pg1
```

```
ubuntu@server03:~$ lxc launch ubuntu:16.04 pg1
error: cannot read config file: open /home/ubuntu/.config/lxc/config.yml: permission denied
```