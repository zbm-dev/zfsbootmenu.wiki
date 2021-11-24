**Credits:** Zach Dykstra for the [Debian Buster guide](https://github.com/zbm-dev/zfsbootmenu/wiki/Debian-Buster-installation-with-ESP-on-the-zpool-disk), this is adapted for modifications I used for Bullseye. Changes from the Buster guide are marked via "*[Changed: <whatever is different>]*" for project review. Feel free to update / merge / remove *[Changed:]* comments as desired as they're just for review/FYI to maintainers. 


# Preparations
Download [Debian Bullseye (11) Live image](https://www.debian.org/CD/live/), write it to USB and boot your system in EFI mode. Grab the most recent, Bullseye is at 11.1 as of this. 

Disable secure boot in UEFI settings. starting with debian buster, debian supports secure boot out of the box, but since zfs modules are not shiped with debian kernel, we compile and install theme from source (using zfs-dkms packages) so the modules wont have any signature and kernel refuses to load theme if secure boot is enabled, because kernel cant verify their signature.
You can sign the modules in installed system and enable secure boot later

*[Changed: note about pulling a new image ... trying to install root-on-ZFS with an 11.0 Live USB after 11.1 went live broke due to /lib/modules/5.10.0-8 vs 5.10.0-9]*

# Live media
* Become root

```bash
sudo -i
```
* Setup and repositories

*[Changed: source repo is not enabled on debian live images, so the best way to configure repositories is to rewrite the whole file]* 

```bash
tee <<EOF /etc/apt/sources.list
deb http://deb.debian.org/debian bullseye main contrib
deb-src http://deb.debian.org/debian bullseye main contrib
EOF
```

```bash
apt update
```

*[Changed: since we change the ssh configs in live system and it discards upon reboots, it isnt necessary to make a backup of original config file. we can change it directly with `sed`]*
* (Optional) Install SSH for initial setup

This is useful if you're doing setup without a desktop environment on the system. 

```bash
apt --yes install openssh-server
sed -i "s|#PermitRootLogin prohibit-password|PermitRootLogin yes|" /etc/ssh/sshd_config 
systemctl restart ssh
passwd # pick a root password so you can SSH in, won't allow root SSH later on but it's ok for now
```
*[Changed: I dont think we need to store this password for a long time because of below reason.]*

This is only a one time password and only resides in live system. It discards upon a reboot.

At this point you can SSH from another machine to copy/paste commands here. Log in as 'root' with the password set above

* Install required packages in live system.

```bash
apt install --yes debootstrap gdisk dkms linux-headers-$(uname -r)
```

* Install zfs in the live system.

*[Changed: in debian buster, zfs modules dont load automatically after installing `zfs-dkms` package and cause the installation of `zfsutils-linux` to fail, so the user has to first ony install `zfs-dkms` and its dependencies, load zfs modules and then install `zfsutils-linux`  but this is fixed in bullseye.]*

```bash
apt install --yes zfsutils-linux
```
Press `Ok` on license screen.

* Set a variable with the disk name

Always use the long `/dev/disk/by-id/*` aliases with ZFS. Using the `/dev/sd*` device nodes directly can cause sporadic import failures, especially on systems that have more than one pool and storage devices.
```bash
target_disk=/dev/disk/by-id/<YOUR_DISK>
```

* Set a variable with ZFS root dataset name

```bash 
ZFS_ROOT=debian
```

* Create partitions

**CAUTION:** This action will delete all data on your drive. You may want to change the commands to suite your needs. (swap, other partitions, preserve existing data, etc.)

```bash
sgdisk --zap-all $target_disk
sgdisk     -n1:1m:+512m   -t1:ef00 $target_disk
sgdisk     -n2:0:0        -t2:bf00 $target_disk
mkfs.fat -F32 ${target_disk}-part1
```

The first 512M partition is for EFI, the second one is for zfs pool.

* Store your pool passphrase in a key file 

```bash
echo '12345678' > /etc/zfs/zroot.key
chmod 000 /etc/zfs/zroot.key
```

* Create pool

```bash
zpool create -f \
      -o ashift=12 \
      -O encryption=aes-256-gcm \
      -O keylocation=file:///etc/zfs/zroot.key \
      -O keyformat=passphrase \
      -O acltype=posixacl \
      -O compression=lz4 \
      -O normalization=formD \
      -O relatime=on \
      -O xattr=sa \
      -o autotrim=on \
      -m none \
      -R /mnt/${ZFS_ROOT} \
      zroot ${target_disk}-part2
```

*[Changed: added a link to [Debian Buster root on zfs guide](https://openzfs.github.io/openzfs-docs/Getting%20Started/Debian/Debian%20Buster%20Root%20on%20ZFS.html) from official OpenZFS documents and reference related man pages]* 

***Notes:*** You can visit [here](https://openzfs.github.io/openzfs-docs/Getting%20Started/Debian/Debian%20Buster%20Root%20on%20ZFS.html#step-2-disk-formatting) (step 5) for a summery about some options used in `zpool` command. See zfs(8) zpool(8) zfsprops(8) zpoolprops(8) zfsconcepts(8) zpoolconcepts(8) man pages for more details.


* Create file systems

```bash
zfs create -o canmount=off -o mountpoint=none zroot/ROOT
zfs create -o canmount=noauto -o mountpoint=/ zroot/ROOT/debian
zfs mount zroot/ROOT/debian
zpool set bootfs=zroot/ROOT/debian zroot
zfs create -o canmount=on -o mountpoint=/home zroot/home
```

**NOTE:** It is important to set the property `canmount=noauto` on any filesystems with `mountpoint=/` (that is, on any additional boot environments you create).

*[Changed: recommend creating other datasets depending in user needs]*

* (Optional) create other datasets for `/var/log`, `/var/spool`, `/var/lib/libvirt` and others to preserve their state after a rollback on root filesystem. you can see [here](https://openzfs.github.io/openzfs-docs/Getting%20Started/Debian/Debian%20Buster%20Root%20on%20ZFS.html#step-3-system-installation) (step 3) to have an idea about this.

* Export, then re-import with a temporary mountpoint

*[Changed: an export will unmount all the datasets. if export fails due to `target busy`, `zfs unmount` fails to]*

```bash
zpool export zroot
zpool import -N -R /mnt/$ZFS_ROOT zroot
zfs load-key zroot
zfs mount zroot/ROOT/debian
zfs mount -a
```

* Mount EFI system partition

```bash
cd /mnt/$ZFS_ROOT
mkdir -p boot/efi
mount ${target_disk}-part1 boot/efi
```

* Install base Debian Bullseye

```bash
debootstrap bullseye /mnt/$ZFS_ROOT
```

*[Changed: its not necessary to copy hostid from live system to installed system, because installed system have one.]*

* Copy pool key and resolv.conf into the new install

```bash
cp /etc/resolv.conf /mnt/$ZFS_ROOT/etc/
mkdir /mnt/$ZFS_ROOT/etc/zfs
cp /etc/zfs/zroot.key /mnt/$ZFS_ROOT/etc/zfs/
```

* Set hostname

```bash
echo "YOURHOSTNAME" | tee /mnt/$ZFS_ROOT/etc/hostname
```

*[Changed: add "YOURHOSTNAME" to `/etc/hosts` otherwise `sudo` would complain that `unable to resolve "YOURHOSTNAME": Temporary failure in name resolution`

* Add "YOURHOSTNAME" to `/etc/hosts`

add "YOURHOSTNAME" to `/etc/hosts`, otherwise sudo would compline `unable to resolve "YOURHOSTNAME": Temporary failure in name resolution` every time you use sudo.

```bash
echo "127.0.1.1       "YOURHOSTNAME" | tee /etc/hosts
```

* Bind the virtual filesystems from live environment to installed system

```bash
for i in dev sys proc; do
      mount --rbind /$i /mnt/$ZFS_ROOT/$i
done

mount -t tmpfs tmpfs /mnt/$ZFS_ROOT/run
mkdir /mnt/$ZFS_ROOT/run/lock
```

* Chroot into installed system

```bash
chroot /mnt/$ZFS_ROOT /usr/bin/env DISK=$target_disk ZFS_ROOT=$ZFS_ROOT bash --login
```


# Your OS
## Basic configuration

*[Changed: I moved the `Set a root password for installed system` to `Basic Configuration` section]*

* Set a root password for installed system.

```bash
passwd
```

*[Changed: now, bullseye has backports so I enabled theme, added ZFS pinning to backports]*

* Configure apt

```bash
tee << EOF /etc/apt/sources.list
# see https://wiki.debian.org/SourcesList#sources.list_format for more details
deb http://deb.debian.org/debian bullseye main contrib
deb-src http://deb.debian.org/debian bullseye main contrib

deb http://deb.debian.org/debian-security/ bullseye-security main contrib
deb-src http://deb.debian.org/debian-security/ bullseye-security main contrib

deb http://deb.debian.org/debian bullseye-updates main contrib
deb-src http://deb.debian.org/debian bullseye-updates main contrib

# see https://wiki.debian.org/Backports or more details
deb http://deb.debian.org/debian bullseye-backports main contrib
deb-src http://deb.debian.org/debian bullseye-backports main contrib
EOF
```

**NOTE:** If you want to install proprietary packages like nvidia drivers or intel microcode you should enable non-free component as well (e.g. `deb http://deb.debian.org/debian buster main contrib non-free`).

* (Optional, but recommended) pin ZFS to backports version

*[Changed: pin `zfs-linux` source package to `bullseye-backports` instead of every binary package, this way all binary packages that built from `zfs-linux`, also get pinned to `bullseye-backports` and the pin is more cleaner]*

```bash
tee <<EOF /etc/apt/preferences.d/90zfs
Package: src:zfs-linux
Pin: release n=bullseye-backports
Pin-Priority: 990
EOF
```

**NOTE:** Remove/disable this pin when you want to upgrade to another major release of debian (e.g. 12 or sid) otherwise you may break your system.

* Update repositories cache and install `loacles` and `console-setup`

```bash
apt update
apt install --yes locales console-setup
```

* Configure `locales`, `tzdata`, `keyboard-configuration` and `console-setup`

*[Changed: I found a "`" at th end of this command which confuses bash ]*

```
dpkg-reconfigure locales tzdata keyboard-configuration console-setup
```
**Note:** Even if you dont need `en_US.UTF-8`, make sure its available since some programs need that.

* Install zfs in new OS

*[Changed: I moved the `kexec-tools` package to zfsbootmenu dependencies because zfsbootmenu need it and its more relative to have it there.
I also replaced `zfs-dracut` with `zfs-initramfs`, to use the debian default initramfs system. some problems appear when using dracut as initramfs system for debian. (e.g. root snapshots became unavailable in `/.zfs/snapshot`]*
```bash
apt install --yes linux-headers-amd64 linux-image-amd64 refind git zfs-initramfs
echo REMAKE_INITRD=yes | tee /etc/dkms/zfs.conf
```

During installation choose keyboard layout which will be used to enter passphrase, allow refind to install automatically.

*[Changed: recommend this because the base system doesnt come with lots of packages preinstalled ]*

* (Optional but recommended) Install other packages you may need/want. (e.g. bash-completion, man-db, less, file etc.)


The base system installed with `debootstrap` is very minimal and doest come with lots of utilities that most users frequently use.

```bash
apt install --yes bash-completion man-db less
```

**NOTE:** you may need to enable bash-completion in `/etc/bash.bashrc`. Its disabled by default in debian. you need to exit chroot and re-enter after enabling bash-completion in `/etc/bash.bashrc`. You can also activate the completions manually for the current shell without exiting the chroot.

```bash
source /usr/share/bash-completion/bash_completion
```

* Verify that passphrase is stored in `/etc/zfs/zroot.key` and that permissions are 000 (no read/write/exec at all)

```bash
echo; echo -n ZFS passphrase:; cat /etc/zfs/zroot.key; echo Permissions:; ls -aFl /etc/zfs/zroot.key; echo
```
* Set cachefile property for pool

```bash
zpool set cachefile=/etc/zfs/zpool.cache zroot
```

* Enable systemd zfs services

```bash
systemctl enable zfs.target
systemctl enable zfs-import-cache
systemctl enable zfs-mount
systemctl enable zfs-import.target
```

*[Changed: enable zfs list cache for `zfs-mount-generator` so systemd mounts filesystems in order.]*

* Fix filesystem mounting order

```bash
mkdir /etc/zfs/zfs-list.cache
touch /etc/zfs/zfs-list.cache/zroot
zed -F &
```

Check that `zed` updated the cache by making sure that the cache file is not empty.

```bash
cat /etc/zfs/zfs-list.cache/zroot
```
If its empty, execute a `zfs set` to force `zed` to update cache and check the cache file again

```bash
zfs set relatime=on zroot
```

If its still empty, stop zed (as below), start zed (as above) and try again.

```bash
fg
hold ctrl + c keys on keyboard.
```

* Remove `/mnt/$ZFS_ROOT` from paths in cache file

```bash
sed -Ei "s|/mnt/$ZFS_ROOT/?|/|" /etc/zfs/zfs-list.cache/zroot
```

* Verify that cache file is ok

```bash
cat /etc/zfs/zfs-list.cache/zroot
```

* (Optional) use a tmpfs for /tmp.

```bash
cp /usr/share/systemd/tmp.mount /etc/systemd/system/
systemctl enable tmp.mount
```
 you can also use a zfs dataset for this. (e.g. to have quota, compression and free memory from temporary files). If you used a zfs dataset for /tmp, dont enable above mount unit for systemd.

* Create fstab

*[Changed: since we use GPT as partition table, we can use `PARTUUID` in fstab. If the partition table is dos/mbr, we cant use `PARTUUID`]*

We are using GPT, so its possible to use `PARTUUID` in fstab. But in case of dos/mbr, we have to use something else.
```bash
ESP=$(mount | awk '/\/boot\/efi/ {print $1}' )
tee <<EOF /etc/fstab
PARTUUID=$(lsblk -n -o PARTUUID $ESP) /boot/efi vfat defaults 0 0
EOF
```

## ZFSBootMenu

* Set commandline

```bash
zfs set org.zfsbootmenu:commandline="spl_hostid=$( hostid ) ro quiet" zroot/ROOT
```

* Install ZFSBootMenu

Right now there is no pre-built package for debian so you need to install ZFSBootMenu from source

```bash
cd /usr/local/src
git clone 'https://github.com/zbm-dev/zfsbootmenu.git'
cd zfsbootmenu
make install
cd ~
```
*[Changed: ^ moved the source to /usr/local/src instead of root's ~]*


* Configure initramfs-tools

Becuase the encryption key is streod in `/etc/zfs` directory, it automaticallt loads into initrmfs.

**NOTE** Pool key will be stored in kernel initramfs in plain text, so don't move kernel initramfs out of encrypted zfs dataset and its highly recommended to set a restricting permission for initramfs.

* Set a umask for initramfs

*[Changed: another `EOF` is missing here]*

```bash
tee <<EOF /etc/initramfs-tools/conf.d/umask.conf
UMASK=0177
EOF
```


* Configure ZFSBootMenu

*[Changed: since we only need to change `ImageDir` from `/boot/efi/EFI/void` to `/boot/efi/EFI/debian` and `ManageImages` from `false` to `true` its possible to simply use `sed` and not rewrite the whole configuration file. the config file of dracut in newer versions of zfsbootmenu, omits `systemd`, `systemd-initrd` and `dracut-systemd` modules and there is no need to configure it agian.]*

```bash
sed -i "s|void|debian|" /etc/zfsbootmenu/config.yaml
sed -i "s|ManageImages: false|ManageImages: true|" /etc/zfsbootmenu/config.yaml
```

* Install zfsbootmenu dependencies

*[Changed: Since `perl YAML:PP` is available in bullseye repositories, we can install it directly from there. there is no need to run `cpan 'YAML::PP'` in bullseye. but this is not the case for buster, becuase `perl YAML::PP` is not available in buster repositories and we need to install from source. (.e.g using cpan)]*

```bash
apt install --yes libconfig-inifiles-perl libsort-versions-perl libboolean-perl libyaml-pp-perl fzf mbuffer kexec-tools 
```
Choose 'No' when asked if kexec-tools should handle reboots.

Since `dracut-core` has lots of recommended dependancies, its better to pass `--no-install-recommends` to apt when installing it to avoid installing extra packages.

```bash
apt install --yes --no-install-recommends dracut-core
```
**NOTE:** Dont install `dracut` package because it conflicts with `initramfs-tools` and puts your system in an unbootable state. tools needed by zfsbootmenu are available in `dracut-core` package.

If you want to use `dracut` for the main system initramfs  (not recommended becuase of different problems), you should install `zfs-dracut` instead of `zfs-initramfs`. there are extra configuration needed incase of using dracut for main system.

* Generate kernel initramfs

```bash
update-initramfs -c -k all
```

**NOTE:** If you installed `cryptsetup-initramfs` package and you receive errors like this, ignore theme, `cryptsetup` doesnt support zfs

```
cryptsetup: ERROR: Couldn't resolve device zroot/ROOT/debian
cryptsetup: WARNING: Couldn't determine root device
```

* Generate ZFSBootMenu

```bash
generate-zbm
```

* Create refind_linux.conf

*[Changed: replaced depricated `root=zfsbootmenu:POOL` kernel commandline with new `zbm.prefer`. `quiet` with `loglevel=0` doesnt have efect]*

```bash
tee << EOF /boot/efi/EFI/debian/refind_linux.conf
"Boot default"  "zbm.prefer=zroot spl_hostid=$( hostid ) zbm.timeout=0 ro loglevel=0"
"Boot to menu"  "zbm.prefer=zroot spl_hostid=$( hostid ) zbm.timeout=-1 ro loglevel=0"
EOF
```


*[Changed: added this section for user convenience]*
* (Optional) Install SSH server on installed system

First, set up a non-root user to login as. 

Edit 'myusername' to your user's name. 

Save the password in your password manager :)

```bash
adduser myusername # <- change 'myusername'
usermod -aG sudo myusername # <- change 'myusername' again
```

Now install the SSH server. You did this once (optionally) at the beginning but that was for the Live USB, this is for the host when we reboot. 

```bash
apt install --yes openssh-server
```

**NOTE:** when you reboot (not yet, soon), if you are using SSH to log in:

1. log in as the non-root user.
2. `sudo -i` to become root for the snapshots or add 'sudo' to the beginning of those commands. 

* Exit chroot and reboot

*[Changed: the `umount` command that unmounts everything mounted on `/mnt/$ZFS_ROOT`.]*

```bash
exit
cd /
umount -lfR /mnt/$ZFS_ROOT
zpool export -a
reboot
```

**NOTES** 

* When you reboot, you should see the graphical ZFSBootMenu setup (using dracut and rEFInd). 
* You can press [enter] on the main screen to immediately boot
    + After a short delay you will be asked for your ZFS passphrase set earlier, type it and the system should boot fully
    + (Optional, for familiarity) During boot screen you can press [tab] (instead of [enter]) and select `Boot to menu` to enter ZFSBootMenu. You can then hit [enter] on the only installed option to boot normally (as if you had hit [enter] on the main screen).
*[Changed: ^ added clarification text, moved to below the reboot command]*


*[Changed: added section below about initial snapshot with pointer on how to do a revert]*
## Snapshot your system

If everything booted properly, you can now snapshot your system so that you can revert back to this state if you make a mistake later. 

```bash
zfs snapshot zroot/ROOT/debian@`date +"%Y%m%d-%k%M"`
zfs snapshot zroot/home@`date +"%Y%m%d-%k%M"`
zfs list -t snapshot
```

If you want to test snapshot rollbacks:

* install 'curl' ... `apt --yes install curl`
* run curl to verify it's there ... `curl` ... should say 'curl: try 'curl --help' or 'curl --manual' for more information'
* rollback to the previous system ... `zfs rollback zroot/ROOT/debian@20211022-2139` (fix the date/time based on your listing from the prior code block)
* try to run curl again ... `curl` ... it **should** report '-bash: /usr/bin/curl: No such file or directory'

**Note:** 'curl' doesn't modify any services or kernel modules so it's safe to revert without a reboot after rollback. 

That's it. You've made a snapshot of the running system, installed something, and reverted it simply by rolling back the snapshot. As you learn more about ZFSBootMenu you will be able to do a rollback from the boot menu without booting. 