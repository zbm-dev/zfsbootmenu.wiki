(This page is a work in progress and is currently being edited on 2022-08-30)

This is a beginner's guide to installing ZfsBootMenu onto an EFI-boot capable computer, and setting up a basic Linux install to go with it. It assumes basic knowledge of the Linux command line including editing text files with vim, nano, or emacs, as well as a working knowledge of ZFS concepts. If you need a primer or refresher on ZFS before following this guide, this article should suffice: https://arstechnica.com/information-technology/2020/05/zfs-101-understanding-zfs-storage-and-performance/

This guide is based on sections of several pre-existing guides, which you might find it helpful to consult if you encounter any difficulties following this guide with your particular distribution and hardware:

1. OpenZFS: Debian root-on-ZFS guide, at https://openzfs.github.io/openzfs-docs/Getting%20Started/Debian/Debian%20Bullseye%20Root%20on%20ZFS.html
1. ZFSBootMenu wiki: UEFI Booting without an Intermediate Boot Manager, at https://github.com/zbm-dev/zfsbootmenu/wiki/UEFI-Booting-without-an-Intermediate-Boot-Manager
1. ZFSBootMenu wiki: Debian Bullseye installation with ESP on the zpool disk, at https://github.com/zbm-dev/zfsbootmenu/wiki/Debian-Bullseye-installation-with-ESP-on-the-zpool-disk
<details open><summary><h2>What is ZFSBootMenu?</h2></summary>
ZFSBootMenu is a _boot manager_ for Linux - just like GRUB, only better. A boot manager is the first software that runs when you start your computer, and it's responsible for finding your Linux installation and starting it. 

ZFSBootMenu is designed to start Linux installations that have been installed directly on to ZFS, and has a number of advantages over GRUB, for example:

* It can allow you to boot a previous "snapshot" of your Linux installation if something has gone wrong during one of your regular system updates.
* It provides a full linux system recovery shell with ZFS installed, making it easy to do recovery of a system with a damaged ZFS pool.
* It's much simpler to install than GRUB when building a Root-on-ZFS Linux system.
</details>
<details open><summary><h2>Great! How can I use it on my machine?</h2></summary>

Assuming that your machine supports EFI booting (and most machines made after 2011 do), then there are three things that you need to use ZFSBootMenu:

1. An EFI system partition with ZFSBootMenu on it, and that has been registered with your EFI firmware.
1. A zpool with a dataset on it to hold your Linux installation.
1. A Linux installation, located on the dataset in your zpool.

If you have those three things, then on startup your computer's EFI firmware will launch ZFSBootMenu. ZFSBootMenu will then scan your disks looking for zpools and for datasets that have Linux installations on them, and will present you with a menu so you can choose which one to start. ZFSBootMenu also gives you a menu of options for inspecting the various zpools and Linux installations on your computer, and you can even enter a full Linux shell with ZFS installed to make any changes or repairs that you need to before booting.

The steps for setting up those three things on your computer will depend on where you are starting from. You might want to do a clean install, wiping your disk(s) and starting from scratch, or you might have an existing Root-on-ZFS installation using GRUB that you want to convert to ZFSBootMenu. We'll cover these two scenarios in the sections below, and hopefully if you have a different scenario you will be able to figure out what you need to do from these examples as well. 

The exact commands shown in this document are for installing Debian 11, however it should be easy to figure out what the equivalent commands are for other Linux distributions by also referring to other guides on the OpenZFS wiki here: https://openzfs.github.io/openzfs-docs/Getting%20Started/index.html , or on the ZFSBootMenu wiki here: https://github.com/zbm-dev/zfsbootmenu/wiki .

<details open><summary><h3>How do I know if my computer supports EFI booting?</h3></summary>

The easiest way to check if your computer supports EFI booting is by looking in your BIOS/firmware system settings when your computer first starts and before it has booted. You do this by pressing a key as soon as your computer starts - often the screen will have a startup message telling you what key to press, but sometimes it just displays a logo and you will need to do a web search to find out which key it is - often it's the [delete] key on Dell or Asus machines, the [Enter] and then [F1] key on Lenovo, or the [F10] on HP, and so on.
Different computers have different system setting menus, so you will have to figure out where the boot settings are and then look for "EFI boot" options, and confirm they are enabled. If there are no EFI settings at all and you have a very old machine, then your computer may not support EFI boot and you will have to consult a different guide on how to set up MBR boot with ZFSBootMenu instead. You can also do a web search for your computer's user manual if you are unsure about the BIOS setting menus or whether EFI boot is supported.
</details>
</details>

<details open><summary><h2>0. Installation environment</h2></summary>

In order to set up ZFSBootMenu you need a Linux command line with ZFS installed. If you already have a Root-on-ZFS environment and just want to replace GRUB with ZFSBootMenu, then you can just use a root shell on your existing system, and you can skip ahead to section 1.2 below. If however you want to do a clean install of a Root-on-ZFS Linux system with ZFSBootMenu, then you will need to boot your computer using a "Live USB stick" so that you don't boot off any of the disks in your machine and are therefore free to erase and configure them without interfering with the Linux command line you are using.

<details open><summary><h3>0.1 Creating a live USB stick</h3></summary>

To create a live USB stick, see the instructions on your distribution's website. For this example we are using Debian 11, so we would follow the instructions at https://www.debian.org/CD/live/ , which involve downloading the live usb .iso file via bittorrent.

Once you have a live USB .iso image for your distribution of choice, you can use another Linux machine to copy it to a USB stick using the dd command. PLEASE NOTE - THIS PROCESS WILL OVERWRITE EVERYTHING ON THE USB STICK THAT YOU USE. MAKE SURE IT DOES NOT CONTAIN DATA THAT YOU WANT TO KEEP.

First, you need to identify the device node for your USB stick. Connect it to your machine, and then look in the /dev/disk/by-id directory:

    ls -l /dev/disk/by-id

This will display various id-based aliases for the disks on your system. Find the one that looks like it's your USB stick, and note the "sd*" name that it points to.

    lrwxrwxrwx 1 root root  9 Jul  5 17:03 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0R12***** -> ../../sda
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0R12*****-part1 -> ../../sda1
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0R12*****-part2 -> ../../sda2
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0R12*****-part3 -> ../../sda3
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0R12*****-part4 -> ../../sda4
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0R12*****-part5 -> ../../sda5
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0R12*****-part6 -> ../../sda6
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 dm-name-swap -> ../../dm-0
    lrwxrwxrwx 1 root root  9 Jul  5 17:03 usb-Generic-_Multi-Card_201209265***00000-0:0 -> ../../sdb
    lrwxrwxrwx 1 root root  9 Jul  5 17:05 usb-SanDisk_Cruzer_Blade_000009031011200*****-0:0 -> ../../sdc
    lrwxrwxrwx 1 root root 10 Jul  5 17:05 usb-SanDisk_Cruzer_Blade_000009031011200*****-0:0-part1 -> ../../sdc1
    lrwxrwxrwx 1 root root 10 Jul  5 17:05 usb-SanDisk_Cruzer_Blade_000009031011200*****-0:0-part2 -> ../../sdc2
    lrwxrwxrwx 1 root root  9 Jul  5 17:03 wwn-0x5002538f411***** -> ../../sda
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 wwn-0x5002538f411*****-part1 -> ../../sda1
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 wwn-0x5002538f411*****-part2 -> ../../sda2
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 wwn-0x5002538f411*****-part3 -> ../../sda3
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 wwn-0x5002538f411*****-part4 -> ../../sda4
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 wwn-0x5002538f411*****-part5 -> ../../sda5
    lrwxrwxrwx 1 root root 10 Jul  5 17:03 wwn-0x5002538f411*****-part6 -> ../../sda6

For example, here I can see that the links to my my USB drive are labeled "usb-SanDisk_Cruzer_Blade...", and point to ../../sdc, or in other words, /dev/sdc.

To install the .iso onto your USB stick, we will be using the dd command. BE EXTREMELY CAREFUL WITH THIS COMMAND!! If you enter the wrong parameters, you can easily direct it to overwrite any of the other drives on your system. Make absolutely sure that you have correctly identified the name or your USB stick, and that the of= parameter is pointing to name of your USB stick and not anywhere else.

In this case, assuming that the .iso file has been downloaded to ~/Downloads/debian-live-11.3.0-amd64-kde.iso , the command to copy the .iso onto the USB stick would be:

    sudo dd bs=4M if=~/Downloads/debian-live-11.3.0-amd64-kde.iso of=/dev/sdc conv=fdatasync status=progress

The various parts of the dd command are:
part             | meaning
-----------------|---------------------------------
sudo             | run the command as the root user
dd               | the copy command itself
bs=4M            | copy 4 megabytes at a time
if=...           | name of .iso file to copy from
of=...:          | name of USB device to write to
conf=fdatasync   | make sure data is fully written to the USB stick before finishing
status=progress  | show progress status while the write is running

Once the command completes, you can remove the USB stick and use it to boot the machine that you want to install ZFSBootMenu on. If the computer doesn't boot from the USB stick, check your BIOS system settings as described above, and make sure that USB booting is enabled and is the first boot option in your BIOS boot menu.

</details>

<details open><summary><h3>0.2 Configuring the live USB stick</h3></summary>

After we have used the live USB stick to boot the machine that you want to install ZFSBootMenu on, we need to install ZFS in the live environment so that we can create our zpool and datasets. We need to do this from the command line, so we need to open a terminal window. On most distributions this can be done by pressing Ctrl + Alt + t , however if this doesn't work for you, you should be able to locate the terminal program under the applications menu, or by using the distribution's desktop search function.

Once the termial is open, we need to switch to the root user by running

    sudo su

<details open><summary><h4>0.2.1 (Optional) Use SSH to connect to the newly booted live environment from another machine</h4></summary>

If you don't have a local console for the machine that you are configuring, or if you want to be able to more easily cut and paste information from another machine, it might be helpful to set up the Live USB environment so that you can SSH into it from another machine, and then perform the rest of this installation over that SSH link.

To intall an SSH server, we first we need to update the package lists for the Live USB environment:

    apt update

Then we can install the SSH server

    apt install openssh-server


We then need to start it:

   systemctl start sshd

and we can check it's listening for connections with lsof -i

    root@debian:/home/user# lsof -i
    COMMAND    PID        USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
    avahi-dae 1062       avahi   12u  IPv4  12020      0t0  UDP *:mdns 
    . . . . . . . . . . . . 
    sshd      2756        root    3u  IPv4  22629      0t0  TCP *:ssh (LISTEN)
    sshd      2756        root    4u  IPv6  22631      0t0  TCP *:ssh (LISTEN)

Then we can check what dynamic ip address the Live USB environment has been assigned using the "ip a" command:

    root@debian:/home/user# ip a
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
           valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host 
           valid_lft forever preferred_lft forever
    2: ens2f0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether 3c:a8:2a:e4:a5:68 brd ff:ff:ff:ff:ff:ff
        altname enp2s0f0
    3: ens2f1: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether 3c:a8:2a:e4:a5:69 brd ff:ff:ff:ff:ff:ff
        altname enp2s0f1
    4: ens2f2: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether 3c:a8:2a:e4:a5:6a brd ff:ff:ff:ff:ff:ff
        altname enp2s0f2
    5: ens2f3: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether 3c:a8:2a:e4:a5:6b brd ff:ff:ff:ff:ff:ff
        altname enp2s0f3
    6: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
        link/ether 4c:cc:6a:32:40:00 brd ff:ff:ff:ff:ff:ff
        altname enp0s31f6
        inet 10.0.0.192/24 brd 10.0.0.255 scope global dynamic noprefixroute eno1
           valid_lft 358sec preferred_lft 358sec
        inet6 fe80::fc9d:432b:ed59:f633/64 scope link noprefixroute 
           valid_lft forever preferred_lft forever

Here we can see that on our test machine, entry number 6 in the interface list has been assigned an inet address of 10.0.0.192 which we can use to connect from another machine via ssh.

On the Debian Bullseye Live USB we are using for these examples, the username for the ssh connection is "user" and the password is "live". Once you have connected with this username, you then need to run "sudo su" again to switch to the root user in the ssh session.

</details>

<details open><summary><h4>0.2.2 Install ZFS and Debootstrap in the live environment</h4></summary>

Before we install ZFS, we can optionally edit the live environment's package sources to ensure that we get the latest stable version of ZFS.
Since we are using Debian 11, we're going to add the "backports" repository so that we can get ZFS 2.1.5. To enable this, edit the file /etc/sources.list to contain only the followng lines

    deb http://deb.debian.org/debian/ bullseye main contrib
    deb http://deb.debian.org/debian/ bullseye-backports main contrib

Then we need to update package lists:

    apt update

If you are using a Live USB that has a Gnome desktop, then you need to prevent automounting of the filesystems we are going to be working on. This command needs to be run from that desktop, and can't be run over ssh (unless you have also set up X11 forwarding, which we won't cover in this guide):

    gsettings set org.gnome.desktop.media-handling automount false

The command should return silently without any error message if run from the Live USB terminal application.    

Now we are ready to install ZFS and the other utilities we are going to need. On Debian, we do this with apt, and use the -t flag to specify the backports repository.

    apt install -t bullseye-backports --yes debootstrap gdisk zfsutils-linux

NOTE: live USB sticks do not save any configuration changes. If at any time you reboot or shut down your computer during this installation process, you will need to re-do this section 0.2 every time once your machine has booted into the live environment. Don't worry if you forget though - you will notice immediately when the commands you need to run are missing!

</details>
</details>
</details>

<details open><summary><h2>1. Installing ZFSBootMenu on an EFI System Partition and registering it with your computer's firmware</h2></summary>

Now that we are in a live environment with ZFS and the other tools we need installed, we can start configuring the drives in your machine. If your drives are already correctly configured and you just want to install ZFSBootMenu into your existing EFI partition(s), then you should skip ahead to section 1.2 below. Otherwise, if you want to do a clean install of both ZFSBootMenu and a ZFS-on-Root Linux installation, then you need to wipe the disks to remove any existing partitions and then re-partition them, as outlined next in section 1.1. THIS WILL OVERWRITE EVERYTHING ON THE DRIVES. MAKE SURE THERE IS NO DATA ON THEM THAT YOU WANT TO KEEP!!

<details open>
<summary>
<h3>1.1 Wiping and re-partitioning drives</h3>
</summary>

The first thing to do is to identify your drives and set up some shorthand names for them that we can use to save on typing. Because we are going to be using ZFS, we want to work with drive IDs and GPT partition labels rather than drive letters like /dev/sda, because IDs and partition labels are consistent across reboots, and when used correctly can make it much easier to identify which physical drive you need to change if there is a problem. 

List the IDs of the drives on your machine:

    ls -l /dev/disk/by-id

This will show a list of ID aliases for your drives. Here is some example output from a test machine:

    root@debian:~$ ls -l /dev/disk/by-id
    total 0
    lrwxrwxrwx 1 root root  9 Jul 11 01:14 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0****124A -> ../../sda
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0****124A-part1 -> ../../sda1
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0****124A-part2 -> ../../sda2
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0****124A-part3 -> ../../sda3
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0****124A-part4 -> ../../sda4
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0****124A-part5 -> ../../sda5
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0****124A-part6 -> ../../sda6
    lrwxrwxrwx 1 root root 11 Jul 11 01:14 md-name-workstation:0 -> ../../md127
    lrwxrwxrwx 1 root root 11 Jul 11 01:14 md-uuid-d0211bcf:072ed587:f40118a0:2a5f0618 -> ../../md127
    lrwxrwxrwx 1 root root 13 Jul 11 01:14 nvme-eui.00000000000000000026b768****3665 -> ../../nvme0n1
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-eui.00000000000000000026b768****3665-part1 -> ../../nvme0n1p1
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-eui.00000000000000000026b768****3665-part2 -> ../../nvme0n1p2
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-eui.00000000000000000026b768****3665-part3 -> ../../nvme0n1p3
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-eui.00000000000000000026b768****3665-part4 -> ../../nvme0n1p4
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-eui.00000000000000000026b768****3665-part5 -> ../../nvme0n1p5
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-eui.00000000000000000026b768****3665-part6 -> ../../nvme0n1p6
    lrwxrwxrwx 1 root root 13 Jul 11 01:14 nvme-KINGSTON_SNVS1000GB_50026B76****5366 -> ../../nvme0n1
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-KINGSTON_SNVS1000GB_50026B76****5366-part1 -> ../../nvme0n1p1
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-KINGSTON_SNVS1000GB_50026B76****5366-part2 -> ../../nvme0n1p2
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-KINGSTON_SNVS1000GB_50026B76****5366-part3 -> ../../nvme0n1p3
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-KINGSTON_SNVS1000GB_50026B76****5366-part4 -> ../../nvme0n1p4
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-KINGSTON_SNVS1000GB_50026B76****5366-part5 -> ../../nvme0n1p5
    lrwxrwxrwx 1 root root 15 Jul 11 01:14 nvme-KINGSTON_SNVS1000GB_50026B76****5366-part6 -> ../../nvme0n1p6
    lrwxrwxrwx 1 root root  9 Jul 11 01:14 usb-Generic-_Multi-Card_20120926571200000-0:0 -> ../../sdc
    lrwxrwxrwx 1 root root  9 Jul 11 01:14 usb-SanDisk_Cruzer_Blade_000009031011****1653-0:0 -> ../../sdb
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 usb-SanDisk_Cruzer_Blade_000009031011****1653-0:0-part1 -> ../../sdb1
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 usb-SanDisk_Cruzer_Blade_000009031011****1653-0:0-part2 -> ../../sdb2
    lrwxrwxrwx 1 root root  9 Jul 11 01:14 wwn-0x5002538f4112d30f -> ../../sda
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 wwn-0x5002538f4112d30f-part1 -> ../../sda1
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 wwn-0x5002538f4112d30f-part2 -> ../../sda2
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 wwn-0x5002538f4112d30f-part3 -> ../../sda3
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 wwn-0x5002538f4112d30f-part4 -> ../../sda4
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 wwn-0x5002538f4112d30f-part5 -> ../../sda5
    lrwxrwxrwx 1 root root 10 Jul 11 01:14 wwn-0x5002538f4112d30f-part6 -> ../../sda6

Here we can see:
1. our install USB stick /dev/sdb,  which is also shown as "usb-SanDisk_Cruzer_Blade...", and that has two partitions on it ("-part1" and "-part2")
1. a built-in card reader device /dev/sdc, which is also shown as "usb-Generic-_Multi-Card..."
1. an mdraid array /dev/md127, which is also shown as "md-name-workstation:0" and also shown as "md-uuid-d0211b..."
1. a SATA SSD /dev/sda which is also shown as "ata-Samsung_SSD_870_EVO_1TB" and also shown as "wwn-0x5002538f4112d30f", and that has six partitions on it already ("-part1" through "-part6")
1. an NVMe SSD /dev/nvme0n1 which is also shown as "nvme-KINGSTON_SNVS1000GB..." and also shown as "nvme-eui.00000000000000000026b768...", and that also has six partitions on it ("-part1" through "-part6")

Since most ZFS users want to set up some sort of redundancy for their drives, we're going to set this machine up with the two SSDs in a mirror, and put ZFSBootLoader on both of them, so that the machine will still boot even if one of the drives fails. Before doing this though, we want to create shorthand variables so we can refer to the SSDs with less typing:

    disk1=/dev/disk/by-id/ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0****124A
    disk2=/dev/disk/by-id/nvme-KINGSTON_SNVS1000GB_50026B76****5366

Here we are using the ID of the whole disk, rather than one of the partition IDs that have "-partN" at the end. We are also using the serial-number based IDs rather than the GUID based "wwn" or "nvme-eui" IDs, since these IDs are easier to map to the physical drive labels when trying to find a particular physical drive inside your computer case.

Now that we have identified the disks we want to use and created shorthand variables for them, we need to remove any existing configuration, ZFS labels, and partitions from them. First, we need to tell the live environment to release any swap partitions on the disk that it might have activated when we booted from our USB stick. On this test mache, the mdraid array was configured for swap, and so the live environment started using it for swap when it booted. We need to stop that:

    swapoff --all
 
Then we need to get rid of the mdraid array itself - and you will need to do this for any partitions on your disks (or any whole disks) that were previously part of any mdraid arrays. You can check if any mdraid arrays are present by looking in the /proc/mdstat file. On this test machine, it's contents are:

    root@debian:/home/user# cat /proc/mdstat
    Personalities : [raid1] [linear] [multipath] [raid0] [raid6] [raid5] [raid4] [raid10] 
    md127 : active (auto-read-only) raid1 sda2[1] nvme0n1p2[0]
          67042304 blocks super 1.2 [2/2] [UU]
          
    unused devices: <none>

Here we can see that /dev/md127 is a raid1 device made out of the partitions /dev/sda2 and /dev/nvme0n1p2. 

Before trying to remove the mdraid array, we first need to make sure the mdadm tool is installed:
    
    apt install --yes mdadm

Then we can stop the mdraid array:

    mdadm --stop /dev/md127

...and is should report the array has stopped:

    mdadm: stopped /dev/md127

You can confirm this with "ls -l /dev/disk/by-id" again if you want to. Now that the array is stopped, we can destroy it on each of the partitions. For convenience we can just use the /dev/sdaX style names from /proc/mdstat:

    mdadm --zero-superblock --force /dev/sda2
    mdadm --zero-superblock --force /dev/nvme0n1p2

You can check the result of this in /proc/mdstat again if you want to.

Now we have dealt with swap and mdraid, we can use the sgdisk command to wipe the partition tables on the disks:

    sgdisk --zap-all $disk1
    sgdisk --zap-all $disk2

This should report that the partitions have been destroyed:

    root@debian:/home/user# sgdisk --zap-all $disk1
    sgdisk --zap-all $disk2
    GPT data structures destroyed! You may now partition the disk using fdisk or other utilities.
    GPT data structures destroyed! You may now partition the disk using fdisk or other utilities.

Now we can create a new EFI partition on each of the disks. We do this with the following sgdisk commands:

    sgdisk -n1:1M:+512M -t1:EF00 -c 1:"EFI-0-SATA" $disk1
    sgdisk -n1:1M:+512M -t1:EF00 -c 1:"EFI-1-NVMe" $disk2

The various parts of the sgdisk commands are:
part             | meaning
-----------------|---------------------------------
-n1:1M:+512M     | Create a new partition, with partition number 1, starting at an offset of 1 mebibyte from the start of the drive, and that ends 512 mebibytes after the start of the partition (i.e. size of the partition is 512 mebibytes)
-t1:EF00         | Set the GPT partition type of partition 1 to "EFI System Partition" (EF00 is the sgdisk code for this type)
-c1:"name"       | Change the Partition Name of partition 1
$diskX           | The disk to perform the operations on. 

The names used here are chosen to make it easy to understand the purpose of the partition, and also to identify the physical drive the partition is on. These are EFI System Partitions, so the names start with EFI-0 and EFI-1 respectively. The last part of the name, SATA or NVMe, is intended to make it easy to find the physical drive that the partition is on. When looking inside the computer case, the most obvious difference between the two drives is that one is a 2.5" SATA drive and the other is an M.2 NVMe drive on a PCIe adapter card. If both drives were of the same type, it would make more sense to use another obvious feature like the brand name on the label (here Kingston or Samsung), or if the drives were the same make and model, you could use the last 4 digits of the serial number instead (124A or 5366 for these two drives).

The sgdisk commands give some warnings about the empty partition table that we were left with after the "sgdisk --zap-all command, but these can be ignored:

    Warning: Partition table header claims that the size of partition table
    entries is 0 bytes, but this program  supports only 128-byte entries.
    Adjusting accordingly, but partition table may be garbage.
    Warning: Partition table header claims that the size of partition table
    entries is 0 bytes, but this program  supports only 128-byte entries.
    Adjusting accordingly, but partition table may be garbage.
    Creating new GPT entries in memory.
    Setting name!
    partNum is 0
    The operation has completed successfully.
    Warning: Partition table header claims that the size of partition table
    entries is 0 bytes, but this program  supports only 128-byte entries.
    Adjusting accordingly, but partition table may be garbage.
    Warning: Partition table header claims that the size of partition table
    entries is 0 bytes, but this program  supports only 128-byte entries.
    Adjusting accordingly, but partition table may be garbage.
    Creating new GPT entries in memory.
    Setting name!
    partNum is 0
    The operation has completed successfully.
    
If you want, you can see the named partitions in /dev/disk/by-partlabel
    
    root@debian:/home/user# ls -l /dev/disk/by-partlabel
    total 0
    lrwxrwxrwx 1 root root 10 Jul 12 04:41 EFI-0-SATA -> ../../sda1
    lrwxrwxrwx 1 root root 15 Jul 12 04:37 EFI-1-NVMe -> ../../nvme0n1p1

</details>    

<details open>
<summary>
<h3>1.2 Install ZFSBootMenu onto the EFI partition(s)</h3>
</summary>

Once you have your EFI System partitions set up, you can install a pre-built ZFSBootManager EFI executable on to them. Launch a web browser from the live environment desktop, and go to [https://github.com/zbm-dev/zfsbootmenu/releases](https://github.com/zbm-dev/zfsbootmenu/releases) and scroll down to the "Assets" section to choose the binary file you want to use - In most cases this will be the "release vmlinuz x86_64" one, which at the time of writing is "zfsbootmenu-release-vmlinuz-x86_64-v2.0.0.EFI". Click on the link to save the file. 

Optionally, there are instructions on how to verify the checksum of the downloaded file available at [https://github.com/zbm-dev/zfsbootmenu#signature-verification-and-prebuilt-efi-executables](https://github.com/zbm-dev/zfsbootmenu#signature-verification-and-prebuilt-efi-executables) that include instructions for validating the cryptographic signature of the checksum file. However depending on your comfort level with this sort of thing you might not want to bother verifying the download, given that a) this is supposed to be a beginner's tutorial and b) the GPG root of trust is a file on the same Github account that we downloaded the binary EFI image from, so if the EFI image has been compromised, we shouldn't be trusting the GPG key either. 

Now we need to create FAT32 filesystems on the EFI partitions that we created above. To do this we need the mkdosfs command which in the case of Debian 11 is already on the live USB, but if you are using a different live environment you may need to install it - the package you will need is probably called something like "dosfstools". The commands for our test machine are:

    mkdosfs -F 32 -s 1 -n EFI /dev/disk/by-partlabel/EFI-0-SATA        
    mkdosfs -F 32 -s 1 -n EFI /dev/disk/by-partlabel/EFI-1-NVMe       
    
The various parts of the mkdosfs commands are:
part                            | meaning
--------------------------------|---------------------------------
-F 32                           | Create a 32-bit File Allocation Table filesystem
-s 1                            | Use 1 sector per cluster
-n EFI                          | Set the volume name of the filesystem to "EFI"
/dev/disk/by-partlabel/EFI-...  | The partition to create the new filesystem on

The mkdosfs commands should report that the filesystem creation was successful:

    mkfs.fat 4.2 (2021-01-31)
    mkfs.fat 4.2 (2021-01-31)    

Now we can make some temporary directories and mount the new filesystems to them:

    mkdir /tmp/efi0
    mkdir /tmp/efi1

    mount /dev/disk/by-partlabel/EFI-0-SATA /tmp/efi0
    mount /dev/disk/by-partlabel/EFI-1-NVMe /tmp/efi1

Then we can copy the EFI executable we downloaded onto the EFI filesystems:

    cp /home/user/Downloads/zfsbootmenu-release-vmlinuz-x86_64-v2.0.0.EFI /tmp/efi0/
    cp /home/user/Downloads/zfsbootmenu-release-vmlinuz-x86_64-v2.0.0.EFI /tmp/efi1/

</details>    

<details open>
<summary>
<h3>1.3 Registering the ZFSBootLoader EFI executable with the computers firmware</h3>
</summary>

Now that we have our EFI partitions with ZFSBootLoader, we need to register them with the computer's firmware. To do this we need to install the efibootmgr utility. On Debian 11 the command to do this is:

    apt install efibootmgr

Before we register any new EFI boot options with the computer's firmware, we should check to see what old options are already registered and remove any that we don't need. Running efibootmgr with no arguments will show a list of already configured EFI boot options and the order in which the computer will try them at startup:

    efibootmgr

At this point, you might see an error if the computer has been booted in Legacy (MBR) mode:

    EFI variables are not supported on this system.

If this is the case, you will need to restart your computer and change the boot settings in BIOS. You do this by pressing a key as soon as your computer starts - often the screen will have a startup message telling you what key to press, but sometimes it just displays a logo and you will need to do a web search to find out which key it is - often it's the [delete] key on Dell or Asus machines, the [Enter] and then [F1] key on Lenovo, or the [F10] on HP, and so on. Different computers have different BIOS system setting menus, so you will have to figure out where the boot settings are and then look for "EFI boot" options, and confirm they are enabled. If there are no EFI settings at all and you have a very old machine, then your computer may not support EFI boot and you will have to consult a different guide on how to set up MBR boot with ZFSBootMenu instead. You can also do a web search for your computer's user manual if you are unsure about the BIOS setting menus or whether EFI boot is supported.

This test machine has been booted in EFI mode, so instead of an error message, we see the list of existing boot options:

    root@debian:/home/user# efibootmgr
    BootCurrent: 0013
    Timeout: 1 seconds
    BootOrder: 0013,0012,000B,0014,0009,0001,0008
    Boot0001  ubuntu
    Boot0008  Generic Usb Device
    Boot0009  CD/DVD Device
    Boot000B  Samsung SSD 870 EVO 1TB
    Boot0012  KINGSTON SNVS1000GB
    Boot0013* UEFI: SanDisk, Partition 1
    Boot0014  SanDisk

here we can see that we have seven existing boot options, with hexadecimal id numbers 1,8,9,B,12,13, and 14. The "BootCurrent" value of 13 shows that we are currently booted from option Boot0013, which is "UEFI: SanDisk, Partition 1". There are a few entries in that list that we want to keep, namely "Generic Usb Device", "CD/DVD DEvice", and of course the option we are booted into. Everything else on that list is from previous installs of different operating systems, and we should remove them. We remove the first entry using the EFIBootManager "-B" option:

    efibootmgr -b 1 -B

The  parts of the efibootmgr command are:
part                            | meaning
--------------------------------|---------------------------------
-b 1                            | apply the change to boot option #1
-B                              | the change to apply is to remove the boot option (I don't know why this isn't -R, but anyway...)

This will remove the first boot option and re-display the list:

    root@debian:/home/user# efibootmgr -b 1 -B
    BootCurrent: 0013
    Timeout: 1 seconds
    BootOrder: 0013,0012,000B,0014,0009,0008
    Boot0008  Generic Usb Device
    Boot0009  CD/DVD Device
    Boot000B  Samsung SSD 870 EVO 1TB
    Boot0012  KINGSTON SNVS1000GB
    Boot0013* UEFI: SanDisk, Partition 1
    Boot0014  SanDisk

We can then remove the other options we don't want:

    efibootmgr -b B -B
    efibootmgr -b 12 -B
    efibootmgr -b 14 -B

And we will then be left with just the 3 existing options we want to preserve:

    root@debian:/home/user# efibootmgr -b 14 -B
    BootCurrent: 0013
    Timeout: 1 seconds
    BootOrder: 0013,0009,0008
    Boot0008  Generic Usb Device
    Boot0009  CD/DVD Device
    Boot0013* UEFI: SanDisk, Partition 1

Now we can add our new EFI partitions. We are going to identify them to the efibootmgr command using their current /dev/sd* and /dev/nvme* names, so let's look at the partlabel list to refresh our memory:

    ls -l /dev/disk/by-partlabel

We can see that the two drives we need are /dev/sda and /dev/nvme0n1, and the the EFI partition is p1 on both of them:

    lrwxrwxrwx 1 root root 10 Jul 17 21:24 EFI-0-SATA -> ../../sda1
    lrwxrwxrwx 1 root root 15 Jul 17 21:24 EFI-1-NVMe -> ../../nvme0n1p1

Therefore the commands to register our partitons with the computer's firmware are:

    efibootmgr -c -d /dev/sda -p 1 -L "ZFSBootMenu (SATA)" -l \\zfsbootmenu-release-vmlinuz-x86_64-v2.0.0.EFI
    efibootmgr -c -d /dev/nvme0n1 -p 1 -L "ZFSBootMenu (NVMe)" -l \\zfsbootmenu-release-vmlinuz-x86_64-v2.0.0.EFI


The  parts of these efibootmgr commands are:
part                            | meaning
--------------------------------|---------------------------------
-c                              | create a new boot option
-d [device]                     | the new boot option should refer to a partition on the named device
-p 1                            | the new boot option should refer to the first partition on the device
-L "option name"                | the boot option should be displayed with this name in the BIOS boot menu and the efibootmgr list
-l [dos path to EFI executable] | the firmware should look for the EFI bootloader exectuable under this dos path on the named device and partition ("\\\\" because we are running this command in bash and backslash characters need to be escaped)

On our test machine, we can see that the new boot options have been created with ids 0 and 1, and that the BootOrder lists them as the first two options that the firmware will try to boot from on startup:

    BootCurrent: 0013
    Timeout: 1 seconds
    BootOrder: 0001,0000,0013,0009,0008
    Boot0000* ZFSBootMenu (SATA)
    Boot0001* ZFSBootMenu (NVMe)
    Boot0008  Generic Usb Device
    Boot0009  CD/DVD Device
    Boot0013* UEFI: SanDisk, Partition 1

This is not a good idea. If at some future point we want to boot from a live USB (option Boot0008) again or from a DVD (option Boot0009), then just inserting the USB of DVD would not be enough, since these options are at the end of the BootOrder list and the computer would boot to one of our new options before getting to them. To fix this, we can change the BootOrder so that the computer will try the ZFSBootMenu EFI partitions only after trying removable media. The efibootmgr command for this is:

    efibootmgr -o 8,13,9,0,1

The  parts of the efibootmgr command are:
part                            | meaning
--------------------------------|---------------------------------
-o id,id,id,id...               | Change the BootOrder to be the provided string of comma separated ids, in the order provided.

This corrects the BootOrder:

    root@debian:/home/user# efibootmgr -o 8,13,9,0,1
    BootCurrent: 0013
    Timeout: 1 seconds
    BootOrder: 0008,0013,0009,0000,0001
    Boot0000* ZFSBootMenu (SATA)
    Boot0001* ZFSBootMenu (NVMe)
    Boot0008  Generic Usb Device
    Boot0009  CD/DVD Device
    Boot0013* UEFI: SanDisk, Partition 1

</details>    

<details open>
<summary>
<h3>1.4 Next steps</h3>
</summary>

If you are installing ZFSBootMenu to replace another bootloader such as GRUB on a machine that has an existing Root-on-ZFS environment, then the process is now complete. You should be able to reboot the machine and it should display the ZFSBootMenu, allowing you to select a ZFS environment or snapshot to boot into.

If however you are perforing a clean install on a new machine, continue with sections 2 and 3 below.

</details>    
</details>

<details open><summary><h2>2. Creating a ZPool and Datasets for Root-on-ZFS installation.</h2></summary>

When ZFSBootMenu starts, it will find any ZFS datasets with a mountpoint of / that also contain a Linux installation, and will present you with a menu to select between them. For this to work on a new machine, you of course need to create a ZFS dataset (which is described in this section 2) and then install a Linux environment onto it (which is described in section 3 below).


<details open><summary><h3>2.1 Creating a ZPool</h3></summary>

The ZPool for your root dataset can be as simple or as complex as you like. Presumably anyone reading this guide is doing so because they are already familiar with ZFS and would now like to "ZFS all the things" by putting their root filesystem on ZFS and using ZFSBootMenu to take full advantage of it capabilites for snapshots, rollbacks, and clones. This means that you may already have a clear vision for how you would like to partition your various storage devices and arrange them into VDEVs and allocate cache, log, and special devices. This section of the guide shows how to set up a single-mirror pool while leaving some space for swap, but don't be restricted by this - if you know what you would like your ZPool to look like on your particular hardware, then go for it - and you can probably just skip this section alltogether and go to section 2.2 below for a discussion of filesystem and dataset layout for Root-on-ZFS with ZFSBootMenu.

This test machine has 32 GiB of RAM, and we would therefore like to reserve 64 GiB (i.e. 65536 MiB) of each disk for use as mirrored swap. We would also like to follow the ZFS convention of leaving another 8 MiB free at the end of each disk to allow for any size difference when replacing a failed drive with an obstentiably "same sized" one that turns out not to be quite exactly the same size after all. Apart from these 65544 MiB and the 512 MiB we used for the EFI partitions, we would like to use the entire rest of each disk for our ZPool.

The sgdisk commands to create the partitions for the ZPool are:

    sgdisk -n2:0:-65544M -t2:BF00 -c 2:"Root-0-SATA" $disk1
    sgdisk -n2:0:-65544M -t2:BF00 -c 2:"Root-1-NVMe" $disk2

The various parts of the sgdisk commands are:
part             | meaning
-----------------|---------------------------------
-n2:0:-65544M    | Create a new partition, with partition number 2, starting immediately after the end of the last partition that is already on the drive, and that ends 65544 mebibytes before the end of the drive (i.e. use all the remaining free space except for 65544 MiB)
-t2:BF00         | Set the GPT partition type of partition 2 to "Solaris Root" (ZFS was originally for Solaris, and there is no linux specific code for ZFS partitions. BF00 is the sgdisk code for this type)
-c2:"name"       | Change the Partition Name of partition 2
$diskX           | The disk to perform the operations on. 

This time we are not operating on an empty partition table, so sgdisk should complete the operations without any warnings:

    Setting name!
    partNum is 1
    The operation has completed successfully.
    Setting name!
    partNum is 1
    The operation has completed successfully.

Once again you can check the result in /dev/disk/by-partlabel if you want:

    root@debian:/home/user# ls -l /dev/disk/by-partlabel/
    total 0
    lrwxrwxrwx 1 root root 10 Jul 12 04:50 EFI-0-SATA -> ../../sda1
    lrwxrwxrwx 1 root root 15 Jul 12 04:52 EFI-1-NVMe -> ../../nvme0n1p1
    lrwxrwxrwx 1 root root 10 Jul 12 04:50 Root-0-SATA -> ../../sda2
    lrwxrwxrwx 1 root root 15 Jul 12 04:52 Root-1-NVMe -> ../../nvme0n1p2

Now we can create the zpool on the new partitions:

    zpool create \
        -o ashift=12 \
        -o autotrim=on \
        -O encryption=on -O keylocation=prompt -O keyformat=passphrase \
        -O acltype=posixacl -O xattr=sa -O dnodesize=auto \
        -O compression=zstd \
        -O normalization=formD \
        -O atime=off \
        -O canmount=off -O mountpoint=/ -R /mnt \
        rpool \
            mirror \
                /dev/disk/by-partlabel/Root-0-SATA \
                /dev/disk/by-partlabel/Root-1-NVMe

The various parts of this zpool command are:
part                               | meaning
-----------------------------------|---------------------------------
create                             | Create a new zpool
-o ashift=12                       | Set the block size the pool will use to be 4KiB. This is the best value for almost all modern drives. Older SSDs may perform better with ashift=13, but that is not the case with newer ones that are better optimized for 4K operations. Note this uses the lowercase -o switch, meaning the property is applied to the pool itself.
-o autotrim=on                     | The pool should regularly issue automatic "Trim" commands to it's SSDs. Note this uses the lowercase -o switch, meaning the property is applied to the pool itself.
-O encryption=on                   | By default, datasets on this pool should have ZFS native encryption enabled. Omit this if you do not want zfs native encryption. Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.               
-O keylocation=prompt              | By default, datasets in this pool that have ZFS native encryption enabled should obtain their encryption/decryption key by prompting the user to type in the encryption key. Omit this if you do not want zfs native encryption. Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.
-O keyformat=passphrase            | By default, datasets in this pool that have ZFS native encryption enabled will treat their encryption key as a passphrase. This means that it must be between 8 and 512 bytes long and will be processed through PBKDF2 before being used to encrypt or decrypt data. Omit this if you do not want zfs native encryption. Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.
-O acltype=posixacl                | By default, datasets in this pool should use Linux POSIX ACLs. Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.
-O xattr=sa                        | By default, datasets in this pool should use System attribute based extended attributes. This is the most performant way to handle extended attributes on files in a ZFS filessytem. Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.
-O dnodesize=auto                  | By default, datasets in this pool should allow ZFS to automatically determine the best size for dnodes in the dataset. Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.
-O compression=zstd                | By default, datasets in this pool should use zstd compression. Consider changing this to compression=lz4 if you think most of your datasets will mostly have uncompressable data such as video or audio files, since lz4 is much quicker to give up trying to compress uncompressible files. Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.
-O normalization=formD             | By default, datasets in this pool should only accept UTF-8 characters in file names, and should normalise filenames using the UTF formD method when comparing filenames. Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.
-O atime=off                       | By default, datasets in this pool should not record the last access time of each file every time it is read. This prevents the drives from having to make a write operation to update the file's atime whenever a read operation is performed, thus reducing the amount of I/O. Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.
-O canmount=off                    | By default, datasets in this pool should not be able to be mounted, and should not be mounted by "zfs mount -a". Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.
-O mountpoint=/                    | By default, datasets in this pool should be created with a mountpoint of /. Note that this uses the uppercase -O switch, meaning the property is not applied to the pool but rather is a default value for datasets created in this pool.
-R /mnt                            | The new zpool should be created with a temporary altroot of /mnt, and without a zfs cachefile (so the altroot is no remembered by zfs next time the pool is imported).
rpool                              | The name of the new zpool should be "rpool", and the parts that follow are the definition of the VDEVs in the pool.
mirror                             | The first (and in this case only) VDEV in the pool is a mirror VDEV, and the parts that follow this keyword are the names of the block devices that should make up this mirror VDEV.
/dev/disk/by-partlabel/Root-0-SATA | The first block device in this Mirror VDEV should be this partition that we created earlier.
/dev/disk/by-partlabel/Root-1-NVMe | The second block device in this Mirror VDEV should be this other partition that we created earlier.


We give the pool a mountpoint of / , but use -R option to set a temporary altroot so that it does not overlay our current root filesystem with a new empty filesystem when the pool is created. If you run this zpool create command and suddenly find that none of your shell commands work any more, it's probably because you left out the -R option, and you will therefore need to reboot and reinstall ZFS in the live USB environment and create your diskname variables again, and then "zpool import" your new pool, remembering to use the -R option this time! You can then continue from this point, as all of the partitioning you did above will have been persisted to your drives.

Note: Since the live USB environment does not preserve any changes across reboots, if you do reboot you will then have to re-import your zpool with "zpool import -f -R /mnt rpool" before continuing with this guide.

Running the zpool create with the options above, we receive prompts for a password to encrypt the pool's root dataset, and for a password confirmation:

    Enter new passphrase:
    Re-enter new passphrase:
    root@debian:/home/user# 

zpool list now shows our new pool:

    root@debian:/home/user# zpool list
    NAME    SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
    rpool   864G   564K   864G        -         -     0%     0%  1.00x    ONLINE  /mnt


</details>    

<details open><summary><h3>2.2 Creating datasets</h3></summary>

The main benefit of ZFSBootMenu is the ability to boot into previous or alternative versions of your linux installation. ZFSBootMenu does this by selecting a particular dataset or snapshot to mount at / and boot from. Because of this, it's important that all the different directories that together make up a Linux installation are all stored on the same dataset or snapshot, so that it is not possible to create a situation where different parts of the Linux installation have been read from from different snapshots or datasets, and are incompatible. 

For similar reasons, there are some things that should not change regardless of which snapshot or dataset you boot from, such as the system logs and your home directory. These should be on separate datasets, so that even if you have to "roll back" to an earlier version of your Linux installation, you do not lose any data.

For this test machine, the datasets we are going to create are:

dataset           | mountpoint    | canmount         |  purpose
------------------|---------------|------------------|-----------------------------------
rpool             | /             | off              | This dataset was implicitly created when we created the pool. It cannot be mounted and we don't store anything directly in it, however it serves as an encryption root, allowing us to unlock all our datasets at boot time. It's also useful as a recursive replication target.
rpool/debian      | /             | noauto           | This is our "Linux installation". It's set to canmount=noauto in case we want to have other linux installations on the same pool, and allow ZFSBootMenu to select between them.
rpool/home        | /home         | on               | User home directories. Having these in a separate dataset means that we can switch between different Linux environments or roll back to a previous version of an environment without losing any of our user data.
rpool/home/root   | /root         | on               | Home directory for root user. Mounted at /root but exists as a dataset under rpool/home so that it can be managed / backed up / replicated along with other home directories.
rpool/var         | /var          | off              | Dataset that holds directories with variable data, such as logs, mail, print jobs etc. It cannot be mounted directly and we don't store anything directly in it, however it allows us to manage all of it's subdirectories together in terms of setting ZFS properties, replication, etc. 
rpool/var/lib     | /var/lib      | off              | Dataset that holds directories with application state information. It cannot be mounted directly and we don't store anything directly in it, however it allows us to manage all of it's subdirectories together in terms of setting ZFS properties, replication, etc. 
rpool/var/cache   | /var/cache    | on               | Dataset that holds directories with cache data, allowing them to be managed separately from other parts of /var
rpool/var/log     | /var/log      | on               | Dataset that holds directories with log data, allowing them to be managed separately from other parts of /var
rpool/var/mail    | /var/mail     | on               | Dataset that holds directories with mail data, allowing them to be managed separately from other parts of /var
rpool/var/spool   | /var/spool    | on               | Dataset that holds directories with printer and other spool data, allowing them to be managed separately from other parts of /var
rpool/var/tmp     | /var/tmp      | on               | Dataset that holds directories with temporary application data, allowing them to be managed separately from other parts of /var

The commands to create these datasets are:

    zfs create -o mountpoint=/ -o canmount=off  rpool/debian
    zfs create                                  rpool/home
    zfs create -o mountpoint=/root              rpool/home/root
    zfs create -o canmount=off                  rpool/var
    zfs create -o canmount=off                  rpool/var/lib
    zfs create                                  rpool/var/log
    zfs create                                  rpool/var/spool
    zfs create                                  rpool/var/mail
    zfs create                                  rpool/var/cache
    zfs create                                  rpool/var/tmp

These commands should return silently without error. We can then list our new datasets:

    root@debian:/home/user# zfs list
    NAME              USED  AVAIL     REFER  MOUNTPOINT
    rpool            3.32M   837G      192K  /mnt
    rpool/debian      192K   837G      192K  /mnt
    rpool/home        384K   837G      192K  /mnt/home
    rpool/home/root   192K   837G      192K  /mnt/root
    rpool/var        1.31M   837G      192K  /mnt/var
    rpool/var/cache   192K   837G      192K  /mnt/var/cache
    rpool/var/lib     192K   837G      192K  /mnt/var/lib
    rpool/var/log     192K   837G      192K  /mnt/var/log
    rpool/var/mail    192K   837G      192K  /mnt/var/mail
    rpool/var/spool   192K   837G      192K  /mnt/var/spool
    rpool/var/tmp     192K   837G      192K  /mnt/var/tmp

The mountpoints shown are all under /mnt, due to the -R /mnt flag that we used when creating the pool. This will go away when we reboot or re-import the pool, and the mountpoints will be directly under /

Note: If you need to reboot after creating these datasets, then you will need to mount them once the live USB environment has started and you have installed the ZFS packages and imported rpool. If you have used ZFS native encryption as shown above, then you will need to run "zfs load-key rpool" before mounting, and then mount the datasets in order with "zfs mount rpool" and "zfs mount -a".

We also need to secure the /root directory. It's currently mounted at /mnt/root due to the -R /mnt option we used when running zpool create:

    chmod 700 /mnt/root

When we install our Linux environment in section 3 below, any system directories other than the home and var ones listed above will end up on the rpool/debian dataset. This means that if we take a snapshot of rpool/debian and then later use ZFSBootMenu to boot from that snapshot, all of those system directories will come from the same snapshot and will be consistent with each other.

</details>

</details>    

<details open><summary><h2>3. Installing a linux environment on the dataset</h2></summary>

Before installing a Linux environment, all datasets that the environment should go onto must be mounted under a temporary non-root mountpoint.
For the rest of this section, it's assumed the temporary mountpoint is /mnt. If you have just created a zpool and dataset by following section, then you will already have rpool/debian mounted at /mnt as well as rpool/home mounted under /mnt/home , rpool/var/log mounted at /mnt/var/log , and so on. If instead you are working with different datasets, ensure that they are correctly mounted under /mnt before proceeding with this section.

<details open><summary><h3>3.1 Installing the operating system files onto the datasets</h3></summary>

There are a number of ways to copy operating system files onto the datasets we have created. You could just copy them across from an existing Linux environment, or even from the Live USB environment itself. Alternatively, you can use a tool provided by your distribution to copy a minimal linux installation from their servers over the network. This produces a clean minimalist system, and we are going to do this on the test machine using the "debootstrap" command, which we have already installed on the Live USB envronment using apt in section 0.2.2 above.

Before we do this however, we need to create an in-memory temporary file system for the new environment under /mnt/run . The commands to do this are:

    mkdir /mnt/run
    mount -t tmpfs tmpfs /mnt/run
    mkdir /mnt/run/lock

These commands should return silently without error.

The mkdir commands should be self explanatory. The parts of the mount command are:

part                               | meaning
-----------------------------------|---------------------------------
-t tmpfs                           | The type of filesystem being mounted is an in-memory temp filesystem
tmpfs                              | Make a new in-memory tmpfs filesystem for this mount
/mnt/run                           | Mount the new tmpfs filesystem at /mnt/run

Now we can use the debootstrap command to copy the debian operating system files onto the filesystems we have mounted below /mnt :

    debootstrap bullseye /mnt

This produces a long list of output:

    root@debian:/home/user# debootstrap bullseye /mnt
    I: Target architecture can be executed
    I: Retrieving InRelease 
    I: Checking Release signature
    I: Valid Release signature (key id A4285295FC7B1A81600062A9605C66F00D6C9793)
    I: Retrieving Packages 
    I: Validating Packages 
    . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 
    I: Unpacking the base system...
    . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 
    I: Configuring tasksel-data...
    I: Configuring tasksel...
    I: Configuring libc-bin...
    I: Base system installed successfully.

The last line of which should inform us that the system has been installed.

After the base system has been copied in, we should create a zpool cache for new environment so that it knows it is supposed to mount rpool when it starts up. We do this by defining a zpool cache for the Live USB environment in order to create the cachefile, and then copying it across to the new environment:

    zpool set cachefile=/etc/zfs/zpool.cache rpool
    mkdir /mnt/etc/zfs
    cp /etc/zfs/zpool.cache /mnt/etc/zfs/


</details>    

<details open><summary><h3>3.2 Configuring the new environment</h3></summary>

Now that we have copied in the files for our new Linux environment, we need to configure it. In order to do this, we need to "change root", or "chroot", in our terminal session, so that it can only see the contents of /mnt, and thinks that /mnt is it's root directory. Any commands we then run that alter files will silently prepend "/mnt" to the front of the filename, allowing us to configure the new environment under /mnt just as if we were working on a filesystem mounted at / instead.

Before we do this though, we need to make sure that we will still have access to the Live USB's virtual filesystems /dev, /proc, and /sys once we have performed the chroot, so that our terminal will continue to work and so we can run all the configuation commands that we need to. We can do this by doing a "remount bind" of these directories so that they become accessible from under /mnt as well as in their original location:

    mount --rbind /dev  /mnt/dev
    mount --rbind /proc /mnt/proc
    mount --rbind /sys  /mnt/sys

The --rbind flag tells mount that it should mirror the first directory given (/dev, /proc, or /sys) to also be accessible under the second path (/mnt/dev, /mnt/proc, or /mnt/sys respectively).

Now we can chroot into /mnt and continue with our configuration:

    chroot /mnt /usr/bin/env bash --login

The parts of the chroot command are:    

part                               | meaning
-----------------------------------|---------------------------------
/mnt                               | switch the root of this session to /mnt instead of /, so that /mnt becomes our new / 
/usr/bin/env bash --login          | once the root has been changes, apply the environment from /mnt/usr/bin/env (which is now addressed as just /usr/bin/env) to our session, and start a new bash shell with full login

Once the chroot has run, we can see from the change in our bash prompt that we are in the / directory of the new environment (which is our new filesystem that we mounted at /mnt in the Live USB environment):

    root@debian:/home/user# chroot /mnt /usr/bin/env bash --login
    root@debian:/#


<details open><summary><h4>3.2.1 Configuring the hostname</h4></summary>

We are going to set the hostname of the test machine to "test-machine". Use your own hostname instead when configuring your system.

    hostname test-machine
    hostname > /etc/hostname

These commands should return silently without error.

Next, we edit the file /etc/hosts and change the line for 127.0.0.1 to have our hostname as well:

    127.0.0.1       localhost test-machine
    ::1             localhost ip6-localhost ip6-loopback
    ff02::1         ip6-allnodes
    ff02::2         ip6-allrouters

</details>    

<details open><summary><h4>3.2.2 Configure the network interface</h4></summary>

The first thing to do is to identify the network interface that we want to configure. We can list our network interfaces with the "ip a" command:

    root@debian:/# ip a
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
           valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host 
           valid_lft forever preferred_lft forever
    2: ens2f0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether 3c:a8:2a:e4:a5:68 brd ff:ff:ff:ff:ff:ff
        altname enp2s0f0
    3: ens2f1: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether 3c:a8:2a:e4:a5:69 brd ff:ff:ff:ff:ff:ff
        altname enp2s0f1
    4: ens2f2: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether 3c:a8:2a:e4:a5:6a brd ff:ff:ff:ff:ff:ff
        altname enp2s0f2
    5: ens2f3: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether 3c:a8:2a:e4:a5:6b brd ff:ff:ff:ff:ff:ff
        altname enp2s0f3
    6: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
        link/ether 4c:cc:6a:32:40:00 brd ff:ff:ff:ff:ff:ff
        altname enp0s31f6
        inet 10.0.0.192/24 brd 10.0.0.255 scope global dynamic noprefixroute eno1
           valid_lft 376sec preferred_lft 376sec
        inet6 fe80::fc9d:432b:ed59:f633/64 scope link noprefixroute 
           valid_lft forever preferred_lft forever

Here we can see that our test machine has five physical interfaces, only one of which (number 6, or eno1), is connected to a cable, and this is the one that the Live USB envionment has assigned an IP address to and is using for it's networking. This is the one we want to configure for our new environment also. Since Debian is a Systemd based distribution, to configure this interface we need to create a file for it in the /etc/network/interfaces.d directory, which in this case would be /etc/network/interfaces.d/eno1 . We are going to edit this file to configure the interface for DHCP - you should change this if you want a static IP or some other configuration:

The contents of /etc/network/interfaces.d/eno1 on our test machine are:

    auto eno1
    iface eno1 inet dhcp


</details>    

<details open><summary><h4>3.2.3 Configure package sources</h4></summary>

We need to give the new environment a full list of package sources that includes "contrib" packages, so that it will be able to access ZFS updates. We do this by editing /etc/apt/sources.list. If you also want your system to be able to install non-free packages, then you can also add " non-free " wherever you "config" in the file listing below. 

We also want to include the backports repository so that we can have the latest available version of ZFS.

The contents of /etc/apt/sources.list on our test machine are:

    deb http://deb.debian.org/debian bullseye main contrib
    deb-src http://deb.debian.org/debian bullseye main contrib
    
    deb http://deb.debian.org/debian-security bullseye-security main contrib
    deb-src http://deb.debian.org/debian-security bullseye-security main contrib
    
    deb http://deb.debian.org/debian bullseye-updates main contrib
    deb-src http://deb.debian.org/debian bullseye-updates main contrib

    deb http://deb.debian.org/debian bullseye-backports main contrib
    deb-src http://deb.debian.org/debian bullseye-backports main contrib



</details>    

<details open><summary><h4>3.2.4 Configure system environment</h3></summary>

For historic reasons, some programs look for mount information in a file called /etc/mtab . These days this file should just be a symlink to the kernal mount information that is exposed in /proc/self/mounts , however this was not set up by debootstrap, so we need to do it manually:

    ln -s /proc/self/mounts /etc/mtab

We should also set up our console and locales. First we install the packages needed:

    apt update
    apt install --yes console-setup locales

This will prompt you to select an encoding for the console. If you don't have a particular encoding that you want to use, then the default of UTF-8 should be fine.

Then we can configure various aspects of our system. When selecting the locales for the system, you should always make sure that you include "en_US.UTF-8" along with any other locales you select:

    dpkg-reconfigure locales tzdata keyboard-configuration console-setup

This will prompt you to select various options for locale, timzone, and console. Default values are generally OK if you are unsure.

</details>    

<details open><summary><h4>3.2.5 Install ZFS in the new system</h4></summary>

We need the new system to support ZFS as well. On our test machine we want to use the backports repository so that we can have the latest version of ZFS, so we include the "-t bullseye-backports" flag in the apt install command. Don't bother with that flag if you choose not to use backports.

    apt install -t bullseye-backports --yes dpkg-dev linux-headers-generic linux-image-generic
    apt install -t bullseye-backports --yes zfs-initramfs
    echo REMAKE_INITRD=yes > /etc/dkms/zfs.conf

You can ignore messages ERROR: Couldn't resolve device or WARNING: Couldn't determine root device. cryptsetup does not support ZFS.

</details>    

<details open><summary><h4>3.2.6 (Optional) Set a root password</h4></summary>

If you want to be able to log in to the new machine as root, you will need to set a root password. Since we are currently the root user, we can do this just with the passwd command:

    passwd

This will prompt you for a password and password confirmation.

</details>    

<details open><summary><h4>3.2.7 Create a user account</h4></summary>

We should create a user account for the system so that we aren't running everything as root. For the test machine, we are going to create a user called "testuser".

First we need to create a separate dataset for the user's home directory, so that it can be managed separately from other users:

    zfs create rpool/home/testuser

Because rpool/home has a mountpoint of /home, the new dataset will be mounted at /home/testuser once we have created it.    

Then we can add the user:

    adduser testuser

Because the new dataset is already mounted at /home/testuser, this command gives an error message that the new user's home directory already exists, and does not set it up:

    root@test-machine:~# adduser testuser
    Adding user `testuser' ...
    Adding new group `testuser' (1000) ...
    Adding new user `testuser' (1000) with group `testuser' ...
    The home directory `/home/testuser' already exists.  Not copying from `/etc/skel'.
    adduser: Warning: The home directory `/home/testuser' does not belong to the user you are currently creating.

It then prompts us for the user's password. Enter a password and confirm it:

    New password: 
    Retype new password: 
    passwd: password updated successfully

It then prompts us for informtion about the user. Enter a full name, and just press Enter to leave the rest of the fields blank and confirm your choices:

    Changing the user information for testuser
    Enter the new value, or press ENTER for the default
            Full Name []: test user
            Room Number []: 
            Work Phone []: 
            Home Phone []: 
            Other []: 
    Is the information correct? [Y/n] y
    root@test-machine:~# 


We now need to configure the user's home directory because it wasn't set up automatically. First we copy in the basic files the user needs:

    cp -a /etc/skel/. /home/testuser

Then we need to change the ownership of the directory and the files we copied into it so that they belong to the new user:

    chown -R testuser:testuser /home/testuser

Lastly we need to add the user to the various groups we will need:

    usermod -a -G audio,cdrom,dip,floppy,netdev,plugdev,sudo,video testuser


</details>    

<details open><summary><h4>3.2.8 Install system and desktop software</h4></summary>

With the basic system configured, we can now install a full set of system software, as well as a graphical desktop environment if you want. 

First we update existing packages via apt:

    apt dist-upgrade --yes

Then we can install a full set of software:

    tasksel --new-install

This will present a menu of options to install. Use the up and down arrow keys and space bar to select options. You should select "standard system utilities", along with any desktop environments you want installed. 
Here we are just using KDE:    

    Choose software to install:       
                                      
       [*] Debian desktop environment 
       [ ] ... GNOME                  
       [ ] ... Xfce                   
       [ ] ... GNOME Flashback        
       [*] ... KDE Plasma             
       [ ] ... Cinnamon               
       [ ] ... MATE                   
       [ ] ... LXDE                   
       [ ] ... LXQt                   
       [ ] web server                 
       [ ] SSH server                 
       [*] standard system utilities 

Press tab to move to the ok button and press enter to install your selections.


</details>    

<details open><summary><h4>3.2.9 (Optional) Use an in-memory tmpfs for /tmp</h4></summary>

It's recommended to use an in-memory tmpfs for /tmp. We can configure Debian to set this up at boot using systemd, by copying the appropriate unit file into /etc/systemd/system and then activating it:

    cp /usr/share/systemd/tmp.mount /etc/systemd/system/
    systemctl enable tmp.mount

</details>    

<details open><summary><h4>3.2.10 (Optional) Install an SSH server</h4></summary>

If you are performing this installation via SSH, or if you just want to have SSH enabled, then you should install an SSH server into the new environment as well:

    apt install --yes openssh-server

You will be able to log in via ssh using the new user that we created in section 3.2.7 above. We already added this user to the sudo group, so you can switch to root with "sudo su" once you are logged in.


</details>    

<details open><summary><h4>3.2.11 (Optional) Configure swap</h4></summary>

If you want to configure swap, you can do so in any of the ways one would normally set up swap on a new machine. On this test machine, we are going to set up encrypted mirrored swap, since that is a good match for it's encrypted mirrored root pool.

When creating the partitions for rpool we left 64GiB free on each disk to use as mirrored swap. Before we can use that space though, we need to create partitions in it. We start by recreating the $diskN convenience variables we were using earlier:

    disk1=/dev/disk/by-id/ata-Samsung_SSD_870_EVO_1TB_S5Y2NF0****124A
    disk2=/dev/disk/by-id/nvme-KINGSTON_SNVS1000GB_50026B76****5366

Next we need to install sgdisk in the new environment:

    apt install -y gdisk 

Now we can create the swap partitions:

    sgdisk -n3:0:+64G -t3:8200 -c 3:"Swap-0-SATA" $disk1
    sgdisk -n3:0:+64G -t3:8200 -c 3:"Swap-1-NVMe" $disk2

The various parts of the sgdisk commands are:
part             | meaning
-----------------|---------------------------------
-n3:0:64G        | Create a new partition, with partition number 3, starting immediately after the end of the last partition that is already on the drive, and that ends 64GiB after the start location.
-t3:8200         | Set the GPT partition type of partition 3 to "Linux Swap" (8200 is the sgdisk code for this type)
-c3:"name"       | Change the Partition Name of partition 3
$diskX           | The disk to perform the operations on. 

We are not operating on an empty partition table, so sgdisk should complete the operations without any warnings:

    Setting name!
    partNum is 2
    Warning: The kernel is still using the old partition table.
    The new table will be used at the next reboot or after you
    run partprobe(8) or kpartx(8)
    The operation has completed successfully.
    Setting name!
    partNum is 2
    Warning: The kernel is still using the old partition table.
    The new table will be used at the next reboot or after you
    run partprobe(8) or kpartx(8)
    The operation has completed successfully.

As per the warnings, we need to run partprobe to see the new partitions. To use the partprobe command, we first have to install the parted package:

    apt install -y parted

Then we can run partprobe

    partprobe


Then we can check the result in /dev/disk/by-partlabel:

    root@test-machine:~# ls -l /dev/disk/by-partlabel/
    total 0
    lrwxrwxrwx 1 root root 10 Aug 26 13:29 EFI-0-SATA -> ../../sda1
    lrwxrwxrwx 1 root root 15 Aug 26 13:29 EFI-1-NVMe -> ../../nvme0n1p1
    lrwxrwxrwx 1 root root 10 Aug 26 13:29 Root-0-SATA -> ../../sda2
    lrwxrwxrwx 1 root root 15 Aug 26 13:29 Root-1-NVMe -> ../../nvme0n1p2
    lrwxrwxrwx 1 root root 10 Aug 26 13:29 Swap-0-SATA -> ../../sda3
    lrwxrwxrwx 1 root root 15 Aug 26 13:29 Swap-1-NVMe -> ../../nvme0n1p3

We want to put our swap on an mdraid1 device so that the machine won't crash if one the drives fails while swap is in use. We use mdraid for instead of ZFS for this because under conditions of high memory pressure, swap can deadlock if it's on ZFS - you can read more about it at https://github.com/openzfs/zfs/issues/7734 if you want to. We also want to be able to encrypt our swap, so that no secrets can be recovered from it by an attacker.

First we install mdraid and cryptsetup:

    apt install --yes cryptsetup mdadm

Cryptsetup gets a bit confused by having ZFS as our root device, and generates a couple of error messages we can ignore:

    cryptsetup: ERROR: Couldn't resolve device rpool/debian
    cryptsetup: WARNING: Couldn't determine root device

We can then create our mirrored raid device:

    mdadm --create /dev/md0 --metadata=1.2 --level=mirror --raid-devices=2 /dev/disk/by-partlabel/Swap-0-SATA /dev/disk/by-partlabel/Swap-1-NVMe

The parts of the mdadm command are:    

part                           | meaning
-------------------------------|---------------------------------    
-create /dev/md0               | Create a new mdraid device called /dev/md0
--metadata=1.2                 | Use the default type of superblock for the array
--level=mirror                 | Create a "mirrored" device, where each disk holds the same information and the array can continue operating even if a disk fails
--raid-devices=2               | Use two block devices in this array
part1 part2                    | use these two partitions as the block devices for the array

The mdadm command should report that the device is started:

    mdadm: array /dev/md0 started.

In order for the system to correctly recognise the new raid1 array as /dev/md0 on startup, we need to add an entry that decribes it to /etc/mdadm.conf . Without this entry, the system would be prone to dynamically giving the array a different /dev/md*** name, which would break references to it. We can do this by querying the details of the array using mdadm and appending the output to the mdadm.conf file:

    mdadm --detail --scan >> /etc/mdadm/mdadm.conf

The parts of this mdadm command are:    

part                           | meaning
-------------------------------|---------------------------------    
--detail                       | Print detail information about each array. This system only has one array, so that is all that will be printed
--scan                         | Scan the config file and /proc/mdstat for information about arrays. In this case we are trying to add the first and only array line into the config file, so this option won't find anything in the config file and all the information will be coming from /proc/mdstat , which describes currently configured arrays.


Now we have our raid1 device, we need to create an encrypted device on top of it. We can do this by appending a line to the file /etc/crypttab:

    echo "swap /dev/md0 /dev/urandom swap,cipher=aes-xts-plain64:sha256,size=512" >> /etc/crypttab

The /etc/crypttab file defines encrypted block devices that are set up when the system boots. The fields in this crypttab line are:

field                                         | meaning
----------------------------------------------|---------------------------------  
swap                                          | The new encrypted device should be called "swap", and will be available as /dev/mapper/swap
/dev/md0                                      | The /dev/md0 array that we created should be the underlying storage for the new encrypted block device
/dev/urandom                                  | The encryption key for the new encrypted block device should be read from /dev/urandom , which means it will be a random string of bytes that can't be created - once the machine is shut down and this key is lost from memory, the encrypted swap contents that are left on the drive cannot be decrypted (which is what we want)
swap,cipher=aes-xts-plain64:sha256,size=512   | Format the new encrypted block device as swap storage. Use the aes-xts-plain64:sha256 cipher. The encryption key should be 512 bytes (so this is how many bytes will be read from /dev/urandom to create the key)

Now that we have defined an encrypted block device, we can specify it as our swap device by appending a line to /etc/fstab:

    echo "/dev/mapper/swap none swap defaults 0 0" >> /etc/fstab

The /etc/fstab file is the main configuration file for filesystems on a linux machine. We don't need to declare our ZFS filesystem mounts in /etc/fstab since ZFS takes care of mounting them for us, and we don't need it for our tmpfs filesystem mounted at /tmp because that is taken care of by systemd at startup, however we do still need to use if for swap. The fields in this fstab line are:

field                                         | meaning
----------------------------------------------|---------------------------------  
/dev/mapper/swap                              | The block device to be mounted is the encrypted device /dev/mapper/swap that we created above.
none                                          | The block device should have no mountpoint (because swap is not accessible via the filesystem)
swap                                          | The filesystem to be mounted is of type "swap"
defaults                                      | Use default mount options only
0 0                                           | The dump command should not dump this filesystem, and fsck should not be run on this filesystem at boot time.

This should ensure that our mirrored swap is mounted when the system is rebooted.

</details>

</details>    

<details open><summary><h3>3.3 Reboot into the new environment</h3></summary>

The new system should now be in a state that it can be booted. If you have been performing the installation via SSH, make sure that you have completed step 3.2.10 above (install SSH server) before continuing!

<details open><summary><h4>3.3.1 Snapshot the initial installation</h4></summary>

Before we continue, we should take a ZFS snapshot of the system state, so that we have a consistent point to reboot to if anything goes wrong later in the installation process:

    zfs snapshot -r rpool@install

</details>

<details open><summary><h4>3.3.2 Exit the chroot environment, unmount bind filesystems, and export zpool</h4></summary>

We need to exit the chroot environment in order to reboot:

    exit

We then need to release the bind mounts we made earlier under /mnt, so that we will be able to export rpool without conflicts:    

    mount | grep -v zfs | tac | awk '/\/mnt/ {print $3}' | xargs -i{} umount -lf {}

The parts of this command are:    

part                               | meaning
-----------------------------------|---------------------------------
mount                              | List info about all mounted filesystems, one filesystem per line
grep -v zfs                        | filter the list of filesystems to exclude any line with 'zfs' in it
tac                                | reverse the order of the list
awk '/\/mnt/ {print $3}'           | filter the list down to be only the 3rd field of each line that matches the pattern /mnt - this will be the mount points of the bind mounts we made under /mnt
xargs -i{} umount -lf {}           | pass each of these mount points in turn as the argument to the command 'umount -lf', which will lazily (-l) force (-f) un-mount the filesystem


Then we can export rpool so that the new system will be able to import it at boot time:

    zpool export -a
</details>    

<details open><summary><h4>3.3.3 Reboot the system</h4></summary>

We can now issue the reboot command:

    reboot

Make sure to remove the Live USB stick once the machine shuts down and before it starts to boot again, so that it reboots into the new system, rather than back into the Live USB environment. If you do encounter any problems with booting the system, then you can re-insert the Live USB and powercycle the machine, then go back over this guide to see if you can identify any missed steps or other problems. Keep in mind that if you do this you will need to re-install ZFS in the Live USB environment, as well as import rpool, load the encryption key, mount the datasets, create bind mounts, and chroot as shown above.

If everything is OK, the system should boot into ZFSBootMenu. If you have used ZFS native encryption as suggested above, you will first be prompted for the decryption password you used so that the ZFSBootMenu bootloader on the EFI partition can inspect the datasets under rpool to identify any bootable Linux environments. 

ZFS Boot menu should find and present you with a single bootable option, rpool/debian . There are various other options shown at the bottom of the screen, but you can disregard them for now. Press enter to boot into the rpool/debian environment we have been configuring.

If you are using ZFS native encryption, then ZFSBootMenu will need your encryption key one more time so it can mount the rpool/debian dataset at / and mount the various other datasets - and it will prompt you to enter it again. This is an unfortunate feature of using an encrypted root with ZFSBootMenu, however there are various workarounds available to save you from entering your password, such as the instructions on the ZFSBootMenu wiki here: https://github.com/zbm-dev/zfsbootmenu/wiki/Debian-Bullseye-installation-with-ESP-on-the-zpool-disk#create-a-zfs-pool , which describe how to use a keyfile with your password in it, which is something you can do if you want.

Another thing with this 2nd password prompt is that, depending on your system, various boot messages may be shown on your console after the prompt, filling the screen and obscuring the prompts. If at any point it looks like the boot has stopped without asking for your password again, just press enter and it will re-prompt you. If that gets too annoying, you might want to investigate the keyfile option instead!

Once the machine has finished booting, it will display a login prompt. Log in as the user that you created in 3.2.7 above, or if you set a root password then you can log on as the root user instead. If you forgot to create a user and forgot to set a root password, then you are going to need to reboot back into the Live USB environment, re-install ZFS in the Live USB environment, force-import rpool, load the encryption key, mount the datasets as shown above, create the bind mounts shown above, and chroot into the new environment as shown above. Then you can create the user and set the root password. Don't forget to correctly exit the chroot environment, release the bind mounts, and export rpool before rebooting, otherwise you won't be able to boot back into it.

You should now have a working root-on-ZFS Linux environment with ZFSBootManager, congratulations! If you had any problems during installation or you are using an NVIDIA graphics card, then you should read section 4 (Troubleshooting) below, otherwise you can skip ahead to section 5 to explore some features of ZFSBootMenu if you are new to using it.

</details>
</details>  

</details>

<details open><summary><h2>4. Troubleshooting</h2></summary>

The default NVIDIA graphics card driver can be unstable, leading to lockups and crashes when using a graphical desktop. If this occurs, see the instructions below for replacing it with a proprietary driver. 

If you are encounter problems with the system not reaching ZFSBootMenu, go back over sections 1 and 2 of this guide and also consult the guide at https://github.com/zbm-dev/zfsbootmenu/wiki/Debian-Bullseye-installation-with-ESP-on-the-zpool-disk

If you encounter problems with ZFSBootMenu itself, check to see if there is a similar open or closed issue on github at https://github.com/zbm-dev/zfsbootmenu/issues - there is a search function that you can use to find similar issues.

If you encounter problems with the Linux environment booting after ZFSBootMenu, or with the state of the environment once it has booted, review the troubleshooting section of the Root-on-ZFS guide for your distribution from the OpenZFS project - the Debian one is here: https://openzfs.github.io/openzfs-docs/Getting%20Started/Debian/Debian%20Bullseye%20Root%20on%20ZFS.html#troubleshooting

<details open><summary><h3>4.1 Replacing the Nouveau driver with the proprietary NVIDIA driver</h3></summary>

If you have an NVIDIA graphics card and are using a graphical desktop environment such as Gnome or KDE, you may encounter the desktop freezing or the machine crashing. If this occurs, you may be able to solve the problem by replacing the default Nouveau driver with the proprietary driver from NVIDIA. 

To check if you are indeed running the potentially-problematic Nouveau driver, you can use the "lsmod" command to list all your kernel modules, and then grep for the word "nouveau":

    root@test-machine:~# lsmod | grep nouveau

    nouveau              2437120  12
    mxm_wmi                16384  1 nouveau
    i2c_algo_bit           16384  1 nouveau
    drm_dp_helper         159744  1 nouveau
    drm_ttm_helper         16384  1 nouveau
    ttm                    86016  2 drm_ttm_helper,nouveau
    drm_kms_helper        196608  2 drm_dp_helper,nouveau
    drm                   622592  10 drm_dp_helper,drm_kms_helper,drm_ttm_helper,ttm,nouveau
    wmi                    36864  4 intel_wmi_thunderbolt,wmi_bmof,mxm_wmi,nouveau
    video                  57344  1 nouveau
    button                 24576  1 nouveau

Here we can see that we are running the nouveau driver on our test machine, which is experiencing occasional freezes of the desktop environment, so we want to replace the Nouveau driver with the proprietary one.

Before we do anything else, we should make sure we have an up-to-date snapshot of our root system. If you have only just created the snapshot in section 3.3.1 above before rebooting the machine, then that one will be fine. If you have made other configuration changes since then however, then you should make another snapshot of rpoo/debian. For this test machine, we are going to make another snapshot:

    zfs snapshot rpool/debian@before_nvidia_driver

In order to install proprietary software, we need to add the non-free repository to our apt sources. We edit the file /etc/apt/sources.list, and add "non-free" to the end of each line:

    deb http://deb.debian.org/debian bullseye main contrib non-free
    deb-src http://deb.debian.org/debian bullseye main contrib non-free
       
    deb http://deb.debian.org/debian-security bullseye-security main contrib non-free
    deb-src http://deb.debian.org/debian-security bullseye-security main contrib non-free
       
    deb http://deb.debian.org/debian bullseye-updates main contrib non-free
    deb-src http://deb.debian.org/debian bullseye-updates main contrib non-free
    
    deb http://deb.debian.org/debian bullseye-backports main contrib non-free
    deb-src http://deb.debian.org/debian bullseye-backports main contrib non-free

Note that "non-free" has been added to the deb-src lines as well as the deb lines. This is important, since the driver intallation needs some information from non-free deb-src as well.

We save the file, and then run apt update to update the package list with non-free packages:

    apt update

Next install the nvidia-detect utility:

    apt install --yes nvidia-detect

Then run the nvidia-detect command:

    nvidia-detect

This will produce a report on your graphics card. On our test machine, it looks like this:

    Detected NVIDIA GPUs:
    01:00.0 VGA compatible controller [0300]: NVIDIA Corporation GM107GL [Quadro K620] [10de:13bb] (rev a2)
    
    Checking card:  NVIDIA Corporation GM107GL [Quadro K620] (rev a2)
    Your card is supported by all driver versions.
    Your card is also supported by the Tesla 470 drivers series.
    Your card is also supported by the Tesla 460 drivers series.
    Your card is also supported by the Tesla 450 drivers series.
    Your card is also supported by the Tesla 418 drivers series.
    It is recommended to install the
        nvidia-driver
    package.

Here we can see that it's recommended to install the "nvidia-driver" package, so we will install that using apt. If it recommends a different package to you, then install that package instead:

    apt install -y nvidia-driver

This will produce a lot of output. Some of that will include error messages from cryptsetup complaining that it doesn't know how to read ZFS:    

    cryptsetup: ERROR: Couldn't resolve device rpool/debian
    cryptsetup: WARNING: Couldn't determine root device
    cryptsetup: WARNING: swap: couldn't determine device type, assuming default 

...and lots of warnings about missing firmware for the currently-loaded default Nouveau driver:

    W: Possible missing firmware /lib/firmware/nvidia/tu106/sec2/desc.bin for module nouveau
    W: Possible missing firmware /lib/firmware/nvidia/tu104/sec2/sig.bin for module nouveau
    W: Possible missing firmware /lib/firmware/nvidia/tu104/sec2/image.bin for module nouveau
    W: Possible missing firmware /lib/firmware/nvidia/tu104/sec2/desc.bin for module nouveau
    W: Possible missing firmware /lib/firmware/nvidia/tu102/sec2/sig.bin for module nouveau
    W: Possible missing firmware /lib/firmware/nvidia/tu102/sec2/image.bin for module nouveau
    W: Possible missing firmware /lib/firmware/nvidia/tu102/sec2/desc.bin for module nouveau
    root@test-machine:/home/testuser# 

But otherwise the command should complete without any error.

You can then reboot the machine, log in, sudo su into root, and check the kernel modules with "lsmod | grep nouveau" again to confirm that Nouveau has been removed:

    root@test-machine:/home/testuser# lsmod | grep nouveau
    root@test-machine:/home/testuser#

...and then run "lsmod | grep nvidia" to confirm that the nvidia drivers are now installed:

    root@test-machine:/home/testuser# lsmod | grep nvidia
    nvidia_drm             73728  4
    drm_kms_helper        196608  1 nvidia_drm
    nvidia_modeset       1204224  10 nvidia_drm
    nvidia              35389440  482 nvidia_modeset
    drm                   622592  8 drm_kms_helper,nvidia,nvidia_drm
    root@test-machine:/home/testuser#

At this point it's probably a good idea to make another snapshot:

    zfs snapshot rpool/debian@after_nvidia

</details>    
</details>

<details open><summary><h2>5. Exploring ZFSBootMenu</h2></summary>

</details>