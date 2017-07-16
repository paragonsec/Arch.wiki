# Arch Linux Install with UEFI

Welcome to the Arch Linux install guide. The hope here is to simplify the install of Arch on UEFI systems. The Arch wiki is one of the best out there; however, it does get confusing for those beginners. This guide is designed to help streamline the install while keeping to the minimalist mentality.

**NOTE:** This does not represent everything that can be installed on Arch. I suggest you read about what commands you are running, and what they do so you fully understand. Arch is a great way to leave the "noob" linux user status and go to "intermediate" level user.

## ARCH

### UEFI Mode
This guide is designed for those with a [UEFI](https://wiki.archlinux.org/index.php/Unified_Extensible_Firmware_Interface) motherboard with UEFI mode enabled. To verify you are booted in UEFI mode, check that the following directory is populated:

```
# ls /sys/firmware/efi/efivars
```

### Prep
Make sure you have internet connection. If you don't see below for some links.

```
# ping www.google.com
```

**No internet:** If you have no connecton see [network configuraiton](https://wiki.archlinux.org/index.php/Network_configuration). Or if you are on wifi see [wireless configuration](https://wiki.archlinux.org/index.php/Wireless_network_configuration).


**NOTE:** If using a Broadcom driver either use [Android tethering](https://wiki.archlinux.org/index.php/android_tethering) or use Ethernet. We will set this up later.

Next make sure your system clock us correct.

```
# timedatectl set-ntp true
```

### Partitioning
This section is based on [Partitioning](https://wiki.archlinux.org/index.php/Partitioning), [GPT](https://wiki.archlinux.org/index.php/GUID_Partition_Table), [GNU Parted](https://wiki.archlinux.org/index.php/GNU_Parted), [EFI](https://wiki.archlinux.org/index.php/EFI_System_Partition) and [Swap](https://wiki.archlinux.org/index.php/Swap). Identify the devices where the new system will be installed:

```
# fdisk -l
```

**Note:** In this section, the "sdxy" notation will be used, where x represents device and y represents partition (eg. sd**a1**, sd**a2**, sd**b1**, etc...).

Now that we identified the drive lets start partitioning!

```
# fdisk /dev/sdx
```

The first thing we need to do is create a GPT partition for UEFI (NOTE: The commands below are in fdisk):

```
Select g
```

Next let's create a UEFI Boot parition:

```
Select n -> 1 -> [enter] -> +514M
```

Assign that partition as an EFI System:

```
Select t -> 1
```

Next create a SWAP partition:

```
Select n -> 2 -> [enter] -> +514M
```

Change SWAP partition type to Linux SWAP:

```
Select t -> 2 -> 19
```

Next create root partition:

```
Select n -> 3 -> [enter] -> +100G
```

**NOTE:** You can select a different size for root.

Next create a home partition:

```
Select n -> 4 -> [enter] -> [enter]
```

After you have written all partitions type `w` to save and exit.

### Formatting
Next we need to format the partitions. This is very important for the UEFI partition. 

Format the boot partition:

```
# mkfs.fat -F32 /dev/sdxy
```

Format the root partition:

```
# mkfs.ext4 /dev/sdxy
```

Format the home partition:

```
# mkfs.ext4 /dev/sdxy
```

Setup the Swap partition:

```
# mkswap /dev/sdxy
# swapon /dev/sdxy
```

### Mounting
Next we need to mount the partitions.

**NOTE:** You will notice `-o` in the mount options. These options are for security and for SSD's. See the [mount man page](https://linux.die.net/man/8/mount) for further information.

Mount the root partition:

```
# mount -o noatime /dev/sdxy /mnt
```

Create the boot partition location:

```
# mkdir /mnt/boot
```

Mount the boot partition:

```
# mount -o noatime,nodev,noexec,nosuid /dev/sdxy /mnt/boot
```

Create the home partition location:

```
# mkdir /mnt/home
```

Mount the home partition:

```
# mount -o noatime,nodev,nosuid /dev/sdxy /mnt/home
```

### Install
Use the `pacstrap` script to install the base packages.

```
# pacstrap /mnt base base-devel
```

Next we need to generate an fstab file to determine how disk partitions should be mounted into the filesystem:

```
# genfstab -U /mnt >> /mnt/etc/fstab
```

Confirm the partitions were setup correctly in fstab:

```
# cat /mnt/etc/fstab
```

The next installation steps needs to be running from a bash inside the new system, so change root to the new system:

```
# arch-chroot /mnt /bin/bash
```

Edit the location file with `nano` or `vi`:

```
# vi /etc/locale.gen
```

Uncomment en_`US.UTF-8 UTF-8` in `/etc/locale.gen`, save and quit the file, and generate new location:

```
# locale-gen
```

Next set system locale:

```
# echo LANG=en_US.UTF-8 > /etc/locale.conf
``` 

Now we need to set our time zone:

```
# ln -sf /usr/share/zoneinfo/REGION/CITY /etc/localtime
# hwclock --systohc --utc
```

### Network
If wired enable the wired networking service:

```
# ip link
# systemctl enable dhcpcd@<interface>.service
```

Install the wireless drivers:

```
# pacman -S iw wpa_supplicant dialog
```

### Root User
Next we need to establish a root password:

```
# passwd
```

### Boot Loader
Due to this install being based off of UEFI we need `grub` and `efibootmgr`.

```
# pacman -S grub efibootmgr
```

The following steps install the **GRUB UEFI** application to `/boot/EFI/grub`, install its modules to `/boot/grub/x86_64-efi`, and place the bootable grubx64.efi stub in `/boot/EFI/grub`:

```
# grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=grub
```

If on Intel CPU:

```
# pacman -S intel-ucode
```

Now we need to generate the grub config:

```
# grub-mkconfig -o /boot/grub/grub.cfg
```

### FINISH
All that is left is to exit and reboot :)!!!

```
# exit
```

```
# umount -R /mnt
```

```
# reboot
```
