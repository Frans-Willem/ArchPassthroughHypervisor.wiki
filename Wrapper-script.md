# Wrapper script
Since it is impossible (for now) to pass x-vga=on to a host device, and even more impossible to add it to a PCI-Express port, I made a wrapper script.

Usually people just add whatever they need in extra qemu command line args, but then the vfio device won't be accessible and you'll have to mess a lot with permissions.

I instead add the host device as normal, so libvirt will do the permissions stuff, and then coax the command line to what I need with a wrapper script.

Save as ```/usr/sbin/qemu-system-x86_64-vga``` and chmod 755:
```bash
#!/bin/sh
exec /usr/sbin/qemu-system-x86_64 `echo "$@" | sed -r 's| -device vfio-pci,host=([0-9a-fA-F:\.]+),id=hostdev0,bus=pci.([0-9]+),addr=0x([0-9a-fA-F]+)| -device ioh3420,bus=pcie.0,addr=1c.0,multifunction=on,port=1,chassis=1,id=root.1 -device vfio-pci,host=\1,id=hostdev0,bus=root.1,addr=00.0,multifunction=on,x-vga=on|'`
```