# Use of the Archlinux ISO

1. Burn the Archlinux ISO into a DVD or USB device, to do this you can use:
    * Balenaetcher
    * Rufus
    * UNetbootin0

2. Access the BIOS pressing **F10**, **F2**, **F12**, **F1**, or **DEL**, depending on your system.

3. Select the device where the Archlinux ISO is installed.

4. Once you do this, the following screen will appear:

![VirtualBox_Arch Linux 2_19_03_2022_14_35_58](https://user-images.githubusercontent.com/69778355/159137762-7337e3bf-0d3e-41c9-82f6-38243b55fb42.png)

5. Select the first option to install Archlinux of a normally way.

# Archlinux installation

## 1. Keyboard configuration

Keyboards by location can be extremely different and it can cause many confusions to a begginner

1.1. The default keyboard configuration is US, so, we'll change it, type the command below to list all the keyboard configurations available

``` sh
ls /usr/share/kbd/keymaps/**/*.map.gz
``` 

1.2. After that, find the keyboard configuration that you want to own and set it as default with

``` sh
loadkeys la-latin1
```

In my case, I'm from Latinoamerica and I'll put that config

## 2. Verify what is your boot mode

2.1. Type the following command to know if you are running in BIOS or EFI mode

``` sh
ls /sys/firmware/efi/efivars
```

If the command shows something without error, means that you are in EFI mode, else you are running in BIOS

## 3. Internet connection

3.1. Verify that you have internet connection with

``` sh
ping github.com
```

## 4. Timezone

4.1. Type this command to see if your timezone is the same that you see in your system

``` sh
timedatectl set-ntp true
```

4.2. If it's not, then you have to modify your timezone, first list all the available timezones

``` sh
timedatectl list-timezones
```

4.3. Then set your correct timezone, in my case it's America/Lima

``` sh
timedatectl set-timezone America/Lima
```

4.4. Check if the timezone is successfully configurated with

``` sh
timedatectl status
```

## 5. Partitions

5.1. You have to list all the available disks and those features

``` sh
fdisk -l
```

It's important to focus on the disks relationed with a sd**X** pattern and ignore disks containing **rom**, **loop** or **airoot**

![VirtualBox_Arch Linux 2_19_03_2022_20_14_40](https://user-images.githubusercontent.com/69778355/159143849-8dbbab91-d1b2-4422-8d40-e2076035daa8.png)

5.2. After that, select the disk to make system's partitions on it. Once selected, type

``` sh
cfdisk /dev/sdX
```

X is the letter of the disk you selected (In my case `sda`)

![VirtualBox_Arch Linux 2_19_03_2022_20_17_19](https://user-images.githubusercontent.com/69778355/159143884-fe34df91-f8a2-4985-ba26-83f049a246e4.png)

5.3. Select `dos` in the screen

![VirtualBox_Arch Linux 2_19_03_2022_20_25_06](https://user-images.githubusercontent.com/69778355/159144113-1086f915-d6d2-4bd4-9b23-4df5933c0a78.png)

5.4. The next screen shows the space available in the disk, just select the free space and then select `New` at the bottom to create a new partition

![VirtualBox_Arch Linux 2_19_03_2022_22_56_33](https://user-images.githubusercontent.com/69778355/159147436-ac4679fd-5ad4-46e0-919a-feb98a954ced.png)

5.5. Enter the space of the new partition (M for MiB, G for GiB, T for TiB and so on) and press Enter

![VirtualBox_Arch Linux 2_19_03_2022_22_59_10](https://user-images.githubusercontent.com/69778355/159147495-1aa08508-0144-4ee2-85b9-bc4d13fa2e47.png)

5.6. Once you entered the size, set the new partition as primary and press Enter

![VirtualBox_Arch Linux 2_19_03_2022_23_01_31](https://user-images.githubusercontent.com/69778355/159147551-b6d5adcf-772b-4b44-8e48-459f3c5059dd.png)

5.7. In this step, select the partition created and set it as Bootable

![VirtualBox_Arch Linux 2_19_03_2022_23_08_39](https://user-images.githubusercontent.com/69778355/159147716-d6386937-ba72-4d80-a0e6-07501e12024e.png)

5.8. Now, we need to create a swap partition, for this just select the free space, select New and press Enter

![VirtualBox_Arch Linux 2_19_03_2022_23_03_25](https://user-images.githubusercontent.com/69778355/159147592-6dc7a60a-8f09-4265-98de-03180c7783db.png)

5.9. Give the rest of the free space to this new partition and press Enter

![VirtualBox_Arch Linux 2_19_03_2022_23_04_13](https://user-images.githubusercontent.com/69778355/159147601-9ca0c83f-189a-407e-ac7f-d8db91ada9c4.png)

5.10. Set the partition as primary and select Type

![VirtualBox_Arch Linux 2_19_03_2022_23_10_33](https://user-images.githubusercontent.com/69778355/159147757-5bd5270f-91ef-44a4-b3fd-ae5550f951e6.png)

5.11. Move with the top and bottom arrows and select Linux swap / Solaris

![VirtualBox_Arch Linux 2_19_03_2022_23_12_31](https://user-images.githubusercontent.com/69778355/159147807-0dac6820-6d0b-4207-8635-b6386efc9729.png)

5.12. Once you do this, select Write and press Enter to permanently set these changes

![VirtualBox_Arch Linux 2_19_03_2022_23_15_18](https://user-images.githubusercontent.com/69778355/159147855-bd0c59d8-5b82-4699-b863-44c1b0ae876c.png)

5.13. Finally, select Quit and press Enter

![VirtualBox_Arch Linux 2_19_03_2022_23_16_00](https://user-images.githubusercontent.com/69778355/159147872-f442da78-3e23-4995-96f1-7179ce2c4fd8.png)

## 6. Format partitions

6.1. Remember the first partition we created before (Step `5.7`), we selected as boot partition, so, this is our partition for root, and we need to give it an Ext 4 file system with the command shown below

``` sh
mkfs.ext4 /dev/root_partition
```

6.2. Next, format the swap partition created above (Step `5.11`)

``` sh
mkswap /dev/swap_partition
```

## 7. Mount the filesystem

7.1. In Step `5.7` we created the root partition, and now we need to mount this with

``` sh
mount /dev/root_partition /mnt
```

7.2. Then, in Step `5.11` we made the swap partition, and also we need to mount this doing

``` sh
swapon /dev/swap_partition
```

## 8. Mirrors

Mirrors are locations from where the Archlinux core files are downloaded, the velocity can depend from the mirror distance to your address.

8.1. Synchronize the pacman (Package manager)

``` sh
pacman -Syy
```

8.2. Install `reflector`

``` sh
pacman -Sy reflector python --noconfirm
```

8.3. You can also create a backup of the mirror list

``` sh
cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.bak
```

8.4. Now use reflector to update the mirror list (Getting the better of course)

``` sh
reflector --verbose --latest 5 --sort rate --save /etc/pacman.d/mirrorlist
```

## 9. Install Archlinux packages

9.1. With pacman, install the following packages

``` sh
pacstrap /mnt base linux linux-firmware
```

## 10. Configuration

### 10.1. fstab

The fstab is used to define how partitions and various devices are mounted into the system

10.1.1. To generate this file, type the command below

``` sh
genfstab -U /mnt >> /mnt/etc/fstab
```

### 10.2. chroot

This script changes the root directory

10.2.1. Run this

``` sh
arch-chroot /mnt
```

### 10.3. locale

This configuration sets the format of currency, date and other system features

10.3.1. First, install the terminal editor of your preference, in my case, I use Vim

``` sh
pacman -S vim
```

If you use nano, then replace `vim` to `nano`

10.3.2. Next, locate in the `locale.gen` file your preferred locale

``` sh
vim /etc/locale.gen
```

10.3.3. Locate the place you want and uncomment it, in my case, it's `es_PE`, after you'll save

![VirtualBox_Arch Linux 2_20_03_2022_15_49_39](https://user-images.githubusercontent.com/69778355/159185429-91682a23-0fc0-46c5-bd38-b07c866445da.png)

10.3.4. Generate the locale configuration file with

``` sh
locale-gen
echo LANG=[your-locale-name] > /etc/locale.conf
```

![VirtualBox_Arch Linux 2_19_04_2022_13_32_31](https://user-images.githubusercontent.com/69778355/164071938-8716b953-a1c9-4340-90c8-5336730f45be.png)

### 10.4. hostname

10.4.1. Generate the hostname file with

``` sh
echo [hostname-you-prefer] > /etc/hostname
```

10.4.2. Let's create a `hosts` file

``` sh
touch /etc/hosts
```

10.4.3. Then write into this file the following

``` sh
127.0.0.1	localhost
::1		localhost
127.0.1.1	[your_hostname]
```

10.4.4. Download the `dhcpcd` package

``` sh
pacman -S dhcpcd
```

10.4.5. And finally, enable the DHCP protocol

``` sh
systemctl enable dhcpcd.service
```

### 10.5. root password

10.5.1. Set up the root password with

``` sh
passwd
```
You'll have to type and retype password

## 11. Install GRUB

Remember the way to know if your system is running on UEFI shown in Step 2.1

### 11.1. For Non-UEFI systems

11.1.1. Install GRUB and OS prober packages

``` sh
pacman -S grub os-prober
```

11.1.2. Install GRUB bootloader

``` sh
grub-install /dev/drive_to_install_GRUB
```

11.1.3. Create a GRUB configuration file

``` sh
grub-mkconfig -o /boot/grub/grub.cfg
```

### 11.2. For UEFI systems

11.2.1. Install GRUB and efibootmgr packages

``` sh
pacman -S grub efibootmgr
```

11.2.2. Create a directory for the EFI partition

``` sh
mkdir /boot/efi
```

11.2.3. Mount the bootable partition to the efi directory

``` sh
mount /dev/sdX1 /boot/efi
```

Where X is the drive letter of the disk the partition belongs to.

11.2.4. Install GRUB

``` sh
grub-install --target=x86_64-efi --bootloader-id=GRUB --efi-directory=/boot/efi
```

11.2.5. Create the GRUB configuration file

``` sh
grub-mkconfig -o /boot/grub/grub.cfg
```

# After installation

1. Create a new user

``` sh
useradd -m [username]
passwd [username]
```

2. Reboot your system

``` sh
reboot
```

3. Log in with your user recently created