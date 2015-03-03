# Archlinux installation
## Basic system setup
* Boot from CD/USB/DVD
* Check what your primary drive is (/dev/sd?)
  ```
  lsblk
  ```
  From now on I will be using /dev/sda, if your primary drive is different, adjust accordingly.
* Partition your drive
  * Start
    ```sh
    cgdisk
    ```
  * Create a boot partition: 1MB, type EF02, label "Boot"
  * Create an LVM partition: rest, type 8E00, label "Linux LVM"
  * Write
  * Quit
* Create an LVM Physical Volume on the LVM partition:
  ```
  pvcreate /dev/sda2
  ```
* Create a volume group on that physical volume
  ```
  vgcreate vg-Main /dev/sda2
  ```
* Create boot, swap, and root "Logical volumes"
  ```
  lvcreate --name boot --size 512MB vg-Main
  lvcreate --name swap -- size 8GB vg-Main
  lvcreate --name root --size 15GB vg-Main
  ```
* Create the filesystems
  ```
  mkfs.ext2 /dev/vg-Main/boot
  mkfs.ext4 /dev/vg-Main/root
  mkswap /dev/vg-Main/swap
  ```
* Mount the filesystems, create the mountpoints, and activate the swap partition
  ```
  mount /dev/vg-Main/root /mnt
  mkdir /mnt/boot
  mount /dev/vg-Main/boot /mnt/boot
  swapon /dev/vg-Main/swap
  ```
* Bootstrap the initial system, answering yes to all questions.
  ```
  pacstrap -i /mnt base base-devel
  ```
* Package overview
  * base: Base system
  * base-devel: Base development, for AUR support later on
* Create the fstab files
  ```
  genfstab -p /mnt > /mnt/etc/fstab
  ```
* Change-root to the new filesystem
  ```
  arch-chroot /mnt /bin/bash
  ```
* Set up locales
  * Open /etc/locale.gen
  ```
  nano /etc/locale.gen
  ```
  * Uncomment 'en_US.UTF-8' 
  * Save & Quit
  * Generate locales
    ```
    locale-gen
    ```
  * Set up default locale:
    ```
    echo LANG=en_US.UTF-8 > /etc/locale.conf
    ```
* Set up timezone
  ```
  ln -s /usr/share/zoneinfo/Europe/Amsterdam /etc/localtime
  hwclock --systohc --utc
  ```
* Set up hostname:
  ```
  echo Hydra > /etc/hostname
  ```
* Add hostname to both localhost names
  ```
  nano /etc/hosts
  ```
* Check which ethernet device you're using:
  ```
  ip link
  ```
* Create file ```/etc/netctl/bridge``` with contents
  ```
  Description="Primary bridge"
  Interface=br0
  Connection=bridge
  BindsToInterfaces=(enp2s0)
  IP=dhcp
  ```
* Enable and start bridge:
  ```
  netctl enable bridge
  ```
* Set up init ram filesystem
  * Add lvm2 in HOOKS between block and filesystems
    ```
    nano /etc/mkinitcpio.conf
    ```
  * Create init ram fs
    ```
    mkinitcpio -p linux
    ```
* Set up GRUB
  * Install needed packages
    ```
    pacman -S grub
    ```
  * Open /etc/default/grub
    ```
    nano /etc/default/grub
    ```
  * Add 'lvm' to GRUB_PRELOAD_MODULES
  * Uncomment the line: (this helps out with booting LVM snapshots in the future)
    ```
    GRUB_DISABLE_LINUX_UUID=true
    ```
  * Save & Quit
  * Install GRUB
    ```
    grub-install --target=i386-pc --recheck /dev/sda
    ```
  * Create GRUB config
    ```
    grub-mkconfig -o /boot/grub/grub.cfg
    ```
  * Set root password
    ```
    passwd
    ```
  * Exit chroot, and reboot:
    ```
    exit
    shutdown -r now
    ```

## Setup up graphical desktop and Google Chromium (for basic troubleshooting)
* Create a regular user for the desktop
  ```
  useradd -m -G wheel -s /bin/bash archie
  passwd archie
  ```
* Allow new user to use sudo
  * Open sudoers file
    ```
    nano /etc/sudoers
    ```
  * uncomment the following line:
    ```
    %wheel ALL=(ALL) ALL
    ```
* Install packages:
  ```
  pacman -S xorg-server lxde gvfs gvfs-smb chromium 
  ```
* Package descriptions:
  * xorg-server: X11
  * lxde: Lightweight X11 Desktop Environment
    (Answer 'all' when asked which packages from lxde to install, answer mesagl when asked for the GL provider)
  * gvfs gvfs-smb: Gnome virtual filesystem & Samba support (to be able to browse samba drives from the file manager)
  * chromium: Google Chromium browser (Answer ttf-freefont for the truetype font provider)
* Have LXDM start at boot
  ```
  systemctl enable lxdm
  ```
* Reboot
  ```
  shutdown -r now
  ```

## LVM Snapshots
Now is a good time to show how to experiment. If you want to install stuff, change stuff, or otherwise break stuff, you can make an LVM snapshot. You can do so for root and boot, but unless you do kernel changes, root is probably enough.

Create a snapshot using:
```
lvcreate -s --name root-snapshot --size 1GB /dev/vg-Main/root
```
This will create a snapshot with a maximum of 1GB of changes (if you change more than that, the snapshot will break and disappear).

If for some reason you break something, you can boot using the ArchLinux Live CD, and type:
```
lvconvert --merge /dev/vg-Main/root-snapshot
```
(Note that this also removes the snapshot!)

If you're happy with the setup and would like to remove the snapshot, type:
```
lvremove /dev/vg-Main/root-snapshot
```

The same commands can also be used to snapshot boot.

If you have space enough, I recommend making the snapshot size equal to the original volumes size, just to make sure you never run out of space in the snapshot.

## Yaourt

To be able to get packages from the ArchLinux User Repository (AUR), it's easiest to install Yaourt. First, as root, install wget:
```
pacman -S wget
```
Then, as your normal user, run the following commands:
```
mkdir yaourt
cd yaourt
wget https://aur.archlinux.org/packages/pa/package-query/package-query.tar.gz
wget https://aur.archlinux.org/packages/ya/yaourt/yaourt.tar.gz
tar xvf package-query.tar.gz
tar xvf yaourt.tar.gz
cd package-query
makepkg -si
cd ../yaourt
makepkg -si
```

## SSH Server
* Install OpenSSH
  ```
  pacman -S openssh
  ```
* Edit ```/etc/ssh/sshd_config```, and uncomment ```PermitRootLogin``` and set it to ```no```
* Enable and start sshd service:
  ```
  systemctl enable sshd
  systemctl start sshd
  ```

## QEMU & Drivers
First install QEMU, you can either use the version in the ArchLinux repository:
```
pacman -S qemu
```
Or you can get the absolute latest version from AUR: (this is what I did).
```
yaourt -Q qemu-git
```

## Sound
* Install alsa-utils, so we have alsa utilities
  ```
  pacman -S alsa-utils
  ```
* Open ```alsamixer``` and hit F6 to find out which soundcards you have. (I had two, primary one for HDMI, secondary for actual sound)
* Edit ```/usr/share/alsa/alsa.conf``` and change ```defaults.ctl.card``` and ```defaults.pcm.card``` to the card you'd like to use as default (0 is the first, 1 second, etc). I set them to 1.
* Restart ```shutdown -r now```
* Open Chromium, and start youtube to play your favourite 90's hit.
* Open ```alsamixer``` in a console, and play with the settings until you have sound.

## Ethernet bridge
Info: https://wiki.archlinux.org/index.php/Network_bridge
netctl: https://wiki.archlinux.org/index.php/Bridge_with_netctl
* Disable DHCP on old enp0s25 interface:
  ```
  systemctl stop dhcpcd@enp0s25.service
  systemctl stop netctl-ifplugd@enp0s25.service
  systemctl disable dhcpcd@enp0s25.service
  systemctl disable netctl-ifplugd@enp0s25.service
  ```
* Create file ```/etc/netctl/bridge``` with contents
  ```
  Description="Primary bridge"
  Interface=br0
  Connection=bridge
  BindsToInterfaces=(enp0s25)
  IP=dhcp
  ```
* Enable and start bridge:
  ```
  netctl enable bridge
  netctl start bridge
  ```

## LibVirt
* Libvirt itself and virt-manager
  ```
  yaourt -S libvirt-git
  yaourt -S virt-manager-git
  ```
* Open ```/etc/libvirt/libvirt.conf``` and uncomment the following line:
  ```
  uri_default = "qemu:///system"
  ```
* Enable libvirtd.service
  ```
  systemctl enable libvirtd.service
  systemctl start libvirtd.service
  ```
* Create the [wrapper script](Wrapper-script)

## SCSI/SATA Passthrough

To pass SCSI/SATA disks through including all non-IO stuff (S.M.A.R.T., disk name, etc), we need to ensure the ```sg``` module is loaded. This is easiest by creating a file named ```/etc/modules-load.d/scsi-generic.conf```:
```
echo sg > /etc/modules-load.d/scsi-generic.conf
```

Furthermore the lsscsi tool is useful:
```
pacman -S lsscsi
```

## Audio
I was unable to get ALSA audio working without stuttering and the host taking up 100% CPU, so instead I opted to go the PulseAudio route:
* Install pulseaudio:
  ```
  pacman -S pulseaudio paprefs pavucontrol
  ```
* Set pulse to system-wide, edit ```/etc/pulse/daemon.conf``` and uncomment and set to yes:
  ```
  system-instance = yes
  ```
* Create a pulse user:
  ```
  useradd -d /var/run/pulse -U -r -G audio pulse
  ```
* Create a pulse access group:
  ```
  groupadd pulse-access
  ```
* Add root (for the virtual machines) and your own user to the pulse-access group:
  ```
  usermod -aG pulse-access root
  usermod -aG pulse-access archie
  ```
* Create a d-bus file at ```/etc/dbus-1/system.d/pulseaudio.conf```:
  ```
  <!DOCTYPE busconfig PUBLIC
   "-//freedesktop//DTD D-BUS Bus Configuration 1.0//EN"
   "http://www.freedesktop.org/standards/dbus/1.0/busconfig.dtd">
  <busconfig>
          <policy user="pulse">
              <allow own="org.pulseaudio.Server"/>
              <allow send_destination="org.pulseaudio.Server"/>
              <allow receive_sender="org.pulseaudio.Server"/>
          </policy>
  </busconfig>
  ```
* Create a pulse service in ```/etc/systemd/system/pulseaudio.service```:
  ```
  # systemd service spec for pulseaudio running in system mode -- not recommended though!
  # on arch, put it under /etc/systemd/system/pulseaudio.service
  # start with: systemctl start pulseaudio.service
  # enable on boot: systemctl enable pulseaudio.service 
  [Unit]
  Description=Pulseaudio sound server
  After=avahi-daemon.service network.target
 
  [Service]
  ExecStart=/usr/bin/pulseaudio --system --disallow-exit --disallow-module-loading
  ExecReload=/bin/kill -HUP $MAINPID
 
  [Install]
  WantedBy=multi-user.target
  ```
* Enable the service:
  ```
  systemctl enable pulseaudio
  systemctl start pulseaudio
  ```
* Restart:
  ```
  shutdown -r now
  ```

## Allow sound for nographics or VNC
Open ```/etc/libvirt/qemu.conf``` and find the line ```# vnc_allow_host_audio = 0```, replace it with:
```
vnc_allow_host_audio = 1
nographics_allow_host_audio = 1
```
Restart libvirtd: ```systemctl restart libvirtd```

## Start your first virtual machine.

Find an XML, and run ```virsh create ...``` as root, or virsh define to keep it available. Optionally install the wrapper script.

## Random
* Don't bother with OVMF, won't work unless you have a decent video card.
* virsh XML file
* /etc/libvirt/qemu.conf ```nographics_allow_host_audio = 1```

## TODO
libvirt, virt-manager, virtsh

libvirt examples:
https://bbs.archlinux.org/viewtopic.php?pid=1505140#p1505140 (best, with links)
http://wklej.org/id/1643004/
https://bbs.archlinux.org/viewtopic.php?pid=1505061#p1505061

Creating a QEMU wrapper script:
https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Technical_Notes/virt.html
ignore selinux stuff, ensure it's in same dir as qemu. Not sure why.

My XML and wrapper script:

<Q35-base-and-wrapper-script>