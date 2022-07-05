(This page is a work in progress and is currently being edited on 2022-07-05)

## What is ZFSBootMenu?

ZFSBootMenu is a _boot manager_ for Linux - just like GRUB, only better. A boot manager is the first software that runs when you start your computer, and it's responsible for finding your Linux installation and starting it. 

ZFSBootMenu is designed to start Linux installations that have been installed directly on to ZFS, and has a number of advantages over GRUB, for example:

* It can allow you to boot a previous "snapshot" of your Linux installation if something has gone wrong during installation.
* It provides a full linux system recovery shell with ZFS installed, making it easy to do recovery of a system with a damaged ZFS pool.
* It's much simpler to install when building a ZFS-on-root Linux system.

## Great! How can I use it on my machine?

Assuming that your machine supports EFI booting (and most machines made after 2011 do), then there are three things that you need to use ZFSBootMenu on your machine:

1. An EFI system partition with ZFSBootMenu on it, and that has been registered with your EFI firmware
1. A zpool with a dataset on it to hold your Linux installation
1. A Linux installation, located on the dataset in your zpool.

If you have those three things, then on startup your computer's EFI firmware will launch ZFSBootMenu. ZFSBootMenu will then scan your disks looking for zpools and for datasets that have Linux installations on them, and will present you with a menu so you can choose which one to start. ZFSBootMenu also gives you a menu of options for inspecting the various zpools and Linux installations on your computer, and you can even enter a full Linux shell with ZFS installed to make any changes or repairs that you need to before booting.

The steps for setting up those three things on your computer will depend on where you are starting from. You might want to do a clean install, wiping your disk(s) and starting from scratch, or you might have an existing ZFS-on-root installation using GRUB that you want to convert to ZFSBootMenu. We'll cover these two scenarios in the sections below, and hopefully if you have a different scenario you will be able to figure out what you need to do from these examples as well.