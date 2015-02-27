Front panel: bus 3
Front panel (card reader): bus 3
Row 1 (topmost, above DVI): bus 3
Middle (intel ethernet): bus 3
Down (Asrock ethernet): bus 5

Find out which USB bus is which PCI device:
cat /sys/bus/usb/devices/usbX/serial

compare to lspci -nn | grep USB

00:14.0 USB controller [0c03]: Intel Corporation 9 Series Chipset Family USB xHCI Controller [8086:8cb1]
00:1a.0 USB controller [0c03]: Intel Corporation 9 Series Chipset Family USB EHCI Controller #2 [8086:8cad]
00:1d.0 USB controller [0c03]: Intel Corporation 9 Series Chipset Family USB EHCI Controller #1 [8086:8ca6]
0b:00.0 USB controller [0c03]: ASMedia Technology Inc. ASM1042A USB 3.0 Host Controller [1b21:1142]


bus 1: 0000:00:1a.0
bus 2: 0000:00:1d.0
bus 3: 0000:00:14.0
bus 4: 0000:00:14.0
bus 5: 0000:0b:00.0
bus 6: 0000:0b:00.0

So:
00:14.0 USB controller [0c03]: Intel Corporation 9 Series Chipset Family USB xHCI Controller [8086:8cb1]
-> bus 3 & 4
00:1a.0 USB controller [0c03]: Intel Corporation 9 Series Chipset Family USB EHCI Controller #2 [8086:8cad]
-> bus 1
00:1d.0 USB controller [0c03]: Intel Corporation 9 Series Chipset Family USB EHCI Controller #1 [8086:8ca6]
-> bus 2
0b:00.0 USB controller [0c03]: ASMedia Technology Inc. ASM1042A USB 3.0 Host Controller [1b21:1142]
-> bus 5 & 6