**Credits:** Zach Dykstra for the [Debian Buster guide](https://github.com/zbm-dev/zfsbootmenu/wiki/Debian-Buster-installation-with-ESP-on-the-zpool-disk), this is adapted for modifications I used for Bullseye. Changes from the Buster guide are marked via "*[Changed: <whatever is different>]*" for project review. Feel free to update / merge / remove *[Changed:]* comments as desired as they're just for review/FYI to maintainers. 


# Preparations
Download [Debian Bullseye (11) Live image](https://www.debian.org/CD/live/), write it to USB and boot your system in EFI mode. Grab the most recent, Bullseye is at 11.1 as of this. 

*[Changed: note about pulling a new image ... trying to install root-on-ZFS with an 11.0 Live USB after 11.1 went live broke due to /lib/modules/5.10.0-8 vs 5.10.0-9]*

# Live media
* Become root

```bash
sudo -i
```
* Update apt 

*[Changed: backports not required for Bullseye, removed relevant backport switches from later commands as well]*

```bash
apt update
```

*[Changed: added following section for user convenience]*
* (Optional) Install SSH for initial setup

This is useful if you're doing setup without a desktop environment on the system. 

```bash
apt -y install openssh-server
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.default && 
    cat /etc/ssh/sshd_config.default | 
    sed "s/#PermitRootLogin prohibit-password/PermitRootLogin yes/" > /etc/ssh/sshd_config
systemctl restart ssh
passwd # pick a root password so you can SSH in, won't allow root SSH later on but it's ok for now
```

***Save your root password in your password manager of choice.***

At this point you can SSH from another machine to copy/paste commands here. Log in as 'root' with the password set above

* Install basic packages

```bash
apt install --yes debootstrap gdisk dkms dpkg-dev linux-headers-$(uname -r)
```

* Install zfs modules in the live system

Press `Ok` on license screen
```bash
apt install --yes --no-install-recommends zfs-dkms
modprobe zfs
apt install --yes zfsutils-linux
```

* Set a variable with the disk name

Always use the long `/dev/disk/by-id/*` aliases with ZFS. Using the `/dev/sd*` device nodes directly can cause sporadic import failures, especially on systems that have more than one storage pool.
```bash
target_disk=/dev/disk/by-id/<YOUR_DISK>
```

* Set a variable with ZFS root dataset name

```bash 
ZFS_ROOT=debian
```

* Create partitions

**CAUTION** This action will delete all data on your drive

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

to get more info about parameters use `man zfs`

* Create file systems

```bash
zfs create -o canmount=off -o mountpoint=none zroot/ROOT
zfs create -o canmount=noauto -o mountpoint=/ zroot/ROOT/debian
zfs mount zroot/ROOT/debian
zpool set bootfs=zroot/ROOT/debian zroot
zfs create -o canmount=on -o mountpoint=/home zroot/home
```

**NOTE:** It is important to set the property `canmount=noauto` on any file systems with `mountpoint=/` (that is, on any additional boot environments you create).

* Export, then re-import with a temporary mountpoint

```bash
zfs unmount -a
zpool export zroot
zpool import -N -R /mnt/$ZFS_ROOT zroot
zfs load-key zroot
zfs mount zroot/ROOT/debian
zfs mount -a
```

* Mount EFI partition

```bash
cd /mnt/$ZFS_ROOT
mkdir -p boot/efi
mount ${target_disk}-part1 boot/efi
```

* Install base Debian Bullseye system

```bash
debootstrap bullseye /mnt/$ZFS_ROOT
```

* Copy hostid, pool key and resolv.conf into the new install

```bash
cp /etc/hostid /mnt/$ZFS_ROOT/etc
cp /etc/resolv.conf /mnt/$ZFS_ROOT/etc/
mkdir /mnt/$ZFS_ROOT/etc/zfs
cp /etc/zfs/zroot.key /mnt/$ZFS_ROOT/etc/zfs/
```

* Set hostname

```bash
echo "<YOURHOSTNAME>" > /mnt/$ZFS_ROOT/etc/hostname
```

* Chroot into installed Debian

```bash
mount --rbind /dev  /mnt/$ZFS_ROOT/dev
mount --rbind /proc /mnt/$ZFS_ROOT/proc
mount --rbind /sys  /mnt/$ZFS_ROOT/sys
chroot /mnt/$ZFS_ROOT /usr/bin/env DISK=$target_disk bash --login
ln -s /proc/self/mounts /etc/mtab
```

* Set a root password

*[Changed: prompt failed to load on me a couple of times when 'passwd' was in the previous block, broke it out to force it and avoid user confusion]*

```bash
passwd
```

# Your OS
## Basic configuration

* Configure apt sources.list

*[Changed: commented out backports (don't exist for Bullseye at time of writing and unneeded now), updated format to [Debian wiki recommendations](https://wiki.debian.org/SourcesList#sources.list_format), removed follow-up ZFS pinning to backports]*

```bash
cat << EOF > /etc/apt/sources.list
# https://wiki.debian.org/SourcesList#sources.list_format
deb http://deb.debian.org/debian bullseye main contrib
deb-src http://deb.debian.org/debian bullseye main contrib

deb http://deb.debian.org/debian-security/ bullseye-security main contrib
deb-src http://deb.debian.org/debian-security/ bullseye-security main contrib

deb http://deb.debian.org/debian bullseye-updates main contrib
deb-src http://deb.debian.org/debian bullseye-updates main contrib

# https://wiki.debian.org/Backports
# deb http://deb.debian.org/debian bullseye-backports main contrib
# deb-src http://deb.debian.org/debian bullseye-backports main contrib
EOF
```

**NOTE** If you want to install proprietary packages like nvidia drivers or intel microcode you should enable non-free component of repo (e.g. `deb http://deb.debian.org/debian buster main contrib non-free`)

* Configure glibc locale

```bash
apt update
apt install --yes locales
dpkg-reconfigure locales
```

* Set timezone

```bash
dpkg-reconfigure tzdata
```

* Install zfs in new OS

```bash
apt install --yes dpkg-dev linux-headers-amd64 linux-image-amd64 refind git systemd-sysv zfs-dracut kexec-tools
echo REMAKE_INITRD=yes > /etc/dkms/zfs.conf
```

During installation choose keyboard layout which will be used to enter passphrase, allow refind to install automatically, choose 'No' when asked if kexec-tools should handle reboots

* Install other packages you may need/want (optional) 
*[Changed: ^ added text to make clear this is a user-decided optional]*

* Verify that passphrase is stored in `/etc/zfs/zroot.key` and that permissions are 000 (no read/write/exec at all)

```bash
echo; echo -n ZFS passphrase:; cat /etc/zfs/zroot.key; echo Permissions:; ls -aFl /etc/zfs/zroot.key; echo
```
*[Changed: ^ added permissions inspection and help text]*


* Set cachefile property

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

* Mount a tmpfs to /tmp

```bash
cp /usr/share/systemd/tmp.mount /etc/systemd/system/
systemctl enable tmp.mount
```

* Create fstab

```bash
efi_partition=$(lsblk --output=KNAME,MOUNTPOINT | grep /boot/efi | cut -d ' ' -f 1 )
cat <<EOF > /etc/fstab
$( blkid | grep /dev/$efi_partition | cut -d ' ' -f 2 ) /boot/efi vfat defaults,noauto 0 0
EOF
```

## ZFSBootMenu

* Set commandline

```bash
zfs set org.zfsbootmenu:commandline="spl_hostid=$( hostid ) ro quiet" zroot/ROOT
```

* Install ZFSBootMenu

Right now there is no pre-built package so you need to install ZFSBootMenu from source

```bash
cd /usr/local/src
git clone 'https://github.com/zbm-dev/zfsbootmenu.git'
cd zfsbootmenu
make install
cd ~
```
*[Changed: ^ moved the source to /usr/local/src instead of root's ~]*

* Configure dracut

```bash
cat << EOF > /etc/dracut.conf.d/100-zol.conf
hostonly="no"
nofsck="yes"
add_dracutmodules+=" zfs "
omit_dracutmodules+=" btrfs "
install_items+=" /etc/zfs/zroot.key "
EOF
```

**NOTE** Pool key will be stored in kernel initramfs in plain text, so don't move kernel initramfs out of encrypted zfs dataset

* Configure ZFSBootMenu

```bash
cat <<EOF > /etc/zfsbootmenu/config.yaml
Global:
  ManageImages: true
  BootMountPoint: /boot/efi
  DracutConfDir: /etc/zfsbootmenu/dracut.conf.d
Components:
  ImageDir: /boot/efi/EFI/debian
  Versions: 3
  Enabled: true
  syslinux:
    Config: /boot/syslinux/syslinux.cfg
    Enabled: false
EFI:
  ImageDir: /boot/efi/EFI/debian
  Versions: 2
  Enabled: false
Kernel:
  CommandLine: ro quiet loglevel=0
EOF

```

Omit systemd dracut modules (`systemd`, `systemd-initrd`, `dracut-systemd`) in /etc/zfsbootmenu/dracut.conf.d/zfsbootmenu.conf or it will break ZFSBootMenu boot. 

```bash
cat << EOF >> /etc/zfsbootmenu/dracut.conf.d/zfsbootmenu.conf
omit_dracutmodules+=" systemd systemd-initrd dracut-systemd "
EOF
```

* Install zfsbootmenu dependencies

```bash
apt install --yes libconfig-inifiles-perl libsort-versions-perl libboolean-perl fzf mbuffer
cpan 'YAML::PP'
```

* Generate kernel initramfs

```bash
dracut --force
```

* Generate ZFSBootMenu

```bash
generate-zbm
```

* Create refind_linux.conf

```bash
cat << EOF > /boot/efi/EFI/debian/refind_linux.conf
"Boot default"  "zfsbootmenu:POOL=zroot spl_hostid=$( hostid ) zbm.timeout=0 ro quiet loglevel=0"
"Boot to menu"  "zfsbootmenu:POOL=zroot spl_hostid=$( hostid ) zbm.timeout=-1 ro quiet loglevel=0"
EOF
```

*[Changed: added this section for user convenience]*
* (Optional) Install SSH server on the chrooted environment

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

*NOTE:* when you reboot (not yet, soon), if you are using SSH to log in:

1. log in as the non-root user.
2. `sudo -i` to become root for the snapshots or add 'sudo' to the beginning of those commands. 

* Exit chroot and reboot

```bash
exit
cd /
umount -l /mnt/$ZFS_ROOT/{dev,proc,sys}
umount -l /mnt/$ZFS_ROOT/boot/efi
zfs umount -a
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

* install 'curl' ... `apt -y install curl`
* run curl to verify it's there ... `curl` ... should say 'curl: try 'curl --help' or 'curl --manual' for more information'
* rollback to the previous system ... `zfs rollback zroot/ROOT/debian@20211022-2139` (fix the date/time based on your listing from the prior code block)
* try to run curl again ... `curl` ... it **should** report '-bash: /usr/bin/curl: No such file or directory'

**Note:** 'curl' doesn't modify any services or kernel modules so it's safe to revert without a reboot after rollback. 

That's it. You've made a snapshot of the running system, installed something, and reverted it simply by rolling back the snapshot. As you learn more about ZFSBootMenu you will be able to do a rollback from the boot menu without booting. 

