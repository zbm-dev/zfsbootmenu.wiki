# WIP

This guide is still Work In Progress.

# Introduction

This guide explains how to setup a Debian Bullseye installation with a separate ESP and Swap partition, using LUKS Encryption on top of ZFS, systemd-boot as the EFI boot manager, and able to use system hibernation.

ZFSBootMenu uses a 2-stage kernel image boot process. The first kernel image contains ZFSBootMenu itself and is used to import the ZFS pools and determine which kernel image to load from the imported ZFS pools. Than the second kernel image is loaded and the actual system is booted.

Both kernel images have to know how to unlock a LUKS container, but since the second kernel image is residing inside the encrypted LUKS container, we can automate the unlocking of the second kernel image. This way we have to insert the unlock passphrase only once during the boot process.

**DISCLAIMER:** Hibernating a system while using ZFS is frowned upon, even if it is *should* be [safe](https://github.com/openzfs/zfs/issues/260#issuecomment-982124508) when the swap partition does not reside in a ZFS volume. Importing a ZFS pool that has been suspended by a different system is the leading cause for pool corruptions and should be avoided. ZFSBootMenu needs to import ZFS pools in order to inspect and get the second kernel image, but it does import ZFS pools as read-only, which ***[should](https://github.com/openzfs/zfs/issues/12842#issuecomment-1339463384)*** prevent corruption. 

**NOTE:** While you can make ZFSBootMenu work with Secure Boot by signing the used kernel modules, Secure Boot does not *yet* work with hibernation.
Until [support](https://lkml.org/lkml/2022/5/4/2065) is added you have to disable Secure Boot.

**NOTE:** Although this guide *tries* to be complete and hint on caveats and pitfalls, it is to be used as reference. Hence blindly copying and pasting the provided commands without understanding what the commands do is highly discouraged.

# Preparation

Due to the fact that ZFS is not mainlined into the Linux kernel, the only practical way of installing Debian on a root ZFS pool is by using a second Linux system to bootstrap the new system installation.  
For this purpose we will use a [Debian Live image](https://www.debian.org/CD/live/).

All following sections under the `LIVE SYSTEM` section are done in the live system itself, while the sections under `TARGET SYSTEM` are done inside the chrooted system.

After writing the Debian Live Image to an appropriate media and booting from it, we need to first install all necessary packages on the live system itself.  

Add the `contrib` component to the apt source list
```
root@debian:~# echo "deb http://ftp.debian.org/debian bullseye main contrib" > /etc/apt/sources.list
```
Install required packages
```
root@debian:~# apt update
root@debian:~# apt install --yes debootstrap gdisk dpkg-dev linux-headers-$(uname -r) crypttools
root@debian:~# apt install --yes zfs-dkms
root@debian:~# modprobe zfs
```

# LIVE SYSTEM

## Disk Formatting

The disk will be formatted into 3 partitions.  
* 1st partition is 512 MB of FAT32 space that will hold the contents of `/boot/efi` (otherwise known as the EFI (Extensible Firmware Interface) System Partition or ESP).  
* 2nd partition will contain the ZFS pool and use the rest of the space not used by the other partitions.  
* 3rd partition will be the swap partition, necessary for the hibernation (amongst other things). For this guide I have chosen a swap partition size of 8GB. Change the size to suit your system (see [Appendix](#Swap-Size-Recommendation))

```
root@debian:~# sgdisk --zap-all /dev/disk/by-id/<DISK-ID>
root@debian:~# sgdisk   -n1:1M:+512M    -t1:EF00 -c 1:"EFI_Partition" /dev/disk/by-id/<DISK-ID>
root@debian:~# sgdisk   -n3:-8G:0       -t3:8200 -c 3:"SWAP_Partition" /dev/disk/by-id/<DISK-ID>
root@debian:~# sgdisk   -n2:0:0         -t2:8309 -c 2:"ROOT_Partition" /dev/disk/by-id/<DISK-ID>
```

## LUKS Setup

The 2nd and 3rd partitions of the previous step will be LUKS encrypted.

```
root@debian:~# cryptsetup luksFormat -c aes-xts-plain64 -s 512 -h sha256 /dev/disk/by-id/<DISK-ID>-part2
root@debian:~# cryptsetup luksFormat -c aes-xts-plain64 -s 512 -h sha256 /dev/disk/by-id/<DISK-ID>-part3
root@debian:~# cryptsetup luksOpen /dev/disk/by-id/<DISK-ID>-part2 crypt_root
root@debian:~# cryptsetup luksOpen /dev/disk/by-id/<DISK-ID>-part3 crypt_swap
```

**TIP:** Use a simple password like `1234` for the setup phase, and change it later using the `cryptsetup luksChangeKey` command

## ZFS Pool

Now it is time to finally create the ZFS pool itself.  
**NOTE:** You can use a finer dataset layout than the one used here to increase the user data separation. See [Appendix](#Dataset-Layout)  
**NOTE:** It is important to manually mount the root dataset (because of the `canmount=noauto` property) before the other datasets.

```
root@debian:~# zpool create -o ashift=12 -o autotrim=on -O acltype=posixacl -O xattr=sa -O dnodesize=auto -O compression=lz4 -O normalization=formD -O relatime=on -O canmount=off -O mountpoint=/ -R /mnt rpool /dev/mapper/crypt_root
root@debian:~# zfs create -o canmount=off -o mountpoint=none rpool/system
root@debian:~# zfs create -o canmount=noauto -o mountpoint=/ rpool/system/debian-11
root@debian:~# zfs mount rpool/system/debian-11
root@debian:~# zpool set bootfs=rpool/system/debian-11 rpool
root@debian:~# zfs create                       rpool/home
root@debian:~# zfs create -o mountpoint=/root   rpool/home/root
```

## Install minimal System on Target
```
root@debian:~# debootstrap bullseye /mnt
```

## Prepare Target System

Configure the hostname
```
root@debian:~# echo <HOSTNAME> > /mnt/etc/hostname
root@debian:~# nano /mnt/etc/hosts
Add a line:
127.0.1.1       <HOSTNAME>
or if the system has a real name in DNS:
127.0.1.1       <FQDN_HOSTNAME>
```
Configure Package Sources
```
root@debian:~# nano /mnt/etc/apt/sources.list
deb http://deb.debian.org/debian bullseye main contrib
deb-src http://deb.debian.org/debian bullseye main contrib
```

## CHROOT into Target System

```
root@debian:~# mkdir -p /mnt/run
root@debian:~# mount -t tmpfs tmpfs /mnt/run
root@debian:~# mkdir /mnt/run/lock
root@debian:~# mount --make-private --rbind /dev  /mnt/dev
root@debian:~# mount --make-private --rbind /proc /mnt/proc
root@debian:~# mount --make-private --rbind /sys  /mnt/sys
root@debian:~# chroot /mnt /bin/bash --login
```

# TARGET SYSTEM

## Configure Basic System Environment

```
root@debian:/# apt update
root@debian:/# apt install --yes locales console-setup
root@debian:/# dpkg-reconfigure locales tzdata keyboard-configuration console-setup
root@debian:/# apt full-upgrade
```
## Install required packages

```
root@debian:/# apt install --yes dpkg-dev linux-headers-generic linux-image-generic
root@debian:/# apt install --yes zfs-dkms zfs-initramfs zfs-zed zfsutils-linux
root@debian:/# apt install --yes cryptsetup cryptsetup-initramfs
root@debian:/# apt install --yes dosfstools git systemd-boot
```

## Configure LUKS Keyfile Unlocking

Generate a keyfile to use for LUKS unlocking.  
**NOTE:** This guide places the keyfile in the root directory `/luks.key`, but you are free to choose another location (Change subsequent commands accordingly).
```
root@debian:/# openssl genrsa -out /luks.key 4096
root@debian:/# chmod 400 /luks.key
```

Add keyfile to the LUKS containers
```
root@debian:/# cryptsetup luksAddKey /dev/disk/by-id/nvme-CT1000P2SSD8_2132E5C0A151-part2 /luks.key
root@debian:/# cryptsetup luksAddKey /dev/disk/by-id/nvme-CT1000P2SSD8_2132E5C0A151-part3 /luks.key
```

Configure `initramfs-tools` to add the keyfile into the initramfs file.  
**NOTE:** Since the second kernel image (the one `intramfs-tools` builds) resides inside the encrypted LUKS container, this is safe.
```
root@debian:/# nano /etc/cryptsetup-initramfs/conf-hook
KEYFILE_PATTERN=*
root@debian:/# nano /etc/initramfs-tools/initramfs.conf
UMASK=0077
```

Configure initramfs to use the keyfile to automatically unlock the LUKS containers.
```
root@debian:/# echo crypt_swap UUID=$(blkid -s UUID -o value /dev/disk/by-id/<DISK-ID>-part3) /luks.key luks,discard,initramfs > /etc/crypttab
root@debian:/# echo crypt_root UUID=$(blkid -s UUID -o value /dev/disk/by-id/<DISK-ID>-part2) /luks.key luks,discard,initramfs >> /etc/crypttab
```

## Prepare ESP (EFI_PARTITION)
Add fstab entry for `boot/efi`
```
root@debian:/# echo PARTUUID=$(blkid -s PARTUUID -o value /dev/disk/by-id/<DISK-ID>-part1) /boot/efi vfat defaults 0 1 > /etc/fstab
```

Format and mount `/boot/efi`
```
root@debian:/# mkfs -t vfat -F 32 -s 1 -n EFI /dev/disk/by-id/<DISK-ID>-part1
root@debian:/# mkdir /boot/efi
root@debian:/# mount /boot/efi
```

## Install ZFSBootMenu

**NOTE:** When using git repositories as sources it is recommended to not use the master branch, but instead to checkout a stable release tag. As of writing this guide the most stable release is `v2.0.0`. Change the `git checkout` command below accordingly.

**NOTE:** Choose 'No' when asked if `kexec-tools` should handle reboots.

```
root@debian:/# mkdir -p /usr/local/src
root@debian:/# cd /usr/local/src
root@debian:/# git clone 'https://github.com/zbm-dev/zfsbootmenu.git'
root@debian:/# cd zfsbootmenu
root@debian:/# git checkout v2.0.0
root@debian:/# make core dracut
root@debian:/# apt install --yes libconfig-inifiles-perl libsort-versions-perl libboolean-perl libyaml-pp-perl
root@debian:/# apt install --yes fzf mbuffer kexec-tools dracut-core
```
## Configure ZFSBootMenu

**NOTE:** Setting `Versions` to `0` overwrites the current `vmlinuz-bootmenu` and `initramfs-bootmenu.img` files, before backing them up by renaming them `vmlinuz-bootmenu-backup` and `initramfs-bootmenu-backup.img` respectively. We use this behavior to link the EFI Boot Manager to this 2 fixed image versions.  
**NOTE:** See [Appendix](#ZFSBootMenu-UEFI-Bundle) for information regarding UEFI bundles.


```
root@debian:/# nano /etc/zfsbootmenu/config.yaml
[...]
Global:
  ManageImages: true
[...]
Components:
  ImageDir: /boot/efi/EFI/zbm
  Versions: 0
  Enabled: true
```

Explicitly require extra dracut modules  
**NOTE:** The `crypt` module *should* be already added by default, but better to explicitly require it.  
**NOTE:** `bash` is required by ZFSBootMenu, but the current release does not explicitly demand it (which may lead to errors when executing ZFSBootMenu on boot), so we add it manually.
```
root@debian:/# nano /etc/zfsbootmenu/dracut.conf.d/zfsbootmenu.conf
add_dracutmodules+=" zfsbootmenu bash crypt "
```

## Install systemd-boot

**NOTE:** `bootctl` will automatically create and add an Entry in the motherboard UEFI firmware for the systemd-boot Boot Manager.
```
root@debian:/# bootctl install --path=/boot/efi
```

Enable auto update  
**NOTE:** This service will automatically update the Bootloader when systemd-boot is updated
```
root@debian:/# systemctl enable systemd-boot-update.service
```

Disable post-update and post-install scripts  
**IMPORTANT:** This step is really important, because if omitted it compromises the security of the encryption. See [Appendix](#systemd-boot-Post-Scripts)
```
root@debian:/# chmod -x /etc/initramfs/post-update.d/systemd-boot
root@debian:/# chmod -x /etc/kernel/postinst.d/zz-systemd-boot
```

## Configure systemd-boot

**NOTE:** In addition to the entries defined under the `/boot/efi/loader/entries/` directory, systemd-boot will also add an entry to boot into the UEFI motherboard firmware (when supported).

```
root@debian:/# nano /boot/efi/loader/loader.conf
default zbm.conf
timeout 1
editor false
auto-entries false
```

Add first Bootloader entry
```
root@debian:/# nano /boot/efi/loader/entries/zbm.conf
title       ZFSBOOTMENU
linux       EFI/zbm/vmlinuz-bootmenu
initrd      EFI/zbm/initramfs-bootmenu.img
options     ro quiet loglevel=4 rd.luks rd.luks.uuid=<LUKS-UUID> zdm.prefer=rpool!! zbm.timeout=3 quiet
sort-key    0
```

Add second fallback Bootloader entry. This uses the backup files and allows to boot a working ZFSBootMenu image if `generate-zbm` creates an un-bootable image.
```
root@debian:/# nano /boot/efi/loader/entries/zbm-fallback.conf
title       ZFSBOOTMENU
linux       EFI/zbm/vmlinuz-bootmenu-backup
initrd      EFI/zbm/initramfs-bootmenu-backup.img
options     ro quiet loglevel=4 rd.luks rd.luks.uuid=<LUKS-UUID> zdm.prefer=rpool!! zbm.timeout=3 quiet
sort-key    1
```

**NOTE:** This guide uses a 1 second timeout on the systemd-boot Bootloader and a 3 second timeout for the ZFSBootMenu. Change accordingly.  
**NOTE:** Replace `<LUKS-UUID>` with the UUID of crypt_root (look at the previously generated `/etc/crypttab` for reference)

## Configure Kernel Commandline

**NOTE:** I personally want to see what happens during boot, and not stare at a static logo, so I always remove the `quiet` kernel parameter. Change according to your liking.
```
root@debian:/# zfs set org.zfsbootmenu:commandline="loglevel=4" rpool
```

## Configure Users

Set root password
```
root@debian:/# passwd
```

Add non-root user
```
root@WOLF-MOBILE:~# adduser <USER>
root@WOLF-MOBILE:~# usermod -a -G audio,cdrom,dip,floppy,netdev,plugdev,sudo,video <USER>
```

## Configure Swap

```
root@WOLF-MOBILE:~# mkswap -f /dev/mapper/crypt_swap
root@WOLF-MOBILE:~# echo /dev/mapper/crypt_swap none swap defaults 0 0 >> /etc/fstab
root@WOLF-MOBILE:~# swapon -av
```

## [OPTIONAL] Configure TMPFS
```
root@debian:/# cp /usr/share/systemd/tmp.mount /etc/systemd/system/
root@debian:/# systemctl enable tmp.mount
```

## [OPTIONAL] Configure Ethernet


```
root@debian:/# nano /etc/network/interfaces.d/eno1
auto <INTERFACE>
iface <INTERFACE> inet dhcp
```

**TIP:** Use `ip addr` to look up the interface name  
**NOTE:** If you use a Network Manager later (for example if you install a Desktop Environment), it may be required to later delete this file, as it may conflict. This may also add a delay during boot, if you later switch to wlan, as boot will halt trying to establish Ethernet connection before proceeding.

## [OPTIONAL] PURGE unattended-upgrades
`unattended-upgrades` is the response to automate updates for the common user (who does not update on his own when not explicitly required) and try to rise the average level of security.  
But `unattended-upgrades` has caused me personally more grief and pain then it has ever helped me. Automated updating has never worked flawlessly (not depending if Windows or Linux). For this reason one of the first things I always do on my systems is to disable automatic updating.

```
root@debian:/# apt purge --yes unattended-upgrades
```

But wait, there is more. It may happen that some other package pulls this as recommendation and installs the package again, causing you more grief and pain (happened to me). So let us make sure we "delete" the package from existence.
```
root@debian:/# nano /etc/apt/preferences.d/unattended-upgrades.pref
Package: unattended-upgrades
Pin: release *
Pin-Priority: -1
```

## [OPTIONAL] Disable Log Compression
Since ZFS already does block compression, additional compression only burns through CPU cycles

```
root@WOLF-MOBILE:~# for file in /etc/logrotate.d/* ; do
if grep -Eq "(^|[^#y])compress" "$file" ; then
    sed -i -r "s/(^|[^#y])(compress)/\1#\2/" "$file"
fi
done
```

## Update/Generate images
```
root@debian:/# update-initramfs -u -k all
root@debian:/# generate-zbm
```

## [OPTIONAL] Create Initial Snapshot
```
root@debian:/# zfs snapshot -r rpool@initial
```

## Exit CHROOT
```
exit
```

# LIVE SYSTEM

## Cleanup
```
root@debian:~# mount | grep -v zfs | tac | awk '/\/mnt/ {print $3}' | xargs -i{} umount -lf {}
root@debian:~# zfs unmount -a
root@debian:~# zfs unmount rpool/system/debian-11
root@debian:~# rm -rf /mnt
root@debian:~# zpool export rpool
```

## DONE
You can now reboot into the target system, and continue from there.  

On boot the ZFSBootMenu intramfs image will ask you to unlock the `crypt_root` LUKS container, after which all unlocking should happen automatically.

If you want to install a Desktop Environment use
```
root@debian:~# tasksel --new-install
```

# Appendix

## Swap Size Recommendation

The default Linux kernel suspend code frees up memory until 50% is available, and then generates the hibernation image in this space, before copying it to the swap partition. (See [Section XI. Snapshotting memory and restoring its state](https://lwn.net/Articles/243404/))

Going by this a swap partition at least 50% of the available RAM is needed to support hibernation.

## Hibernation Failing

As explained [here](https://lwn.net/Articles/243404/), during hibernation the Linux kernel frees memory until 50% of the RAM is free.  
ZFS [changed](https://github.com/openzfs/zfs/issues/12810#issuecomment-983136089) the default behavior when releasing ARC pages, and does not release all held pages at once, but only a portion per request. That means that when the kernel `drop_caches` command, ARC is only releasing a portion of it's help pages, and since the default ARC size is 50% of the available RAM, there is a **HIGH** probability that the hibernation request will fail with kernel complaining that it has not enough space to hibernate.
```
PM: hibernation: Image allocation is X pages short
```
End result is that consecutive hibernation calls will eventually lead to a successful hibernation, because on each hibernation request ARC is releasing a part of it's held memory until the 50% mark is reached.

In order to get the old behavior back and release the entire ARC on `drop_caches`, add following to `/etc/modprobe.d/zfs.conf`:
```
options zfs zfs_arc_shrinker_limit=0
```

**TIP:** I would also suggest to lower the default maximum size of the ZFS ARC, as everyday non-production laptop workload is not really benefiting from it. I personally set my systems to 1GB minimum and 4Gb maximum.

## Dataset Layout

The idea behind the dataset layout is to separate the user data on a dataset level, allowing system administrators to snapshot and rollback only relevant datasets.

The "official" [guide](https://openzfs.github.io/openzfs-docs/Getting%20Started/Debian/Debian%20Bullseye%20Root%20on%20ZFS.html) uses a much finer dataset layout in order to have the ultimate user data separation, but IMO this creates more trouble and confusion than it tries to prevent.  
Splitting the filesystem into multiple datasets drives the complexity up and drops usability down. While good for administrators with automated snapshot/backup/restore scripts, for the average user this adds unnecessary complexity.  

This guide opted for the minimum separation of the user home directories.
```
NAME                      MOUNTPOINT
rpool                     -
rpool/home                /home
rpool/home/root           /root
rpool/system              -
rpool/system/debian-11    /
```

## ZFSBootMenu UEFI Bundle

While ZFSBootMenu supports generating the kernel image as a UEFI bundle, and systemd-boot also supports directly loading UEFI executables, I had problems trying to get it to run with UEFI bundle.  
The UEFI bundle incorporates the Kernel Command Line, but in my case on boot garbage was added to the end of the Kernel Command Line, which lead to undefined and erratic behavior (amongst other things Hibernation only worked sporadically).

## systemd-boot Post Scripts

systemd-boot took the liberty to assist you in your endeavors of using systemd-boot, and copies the newly generated kernel images from `/boot` to `/boot/efi` in order for them to reside inside the ESP.
That is a **HUGE NO-NO** in our case, since the kernel image contains the luks keyfile and `/boot/efi` is not encrypted (whereas `/boot` is).  
We want only the images generated by ZFSBootMenu to be in the unencrypted ESP.

Disabling the post-install and post-update scripts prevents this copying from occurring.

Because you may have executed a `update-initramfs` (or installed a new kernel release) before disabling these scripts, I would suggest to recheck the `/boot/efi` directory and manually remove all images not generated by ZFSBootMenu (Defaults to `/boot/efi/EFI/zbm/`)