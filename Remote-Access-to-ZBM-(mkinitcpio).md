Since I wrote the [original remote-access instructions][dracut], ZFSBootMenu
has gained support for the [mkinitcpio][mkinitcpio] initramfs generator used by
Arch Linux. I have since moved almost all of my [Void Linux][void] systems to
mkinitcpio and also use it with ZFSBootMenu. Consequently, I have adapted my
ZBM remote-access procedure to mkinitcpio images.

[dracut]: Remote-Access-to-ZBM-(dracut)
[mkinitcpio]: https://gitlab.archlinux.org/archlinux/mkinitcpio/mkinitcpio/
[void]: https://voidlinux.org/

## ZFSBootMenu Configuration Changes

Since [version 2.0.0][zbm2.0], ZFSBootMenu will install a standard
[`mkinitcpio.conf`][cpioconf] in the `/etc/zfsbootmenu` configuration
directory. This file is generally the same as a standard `mkinitcpio.conf`,
except some additional declarations may be added to control aspects of the
`zfsbootmenu` mkinitcpio module. The configuration file includes extensive
inline documentation in the form of comments; configuration options specific to
ZFSBootMenu are also described in the [zfsbootmenu(7)][zbmman] manual page.

[zbm2.0]: https://github.com/zbm-dev/zfsbootmenu/releases/tag/v2.0.0
[cpioconf]: https://github.com/zbm-dev/zfsbootmenu/blob/master/etc/zfsbootmenu/mkinitcpio.conf
[zbmman]: https://github.com/zbm-dev/zfsbootmenu/blob/master/docs/pod/zfsbootmenu.7.pod#options-for-mkinitcpio

### Core Configuration Changes

ZFSBootMenu still expects to use dracut by default. To override this behavior
and instead use mkinitcpio, edit `/etc/zfsbootmenu/config.yaml` and add the
following options:

```yaml
Global:
  InitCPIO: true
  ## NOTE: The following three lines are OPTIONAL
  InitCPIOHookDirs:
    - /etc/zfsbootmenu/initcpio
    - /usr/lib/initcpio
```

> NOTE: In the examples below, a couple of mkinitcpio modules will be installed
> to `/etc/zfsbootmenu/initcpio` to keep them isolated from system-installed
> modules. To accommodate this non-standard installation, `InitCPIOHookDirs`
> must be defined in `/etc/zfsbootmenu/config.yaml`. Furthermore, because
> overriding the hook directory causes mkinitcpio to ignore its default module
> path, the default `/usr/lib/initcpio` must be manually specified. If all
> hooks are installed in `/usr/lib/initcpio` or `/etc/initcpio`, the
> ZFSBootMenu configuration does **not** need to specify `InitCPIOHookDirs`.

Without further changes, running `genrate-zbm` should now produce a ZBM image
based on mkinitcpio rather than dracut, although it will lack networking and
remote-access capabilities. (By default, `generate-zbm` instructs mkinitcpio to
use the configuration at `/etc/zfsbootmenu/config.yaml`, although this can be
changed in the `generate-zbm` configuration file.) For these features, some
additional mkinitcpio modules and configuration changes are necessary.

Because further configuration will require additional mkinitcpio modules, and
these must be run before the `zfsbootmenu` module in the initramfs, edit
`/etc/zfsbootmenu/mkinitcpio.conf` and **remove** any `zfsbootmenu` entry in
the `HOOKS` definition. As the standard configuration file notes, the
`zfsbootmenu` module is required for ZFSBootMenu to function, but
`generate-zbm` will forcefully at this at the end of the module list. Thus, the
simplest way to ensure that additions to the `HOOKS` array occur *before* the
`zfsbootmenu` module is to omit the latter from the configuration. The standard
`HOOKS` line in `/etc/zfsbootmenu/mkinitcpio.conf` should therefore be
something like

```bash
HOOKS=(base udev autodetect modconf block filesystems keyboard)
```

## Basic Network Access

Network access in a mkinitcpio
image can be realized in one of several ways. In Arch Linux, for example, the
[mkinitcpio-nfs-utils][nfsutils] package provides a [`net` module][netmod] that
allows the initramfs to parse `ip=` directives from the kernel command line.
For my purposes, a static IP address is sufficient, and I provide a simple
[mkinitcpio-rclocal][rclocal] module that allows user scripts to be injected at
several points in the initramfs boot process.

[nfsutils]: https://archlinux.org/packages/?name=mkinitcpio-nfs-utils
[netmod]: https://wiki.archlinux.org/title/Mkinitcpio#Using_net
[rclocal]: https://github.com/ahesford/mkinitcpio-rclocal

When installing mkinitcpio modules that are not provided by a system package
manager, I prefer to keep them isolated from the ordinary module tree. Because
this module will only be required in ZBM images, I prefer to install the module
into `/etc/zfsbootmenu/initcpio`:

```sh
curl -L https://github.com/ahesford/mkinitcpio-rclocal/archive/master.tar.gz | tar -zxvf - -C /tmp
mkdir -p /etc/zfsbootmenu/initcpio/{install,hooks}
cp /tmp/mkinitcpio-rclocal-master/rclocal_hook /etc/zfsbootmenu/initcpio/hooks/rclocal
cp /tmp/mkinitcpio-rclocal-master/rclocal_install /etc/zfsbootmenu/initcpio/install/rclocal
rm -r /tmp/mkinitcpio-rclocal-master
```

Next, create an `rc.local` script that can be run within the mkinitcpio image
to configure the `eth0` interface:

```sh
cat > /etc/zfsbootmenu/initcpio/rc.local <<RCEOF
#!/bin/sh

# Don't attempt to configure an interface that does not exist
ip link show dev eth0 >/dev/null 2>&1 || exit

# Bring up the interface
ip link set dev eth0 up

# Configure a static address for this host
ip addr add 192.168.1.2/24 brd + dev eth0
ip route add default via 192.168.1.1

# Add some name servers
cat > /etc/resolv.conf <<-EOF
	nameserver 1.1.1.1
	nameserver 8.8.8.8
	EOF
RCEOF
```

> NOTE: If your Ethernet interface is called something other than `eth0` or
> your static IP configuration is different, adjust the script as needed.

To ensure that the `rclocal` module is installed and run in the ZBM image,
either append `rclocal` to the array defined on the `HOOKS` line in
`/etc/zfsbootmenu/mkinitcpio.conf` or run

```sh
sed -e '/HOOKS=/a HOOKS+=(rclocal)' -i /etc/zfsbootmenu/mkinitcpio.conf
```

The `rclocal` module should be told where it can find the `rc.local` script to
install and run by running

```sh
echo 'rclocal_hook=/etc/zfsbootmenu/initcpio/rc.local' >> /etc/zfsbootmenu/mkinitcpio.conf
```

Finally, make sure to include the `ip` executable in your initramfs image by
manually adding `ip` to the `BINARIES` array in
`/etc/zfsbootmenu/mkinitcpio.conf` or running

```sh
sed -e '/BINARIES=/a BINARIES+=(ip)' -i /etc/zfsbootmenu/mkinitcpio.conf
```

## Dropbear

Arch Linux provides a [mkinitcpio-dropbear][dropbear] package that provides a
straightforward method for installing, configuring and running the dropbear SSH
server inside a mkinitcpio image. This package is based on a [project of the
same name][grazzolini-dropbear] by an Arch Linux developer. I maintain a [fork
of this project][ahesford-dropbear] that contains [a few minor
improvements][dropbear-diff] in runtime configuration and key management. If
these improvements are not needed, using the upstream project is perfectly
acceptable.

[dropbear]: https://archlinux.org/packages/community/any/mkinitcpio-dropbear/
[grazzolini-dropbear]: https://github.com/grazzolini/mkinitcpio-dropbear
[ahesford-dropbear]: https://github.com/ahesford/mkinitcpio-dropbear
[dropbear-diff]: https://github.com/grazzolini/mkinitcpio-dropbear/compare/master...ahesford:mkinitcpio-dropbear:master

Once again, the mkinitcpio module must first be downloaded and installed:

```sh
curl -L https://github.com/ahesford/mkinitcpio-dropbear/archive/master.tar.gz | tar -zxvf - -C /tmp
mkdir -p /etc/zfsbootmenu/initcpio/{install,hooks}
cp /tmp/mkinitcpio-dropbear-master/rclocal_hook /etc/zfsbootmenu/initcpio/hooks/dropbear
cp /tmp/mkinitcpio-dropbear-master/rclocal_install /etc/zfsbootmenu/initcpio/install/dropbear
rm -r /tmp/mkinitcpio-dropbear-master
```

The upstream `dropbear` module will attempt to copy host OpenSSH keys into
`/etc/dropbear` if possible; otherwise, it will generate random host keys. Both
options are undesirable. Copying host keys will leave these protected files
directly accessible to anybody able to read a ZFSBootMenu image, which is
probably every user on the system. Generating unique keys with each run
inhibits your ability to detect interlopers when you connect to your bootloader
via SSH. My fork will, by default, respect any existing dropbear keys available
as `/etc/dropbear/dropbear_*_host_key`. Therefore, make some new host keys for
use in your ZFSBootMenu image:

```sh
mkdir -p /etc/dropbear
for keytype in rsa ecdsa ed25519; do
    dropbearkey -t "${keytype}" -f "/etc/dropbear/dropbear_${keytype}_host_key"
done
```

The module also requires, at `/etc/dropbear/root_key`, a set of authorized SSH
keys that will be given access to the `root` account in the image. On a
single-user system, it is sufficient to do

```sh
ln -s ${HOME}/.ssh/authorized_keys /etc/dropbear/root_key
```

assuming that `${HOME}` points to the home directory of the user who should be
given access to ZFSBootMenu.

Finally, enable the `dropbear` module in `/etc/zfsbootmenu/mkinitcpio.conf` by
manually appending `dropbear` to the `HOOKS` array, or running

```sh
sed -e '/HOOKS.*rclocal/a HOOKS+=(dropbear)' -i /etc/zfsbootmenu/mkinitcpio.conf
```

## Final Steps

With the above configuration complete, running `generate-zbm` should produce a
ZFSBootMenu image that contains the necessary components to enable an SSH
server in your bootloader. This can be verified with the `lsinitrd` tool
provided by dracut or the `lsinitcpio` tool provided by mkinitcpio. (The
`lsinitcpio` tool is not able to inspect UEFI bundles, but `lsinitrd` can.) In
the file listing, you should see keys in `/etc/dropbear`, the `dropbear` and
`ip` executables, and the file `root/.ssh/authorized_keys`.

After rebooting, ZFSBootMenu should configure the network interface, launch an
SSH server and accept connections on TCP port 22 by default. If your SSH client
complains because it finds ZFSBootMenu keys when it expects to find your normal
host keys, you may wish to reconfigure dropbear to listen on a non-standard
port. My fork of `mkinitcpio-dropbear` supports this by writing a
`dropbear_listen` definition to `/etc/dropbear/dropbear.conf`:

```sh
echo 'dropbear_listen=2222' > /etc/dropbear/dropbear.conf
```

After writing this file (adjust `2222` to whatever port you prefer), re-run
`generate-zbm`, reboot and confirm that dropbear listens where expected.
