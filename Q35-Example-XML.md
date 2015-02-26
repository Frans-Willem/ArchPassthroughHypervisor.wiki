# Example XML using wrapper script.
Uses the [Wrapper script](Wrapper-script)
```xml
<domain type='kvm' xmlns:qemu='http://libvirt.org/schemas/domain/qemu/1.0'>
  <name>q35-test</name>
  <uuid>11dbdcdd-4c3b-482b-8903-9bdb8c0a2774</uuid>
  <memory unit='KiB'>2097152</memory>
  <currentMemory unit='KiB'>2097152</currentMemory>
  <vcpu placement='static' cpuset='0-1'>2</vcpu>
  <os>
    <type arch='x86_64' machine='q35'>hvm</type>
    <!-- Feel free to remove this after initial boot -->
    <bootmenu enable='yes'/>
  </os>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>destroy</on_crash>
  <devices>
    <emulator>/usr/sbin/qemu-system-x86_64-vga</emulator>
    <controller type='pci' index='0' model='pcie-root'/>
    <controller type='pci' index='1' model='dmi-to-pci-bridge'/>
    <controller type='pci' index='2' model='pci-bridge'/>
<!-- USB3 controller: xHCI -->
    <controller type='usb' index='0' model='nec-xhci'></controller>
<!-- Do we need this SATA controller? -->
    <!-- <controller type='sata' index='4'/> -->
<!-- VirtIO SCSI: all benefits of virtio-blk, but better: http://www.ovirt.org/Features/Virtio-SCSI -->
    <controller type='scsi' index='0' model='virtio-scsi' />
    <memballoon model='virtio'></memballoon>
<!-- network -->
    <interface type='bridge'>
      <mac address='de:ad:be:ef:00:01'/>
      <source bridge='br0'/>
      <model type='virtio'/>
    </interface>
<!-- Sound -->
    <sound model='ac97' />
<!-- Disks -->
    <disk type='file' device='cdrom'>
      <driver name='qemu' type='raw'/>
      <source file='/var/lib/libvirt/images/win8.1.iso'/>
      <target dev='sda' bus='scsi'/>
      <readonly/>
      <!-- make sure each drive has it's own target, not unit number, else it won't be bootable! -->
      <address type='drive' controller='0' bus='0' target='0' unit='0'/>
    </disk>
    <disk type='block' device='disk'>
      <driver name='qemu' type='raw' cache='none' io='native'/>
      <source dev='/dev/sdb'/>
      <target dev='sdb' bus='scsi'/>
      <!-- make sure each drive has it's own target, not unit number, else it won't be bootable! -->
      <address type='drive' controller='0' bus='0' target='1' unit='0'/>
    </disk>
<!-- virtio drivers as old IDE style, so windows install can access them -->
    <disk type='file' device='cdrom'>
      <driver name='qemu' type='raw' cache='none'/>
      <source file='/var/lib/libvirt/images/virtio.iso'/>
      <readonly/>
      <target dev='hda'/>
    </disk >
<!-- VGA Passthrough -->
<!-- NOTE: Needs wrapper script! -->
<!-- NOTE: Needs to be first hostdev! -->
    <hostdev mode='subsystem' index='3' type='pci' managed='yes'>
      <driver name='vfio'/>
      <source>
        <address domain='0x0000' bus='0x01' slot='0x00' function='0x0'/>
      </source>
    </hostdev>
<!-- Mouse and keyboard -->
    
    <hostdev mode='subsystem' type='usb' managed='yes'>
      <source>
        <vendor id='0x046d'/>
        <product id='0xc00c'/>
      </source>
    </hostdev>
    <hostdev mode='subsystem' type='usb' managed='yes'>
      <source>
        <vendor id='0x046d'/>
        <product id='0xc315'/>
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