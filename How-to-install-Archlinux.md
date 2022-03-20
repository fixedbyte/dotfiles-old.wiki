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

## 1. Keyboard Configuration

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

2.1 Type the following command to know if you are running in BIOS or EFI mode

``` sh
ls /sys/firmware/efi/efivars
```

If the command shows something without error, means that you are in EFI mode, else you are running in BIOS

## 3. Internet connection

3.1 Verify that you have internet connection with

``` sh
ping github.com
```

## 4. Timezone

4.1 Type this command to see if your timezone is the same that you see in your system

``` sh
timedatectl set-ntp true
```

4.2 If it's not, then you have to modify your timezone, first list all the available timezones

``` sh
timedatectl list-timezones
```

4.3 Then set your correct timezone, in my case it's America/Lima

``` sh
timedatectl set-timezone America/Lima
```

4.4 Check if the timezone is successfully configurated with

``` sh
timedatectl status
```

## 5. Partitions

5.1 You have to list all the available disks and those features

``` sh
fdisk -l
```

It's important to focus on the disks relationed with a sd**X** pattern and ignore disks containing **rom**, **loop** or **airoot**

![VirtualBox_Arch Linux 2_19_03_2022_20_14_40](https://user-images.githubusercontent.com/69778355/159143849-8dbbab91-d1b2-4422-8d40-e2076035daa8.png)

5.2 After that, select the disk to make system's partitions on it. Once selected, type

``` sh
cfdisk /dev/sdX
```

X is the letter of the disk you selected (In this case `sda`)

![VirtualBox_Arch Linux 2_19_03_2022_20_17_19](https://user-images.githubusercontent.com/69778355/159143884-fe34df91-f8a2-4985-ba26-83f049a246e4.png)
