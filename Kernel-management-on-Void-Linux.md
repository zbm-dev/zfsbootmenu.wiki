Void Linux provies a hook mechanism that can run commands before or after
kernel packages are installed or upgraded. This can be exploited to
automatically take ZFS snapshots and then prune old kernels before upgrade.
ZFSBootMenu provides some fault tolerance against unexpected upgrade issues,
allowing snapshots with old, known-good kernels to be converted into live boot
environments only when necessary. Any ZFS user on Void knows the pain of
upgrading the `zfs` package when a large number of unused kernels remain
installed!

To automatically prune old kernels and keep a rolling history of two
pre-upgrade snapshots, create a `pre-install` kernel hook as, *e.g.*,
`/etc/kernel.d/pre-install/10-kernel-clean`:
```sh
#!/bin/sh

# Find the name of the current boot environment
BOOTENV="$(awk '$2 == "/" && $3 == "zfs" {print $1}' /proc/mounts)"
[ -n "${BOOTENV}" ] || exit

# Create a snapshot of the current state, differntiated by time
zfs snapshot "${BOOTENV}@kernel_upgrade_$(date +%Y-%m-%d_%H:%M:%S)" || exit

# Prune all except 2 last kernel_upgrade snapshots
zfs list -t snapshot -s creation -o name -H "${BOOTENV}" | \
	grep @kernel_upgrade_ | head -n -2 | \
	while read -r snapname; do
		zfs destroy "${snapname}"
	done

# Prune the old kernels
vkpurge rm all
```
Replace the value of `${BOOTENV}` with the name of your root filesystem and
make sure the script is executable (`chmod a+x /etc/kernel.d/pre-install/10-kernel-clean`);
subsequent upgrades will keep snapshots of a known-good state while also
decluttering your list of installed kernels.
