### Recursive push for pushing entire directories
```
tar cf - /path/on/host | lxc exec container -- tar xvf - -C /path/on/target
```