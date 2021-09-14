You can automate snapshot creation of your ``ROOT`` dataset at each kernel upgrade with a kernel hook.
This lets you store the current kernel in the snapshot, then you can purge unused kernels in the current dataset

Benefits:
- DKMS won't build ZFS for all old installed kernels, only the fresh installed one: faster upgrades
- Your snapshots are lighter and only contains relevant data

Create a pre-install zfs snapshot kernel hook in ``/etc/kernel.d/pre-install/10-zfs`` with perms as ``755``.
```
#!/bin/sh
# Create snapshot
zfs snapshot -r zroot/ROOT@kernel_upgrade_"$(date +%Y-%m-%d_%H:%M:%S)"
# Prune all except 2 lasts
for i in $(zfs list -t snapshot | awk '/ROOT@kernel_upgrade/ {print $1}' | head -n -2)
do
    zfs destroy -r "$i"
done
```

Create a pre-install vkpurge kernel hook in ``/etc/kernel.d/pre-install/20-vkpurge`` with perms as ``755``.
```
#!/bin/sh
vkpurge rm all
```
