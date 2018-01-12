### Recursive push for pushing entire directories
```
tar cf - /path/on/host | lxc exec container -- tar xvf - -C /path/on/target

tar cf - 2017-11-06_21-02-31/ | lxc exec sap1711 -- tar xvf - -C /opt/perconaXtraBackup/
```