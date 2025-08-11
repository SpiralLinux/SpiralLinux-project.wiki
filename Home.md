# SpiralLinux Documentation

## How to create a bootable SpiralLinux USB stick

> ⚠️ ***Important note:*** Rufus, LinuxLive USB Creator (LiLi), Ventoy, and Unetbootin are **NOT** recommended due to many reports of failure.

### In Windows:

1. https://etcher.io
2. https://win32diskimager.org
3. http://wiki.rosalab.com/en/index.php/ROSA_ImageWriter

### In Linux:

- https://etcher.io
- https://wiki.gnome.org/Apps/MultiWriter
- http://wiki.rosalab.com/en/index.php/ROSA_ImageWriter
- https://en.opensuse.org/SDB:Live_USB_stick#Using_SUSE_Studio_Image_Writer
- ***Advanced users only:*** `sudo dd if=SpiralLinux_xxxxxxxxxxxxxxxxx.iso of=/dev/sdX` 



## Updating and upgrading SpiralLinux

### Updates within a Debian Stable release lifecycle
In Synaptic, **Reload** the package lists and then **Mark All Upgrades** and hit **Apply**
![1](https://user-images.githubusercontent.com/2692138/171967761-655c00d2-b75d-4d00-a481-9b0f3cc27a42.png)

### Upgrading to a major new Debian Stable release

#### To begin the upgrade:
1. In the Synaptic **Settings > Repositories** interface, disable all of the repositories in the **Debian Software** tab
![2](https://user-images.githubusercontent.com/2692138/171967895-f2c35d63-d549-4322-b0e7-83bf37262d01.png)
2. In the **Other Software** tab disable all repositories and then enable the **Debian Stable (for upgrades)** repository
![3](https://user-images.githubusercontent.com/2692138/171967989-dbb83755-4ebe-4650-862f-1fe8a6b0afaf.png)
3. Back in the main Synaptic interface, **Reload** the package lists and then **Mark All Upgrades** and hit **Apply**
![1](https://user-images.githubusercontent.com/2692138/171967761-655c00d2-b75d-4d00-a481-9b0f3cc27a42.png)

#### After the upgrade:
> ⚠️ ***Important:*** First follow these instructions:
> https://github.com/SpiralLinux/SpiralLinux-project/wiki#after-upgrading-to-debian-13-trixie

1. After rebooting into the upgraded system, re-enable these repositories:
![4](https://user-images.githubusercontent.com/2692138/171968056-b4a11a07-c07f-47c3-b368-f58f01fc590e.png)
![5](https://user-images.githubusercontent.com/2692138/171968060-0e54012d-419d-4091-801a-8bab87c32561.png)
2. If Backports are needed, re-enable the repository and update it with the new Debian release name
![6](https://user-images.githubusercontent.com/2692138/171968114-2ebf8235-3265-461f-918a-da3e18a5813b.png)
3. Disable the **Debian Stable (for upgrades)** repository
![7](https://github.com/SpiralLinux/SpiralLinux-project/assets/2692138/0b705e2d-b80a-4189-9618-8a26fc82becb)

#### After upgrading to Debian 13 ("Trixie")
> ⚠️ ***Important:*** The "Software & Updates" GUI has been removed from Debian 13 ("Trixie"), and the previously installed version fails to run. Please perform the following steps to restore GUI repository editing capabilities and enable necessary repositories for your upgraded Debian 13 installation:

**Remove old packages:** In Synaptic do a package search for `software-properties` and uninstall the three previously installed matching packages. If it throws this error screen...

<img width="396" height="254" alt="error" src="https://github.com/user-attachments/assets/80582f81-39c6-4901-b90b-10780a84083e" />

...simply click ***Close*** and then click the ***Apply*** button again to uninstall the three packages. Then select one of these methods:

##### Method #1 – Use the Synaptic ***Repositories*** basic GUI
After uninstalling the above-mentioned old packages, the ***Settings*** **>** ***Repositories*** GUI will work. Click the ***New*** button and add the following Debian 13 ("Trixie") repositories:

----------
> **URI:** `https://security.debian.org/`
>
> **Distribution:** `trixie-security`
>
> **Section(s):** `main contrib non-free non-free-firmware`
----------
> **URI:** `https://deb.debian.org/debian/`
>
> **Distribution:** `trixie-updates`
>
> **Section(s):** `main contrib non-free non-free-firmware`
----------
> **URI:** `https://deb.debian.org/debian/`
>
> **Distribution:** `trixie`
>
> **Section(s):** `main contrib non-free non-free-firmware`
----------

Finally, reorder the other pre-existing repositories, disable the `stable` distribution, and change all occurrences of `bookworm` to `trixie` so that it looks like this:

<img width="840" height="472" alt="repos" src="https://github.com/user-attachments/assets/61167373-31e0-45d9-9470-a9606231a7a0" />

##### Method #2 – Install the advanced ***Software & Updates*** GUI from Debian Sid

Download and install these DEB files from Debian Sid in the following order:
1. https://packages.debian.org/sid/all/software-properties-common/download
2. https://packages.debian.org/sid/all/python3-software-properties/download
3. https://packages.debian.org/sid/all/software-properties-gtk/download

Now you can follow the original steps #4 - #6 in the instructions: https://github.com/SpiralLinux/SpiralLinux-project/wiki/Home/_edit#upgrading-to-a-major-new-debian-stable-release.



### Switching from Debian Stable to the Testing or Unstable branch

***Important:*** _Debian's Testing and Unstable branches may work very well for some users' needs, but they do not claim to be stable releases and should only be used with extra care by experienced users._

1. In the Synaptic **Settings > Repositories** interface, disable all of the repositories in the **Debian Software** tab
![2](https://user-images.githubusercontent.com/2692138/171967895-f2c35d63-d549-4322-b0e7-83bf37262d01.png)
2. In the **Other Software** tab disable all repositories and then enable the **Debian Testing** or **Debian Sid ("Unstable")** repository
![7](https://user-images.githubusercontent.com/2692138/171968387-4a7a1685-3ea0-44c2-bca2-22ce8b1c56c8.png)
3. Back in the main Synaptic interface, **Reload** the package lists and then **Mark All Upgrades** and hit **Apply**
![1](https://user-images.githubusercontent.com/2692138/171967761-655c00d2-b75d-4d00-a481-9b0f3cc27a42.png)

### Updating a Debian Testing or Unstable system

***Important:*** _Debian's Testing and Unstable branches may work very well for some users' needs, but they do not claim to be stable releases and should only be used with extra care by experienced users._

In Synaptic, **Reload** the package lists and then **Mark All Upgrades** and hit **Apply**
![1](https://user-images.githubusercontent.com/2692138/171967761-655c00d2-b75d-4d00-a481-9b0f3cc27a42.png)


## Working with Btrfs snapshots and rollbacks

- By default SpiralLinux uses Btrfs with a subvolume layout conducive to booting read-only snapshots and performing proper rollbacks.
- Package additions or removals via `apt` will automatically trigger the creation of a snapshot via the Snapper mechanism, and these can optionally be managed with the **Snapper GUI** tool.
- In the rare event that the system becomes unbootable, use the **SpiralLinux snapshots** section of the GRUB boot menu to select a working snapshot, taking note of the snapshot number, and boot into it. If needed the **Snapper GUI** tool will also be available in the snapshot system to determine which snapshot number to use for the rollback. Then to perform the rollback open a terminal and run: `sudo snapper-rollback X` where `X` is the number of the snapshot to rollback to.
     - ***Note:*** _After performing a rollback, the Plasma applications menu may still be using an old cached version of the available applications. To regenerate it the Synaptic package manager can be used to add or remove applications, or else by running the command:_ `sudo update-desktop-database`
- Note that `snapper-rollback` will only rollback your root (system) subvolume. If you need to restore any files or directories in your home directory, you can copy them from a snapshot in `/home/.snapshots/`


## How to install non-English input methods?

Please see this guide created by an Asian user:
- https://github.com/CicadaSeventeen/debian-input-method-guide


## About the SpiralLinux "Builder" edition

The SpiralLinux "Builder" edition is **_not_** appropriate for most users. Unlike the other SpiralLinux editions, the "Builder" spin is not at all polished, intended instead as a base for experienced users to build on and configure according to their preferences. It basically contains a bare IceWM shell, a web browser, a graphical text editor, a few GUI configuration tools, and the Calamares installer. Many of the low-level packages and configurations are already present, leaving the experienced user to install additional programs and configure the theming.

**Download SpiralLinux "Builder"**
- https://sourceforge.net/projects/spirallinux/files/12.231120/SpiralLinux_Builder_12.231120_x86-64.iso/download


## FAQs
- Why does the GRUB bootloader entry say "Debian (SpiralLinux...) GNU/Linux"?
     - Debian's version of GRUB for EFI is hard-coded to look for the bootloader name `debian`, and so the GRUB entry needs to start with the the word "Debian". The "GNU/Linux" bit is added by the Debian GRUB scripts and can not be easily removed. At any rate, SpiralLinux _is_ Debian, so it is not a priority to remove all references to that fact.
- Why is the clock not using 24h format?
     - Some editions of SpiralLinux use a custom time/date format. Simply use the desktop environment's settings to disable the custom format and/or specifically enable 24h time format.
- Why doesn't `Caps Lock` work?
     - It is configured by default to work as a keyboard layout switcher while pressed. To return to the normal `Caps Lock` behavior it can be changed in the desktop environment's keyboard layout options, for example:
![252053120-e184583e-8980-43d0-a605-eb67070773de](https://github.com/SpiralLinux/SpiralLinux-project/assets/2692138/cefebaa5-6e36-4ce2-aa95-e25aa9b028d9)