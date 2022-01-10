# Preparations
Download [Debian Bullseye (11) Live image](https://www.debian.org/CD/live/), write it to USB and boot your system in EFI mode. Grab the most recent, Bullseye is at 11.2 as of this. 

Disable secure boot in UEFI settings. starting with debian buster, debian supports secure boot out of the box, but since zfs modules are not shiped with debians kernel, we compile and install theme from source (using zfs-dkms packages) so the modules wont have any signature and kernel refuses to load theme if secure boot is enabled, because kernel cant verify their signature.
You can sign the modules in installed system and enable secure boot later.

**NOTE:** Starting with shim v15.3, its required to have a section called `.sbat` in EFI binaries, otherwise shim refuses to start the program. this section added in systemd-boot/gummiboot v249, debian bullseye uses shim v15.4 and systemd-boot/gummiboot v247 so if you want to use systemd-boot/gummiboot in a secure boot environment with shim >= 15.3, you have to find a newer (at least v249) EFI binary. you can obtain one by extracting `systemd` deb package from `sid` branch of debian. you can also find one in distributions that contains newer versions of systemd or systemd-boot/gummiboot, usually at `/lib/systemd/boot/efi/systemd-bootARCH.efi` or `/lib/gummiboot/gummibootARCH.efi` which ARCH is the architecture that systemd-boot/gummiboot compiled for (.e.g x64 for x86_64 or ia32 for 86).

Unfortunately refind does not have `.sbat` section as time of writing this (2021-12-28), so you can not use refind + shim + secureboot.

# Live media
* Become root

```bash
sudo -i
```
* Setup and repositories

Feel free to use a mirror if you want. depending on your location, you may get better speed with local mirrors, instead of using debian main repository. see [here](https://www.debian.org/mirror/list) for a list of debian mirrors.

If you want to use `https` instead of `http` make sure that `ca-certificates` and `apt-transport-https` packages are installed and your mirror has a valid certificate, otherwise apt refuses to use the mirror.

```bash
tee <<EOF /etc/apt/sources.list
deb http://deb.debian.org/debian bullseye main contrib
deb-src http://deb.debian.org/debian bullseye main contrib
EOF
```

```bash
apt update
```

* (Optional) Install SSH for initial setup

This is useful if you're doing setup without a desktop environment on the system. 

```bash
apt --yes install openssh-server
sed -i "s|#PermitRootLogin prohibit-password|PermitRootLogin yes|" /etc/ssh/sshd_config 
systemctl restart ssh
passwd # pick a root password so you can SSH in, won't allow root SSH later on but it's ok for now
```

This is only a one time password and only resides in live system. It discards upon a reboot.

At this point you can SSH from another machine to copy/paste commands here. Log in as 'root' with the password set above

* Install required packages in live system.

```bash
apt install --yes debootstrap gdisk parted dkms linux-headers-$(uname -r)
```

* Install zfs in the live system.

```bash
apt install --yes zfsutils-linux
```
Press `Ok` on license screen.

* Set a variable with the disk name

Always use the long `/dev/disk/by-id/*` aliases with ZFS. Using the `/dev/sd*` device nodes directly can cause sporadic import failures, especially on systems that have more than one pool and storage devices.

```bash
ls -l /dev/disk/by-id
TARGET_DISK=/dev/disk/by-id/"YOUR_DISK_ID"
```

* Create partitions

**CAUTION:** This action will delete all data on your drive. You may want to change the commands to suite your needs. (swap, other partitions, preserve existing data, etc.)

```bash
sgdisk --zap-all $TARGET_DISK
sgdisk     -n1:1m:+512m   -t1:ef00 $TARGET_DISK
sgdisk     -n2:0:0        -t2:bf00 $TARGET_DISK
```

verify that kernel recognized new partitions.

```bash
lsblk
```

if the output does not contain created partitions, inform the kernel of partition table changes.

```bash
partprobe
```

* create a vfat filesystem for EFI system partition (ESP).

```bash
mkfs -t vfat -F 32 -s 1 -n EFI $TARGET_DISK-part1
```

`-s 1` is only necessary for drives which present 4 KiB logical sectors (“4Kn” drives) to meet the minimum cluster size (given the partition size of 512 MiB) for FAT32. It also works fine on drives which present 512 B sectors.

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
      -o autotrim=on \
      -O encryption=aes-256-gcm \
      -O keylocation=file:///etc/zfs/zroot.key \
      -O keyformat=passphrase \
      -O acltype=posixacl \
      -O compression=lz4 \
      -O normalization=formD \
      -O relatime=on \
      -O xattr=sa \
      -O canmount=noauto \
      -O mountpoint=/ \
      -R /mnt \
      zroot $TARGET_DISK-part2
```

* Create file systems

```bash 
zfs create -o canmount=off -o mountpoint=none zroot/ROOT
zfs create -o canmount=noauto -o mountpoint=/ zroot/ROOT/debian
zfs mount zroot/ROOT/debian
zfs create zroot/home
```
`mountpoint` of the pool is set to `/` so the descanted datasets will inherit the mountpoint automatically while the pool has `canmount=off` which prevents the zfs from mounting the `zroot` dataset. newly created datasets have `canmount=on` so zfs mount theme automatically if they have a `mountpoint` other than `none` or `legacy`.

**NOTE:** It is important to set `canmount=noauto` on any root filesystem. that is, on any additional boot environments you create.

* Set the default boot environment

```bash
zpool set bootfs=zroot/ROOT/debian zroot
```

* Export, then re-import with a temporary mountpoint

```bash
zpool export zroot
zpool import -N -R /mnt zroot
zfs load-key zroot
zfs mount zroot/ROOT/debian
zfs mount -a
```

* Mount EFI system partition

```bash
mkdir -p /mnt/boot/efi
mount $TARGET_DISK-part1 /mnt/boot/efi
```

* Install base Debian Bullseye

```bash
debootstrap bullseye /mnt
```
If you want, you can specify a mirror by appending its URL to the above command. fore example, using `http://ftp.us.debian.org/debian`
```bash
debootstrap bullseye /mnt bullseye http://ftp.us.debian.org/debian
```

* Copy pool key and resolv.conf into the new install

```bash
cp /etc/resolv.conf /mnt/etc/
mkdir /mnt/etc/zfs
cp /etc/zfs/zroot.key /mnt/etc/zfs/
```

* Set hostname

```bash
hostnamectl set-hostname 'YOUrHOSTNAME'
```

* Add 'YOURHOSTNAME' to `hosts` file

add 'YOURHOSTNAME' to `/mnt/etc/hosts`, otherwise sudo would complain `unable to resolve 'YOURHOSTNAME': Temporary failure in name resolution` every time you use sudo.

```bash
echo -e '127.0.1.1\tYOURHOSTNAME' | tee -a /mnt/etc/hosts
```

* Bind the virtual filesystems from live environment to installed system.

If we mount the virtual filesystems on installed system without making theme slaves of original ones, we wont be able to unmount theme easily later and we have to force the unmount operation which unmount the virtual filesystems both from installed system and live environment, this renders the live environment unstable and depending on situation, unusable.

```bash
for in dev sys proc run; do
      mount --rbind --make-rslave /$i /mnt/$i
done
```

* Chroot into installed system

```bash
chroot /mnt env TARGET_DISK=$TARGET_DISK bash --login
```


# Your OS
## Basic configuration

* Set a root password for installed system.

```bash
passwd
```

* Configure apt

Use other mirrors if you want.

```bash
tee <<EOF /etc/apt/sources.list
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
Dont use `https` as transport protocol yet, since `ca-certificates` and/or `apt-transport-https` are not installed.
You can install `ca-certificates` and `apt-transport-https` after you configured `locales`. then its possible to use `https` as transport protocol.

* (Optional, but recommended) pin ZFS to backports version

```bash
tee <<EOF /etc/apt/preferences.d/90zfs
Package: src:zfs-linux
Pin: release n=bullseye-backports
Pin-Priority: 990
EOF
```

**NOTE:** Remove/disable this pin when you want to upgrade to another major release of debian (e.g. 12 or sid) otherwise you may break your system.

* Update repositories cache and install upgrades if there is any.

There might be some security or other upgrades for packages. since `debootstrap` can installs packages from only one repository, there is a chance that some upgrades pushed to `security` and/or `updates`  repositories and `debootstrap` did not install those, so perform an upgrade to make sure that you have an up-to-date system.

```bash
apt update
apt full-upgrade
```

* Install some essential packagesf and `bash-completion`

```bash
apt install --yes locales console-setup bash-completion
```

* Source bash completions so its possible to use terminal easier

```bash
. /usr/share/bash-completion/bash_completion
```

* Configure `locales`, `tzdata`, `keyboard-configuration` and `console-setup`

```bash
dpkg-reconfigure locales tzdata keyboard-configuration console-setup
```
**Note:** Even if you dont need `en_US.UTF-8`, make sure its available since some programs need that.

* Install zfs in new OS

If you want to use `dracut` for the main system initramfs  (not recommended becuase of different problems), you should install `zfs-dracut` instead of `zfs-initramfs`. there are extra configuration needed incase of using dracut for main system.

```bash
apt install --yes linux-headers-amd64 linux-image-amd64 refind git zfs-initramfs
echo REMAKE_INITRD=yes | tee /etc/dkms/zfs.conf
```

During installation choose keyboard layout which will be used to enter passphrase, allow refind to install automatically.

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
press ctrl + c keys on your keyboard.
```

* Remove `/mnt` from paths in cache file

```bash
sed -Ei "s|/mnt/?|/|" /etc/zfs/zfs-list.cache/zroot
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
 you can also use a zfs dataset for this. (e.g. to have quota, compression and free memory from temporary files). If you have used a zfs dataset for /tmp, dont enable above mount unit for systemd.

* Create fstab

We are using GPT, so its possible to use `PARTUUID` in fstab. But in case of dos/mbr, we have to use something else.
```bash
ESP=$(mount | awk '/\/boot\/efi/ {print $1}' )
tee <<EOF /etc/fstab
$(blkid -o export $ESP | grep PARTUUID) /boot/efi vfat defaults 0 1
EOF
```

## ZFSBootMenu

* Set commandline

```bash
zfs set org.zfsbootmenu:commandline="ro quiet" zroot/ROOT
```

* Install ZFSBootMenu

Right now there is no pre-built package for debian so we need to install ZFSBootMenu from source

```bash
cd /usr/local/src
git clone 'https://github.com/zbm-dev/zfsbootmenu.git'
cd zfsbootmenu
make install
cd
```

* Configure initramfs-tools

Because the encryption key is stored in `/etc/zfs` directory, it automatically loads into initrmfs.

**NOTE** Pool key will be stored in kernel initramfs in plain text, so don't move kernel initramfs out of encrypted zfs dataset and its highly recommended to set a restricting permission for initramfs.

* Set a umask for initramfs

```bash
tee <<EOF /etc/initramfs-tools/conf.d/umask.conf
UMASK=0177
EOF
```

* Configure ZFSBootMenu

```bash
sed -i "s|void|debian|" /etc/zfsbootmenu/config.yaml
sed -i "s|ManageImages: false|ManageImages: true|" /etc/zfsbootmenu/config.yaml
```

* Install zfsbootmenu dependencies

```bash
apt install --yes libconfig-inifiles-perl libsort-versions-perl libboolean-perl libyaml-pp-perl fzf mbuffer kexec-tools dracut-core
```
Choose 'No' when asked if kexec-tools should handle reboots.

**NOTE:** Dont install `dracut` package because it conflicts with `initramfs-tools` and puts your system in an unbootable state. tools needed by zfsbootmenu are available in `dracut-core` package.

* Generate kernel initramfs

```bash
update-initramfs -c -k all
```

**NOTE:** If `cryptsetup-initramfs` package  is installedand you receive errors like this during generating initramfs, ignore them, `cryptsetup` does not support zfs

```
cryptsetup: ERROR: Couldn't resolve device zroot/ROOT/debian
cryptsetup: WARNING: Couldn't determine root device
```

* Generate ZFSBootMenu

```bash
generate-zbm
```

* Create refind_linux.conf

```bash
tee <<EOF /boot/efi/EFI/debian/refind_linux.conf
"Boot default"  "spl_hostid=$( hostid ) zbm.prefer=zroot zbm.timeout=0 zbm.sort_key=creation ro loglevel=0"
"Boot to menu"  "spl_hostid=$( hostid ) zbm.prefer=zroot zbm.timeout=-1 zbm.sort_key=creation ro loglevel=0"
EOF
```

* Exit chroot and reboot

```bash
exit
cd
umount -R /mnt
zpool export -a
reboot
```