# Preparations
Download [Debian Buster Live image](https://www.debian.org/CD/live/), write it to USB and boot your system in EFI mode.
# Live media
* Become root

```bash
sudo -i
```
* Include buster-backports in apt sources.list

```bash
cat << EOF > /etc/apt/sources.list
deb http://deb.debian.org/debian buster main contrib
deb http://deb.debian.org/debian buster-backports main contrib
EOF
apt update
```
* Install basic packages

```bash
apt install --yes debootstrap gdisk dkms dpkg-dev linux-headers-$(uname -r)
```
* Install zfs modules in the live system

Press `Ok` on license screen
```bash
apt install --yes -t buster-backports --no-install-recommends zfs-dkms
modprobe zfs
apt install --yes -t buster-backports zfsutils-linux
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
echo "12345678" > /etc/zfs/zroot.key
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
rootzfs_full_name=$(echo "$ZFS_ROOT.d$(date +%Y.%m.%d)")
zfs create -o canmount=off -o mountpoint=none zroot/ROOT
zfs create -o canmount=noauto -o mountpoint=/ zroot/ROOT/$rootzfs_full_name
zfs mount zroot/ROOT/$rootzfs_full_name
zpool set bootfs=zroot/ROOT/$rootzfs_full_name zroot
zfs create -o canmount=on -o mountpoint=/home zroot/home
```
**NOTE:** It is important to set the property `canmount=noauto` on any file systems with `mountpoint=/` (that is, on any additional boot environments you create).
* Export, then re-import with a temporary mountpoint

```bash
zfs unmount -a
zpool export zroot
zpool import -N -R /mnt/$ZFS_ROOT zroot
zfs load-key zroot
zfs mount zroot/ROOT/$rootzfs_full_name
zfs mount -a
```
* Mount EFI partition

```bash
cd /mnt/$ZFS_ROOT
mkdir -p boot/efi
mount ${target_disk}-part1 boot/efi
```
* Install base Debian Buster system

```bash
debootstrap buster /mnt/$ZFS_ROOT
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
passwd
```

# Your OS
## Basic configuration
* Configure apt sources.list

```bash
cat << EOF > /etc/apt/sources.list
deb http://deb.debian.org/debian buster main contrib
deb-src http://deb.debian.org/debian buster main contrib
EOF
cat << EOF > /etc/apt/sources.list.d/buster-backports.list
deb http://deb.debian.org/debian buster-backports main contrib
deb-src http://deb.debian.org/debian buster-backports main contrib
EOF
```
**NOTE** If you want to install proprietary packages like nvidia drivers or intel microcode you should enable non-free component of repo (e.g. `deb http://deb.debian.org/debian buster main contrib non-free`)
* Pin zfs related packages to buster-backports

```bash
cat << EOF > /etc/apt/preferences.d/90_zfs
Package: libnvpair1linux libuutil1linux libzfs2linux libzfslinux-dev libzpool2linux python3-pyzfs pyzfs-doc spl spl-dkms zfs-dkms zfs-dracut zfs-initramfs zfs-test zfsutils-linux zfsutils-linux-dev zfs-zed
Pin: release n=buster-backports
Pin-Priority: 990
EOF
```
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
* Install other packages

* Verify that passphrase is stored in `/etc/zfs/zroot.key`

```bash
cat /etc/zfs/zroot.key
```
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
cd ~
git clone 'https://github.com/zdykstra/zfsbootmenu.git'
cd zfsbootmenu
make install
```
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
Also you need to omit systemd dracut modules (`systemd`, `systemd-initrd`, `dracut-systemd`) in /etc/zfsbootmenu/dracut.conf.d/zfsbootmenu.conf or it will break ZFSBootMenu boot. 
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
**NOTE** During boot press tab and select `Boot to menu` to enter ZFSBootMenu 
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

