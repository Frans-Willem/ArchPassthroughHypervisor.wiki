# Q35 Base libvirt XML and wrapper script
## Wrapper script
Since it is impossible (for now) to pass x-vga=on to a host device, and even more impossible to add it to a PCI-Express port, I made a wrapper script.

Usually people just add whatever they need in extra qemu command line args, but then the vfio device won't be accessible and you'll have to mess a lot with permissions.

I instead add the host device as normal, so libvirt will do the permissions stuff, and then coax the command line to what I need with a wrapper script.

### /usr/sbin/qemu-system-x86_64-vga
Save as ```/usr/sbin/qemu-system-x86_64-vga``` and chmod 755:
```bash
#!/bin/sh
exec /usr/sbin/qemu-system-x86_64 `echo "$@" | sed -r 's| -device vfio-pci,host=([0-9a-fA-F:\.]+),id=hostdev0,bus=pci.([0-9]+),addr=0x([0-9a-fA-F]+)| -device ioh3420,bus=pcie.0,addr=1c.0,multifunction=on,port=1,chassis=1,id=root.1 -device vfio-pci,host=\1,id=hostdev0,bus=root.1,addr=00.0,multifunction=on,x-vga=on|'`
```

## Example XML using wrapper script.
```xml
<domain type='kvm' xmlns:qemu='http://libvirt.org/schemas/domain/qemu/1.0'>
  <name>q35-test</name>
  <uuid>11dbdcdd-4c3b-482b-8903-9bdb8c0a2774</uuid>
  <memory unit='KiB'>2097152</memory>
  <currentMemory unit='KiB'>2097152</currentMemory>
  <vcpu placement='static' cpuset='0-1'>2</vcpu>
  <os>
    <type arch='x86_64' machine='q35'>hvm</type>
    <boot dev='hd'/>
  </os>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>destroy</on_crash>
  <devices>
    <emulator>/usr/sbin/wrapper.sh</emulator>
    <controller type='pci' index='0' model='pcie-root'/>
    <controller type='pci' index='1' model='dmi-to-pci-bridge'/>
    <controller type='pci' index='2' model='pci-bridge'/>
    <controller type='usb' index='4' model='nec-xhci'></controller>
    <controller type='sata' index='5'/>
    <memballoon model='virtio'></memballoon>
<!-- VGA Passthrough -->
<!-- NOTE: Needs wrapper script! -->
    <hostdev mode='subsystem' index='3' type='pci' managed='yes'>
      <driver name='vfio'/>
      <source>
        <address domain='0x0000' bus='0x01' slot='0x00' function='0x0'/>
      </source>
    </hostdev>
<!-- Only for troubleshooting! -->
<!--
    <video>
      <model type='qxl' ram='65536' vram='18432' heads='1'/>
      <alias name='video0'/>
    </video>
    <graphics type='spice' autoport='yes'/>
    <input type='tablet' bus='usb'>
      <alias name='input0'/>
    </input>
-->
  </devices>
</domain>
```