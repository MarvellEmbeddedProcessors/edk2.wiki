# I2C / EEPROM
Run following tests to ensure I2C / EEPROM works fine.

This should return a list of valid EEPROM devices on I2C bus. In this tutorial we will use bus 0. Please refer to eeprom help command in order to change bus number. Please note that proper values should be provided by PcdI2cSlaveAddresses and PcdEepromI2cAddresses.

    eeprom list

In case of Armada7040, 0x50 and 0x57 will be available.

Test reading/writing from EEPROM directly to/from UEFI SHELL:

    eeprom write 0x57 0x0 0x0 0x10 -d 0xab

Thereafter, EEPROM memory starting from 0x0 should be filled with
16 bytes equal to 0xab. Check with eeprom read:

    eeprom read 0x57 0x0 0x0 0x20

(Reset board)

These commands can operate on RAM memory as a source/destination as well.
Supposing that we know what is in EEPROM memory (0xab as above), following
procedure will ensure that memory operations work properly:

(copy from EEPROM to RAM)

    eeprom read 0x57 0x0 0x0 0x10 -m 0x200000

(erase data in EEPROM)

    eeprom write 0x57 0x0 0x0 0x10 -d 0xff

(write data back from RAM)

    eeprom write 0x57 0x0 0x0 0x10 -m 0x200000

(read from EEPROM)

    eeprom read 0x57 0x0 0x0 0x10

If the last command returns 0xab bytes (or containing another value fed at the beginning), EEPROM operations works fine.

# SPI flash
Run following tests to ensure that sf command works fine.

Test if controller detects any supported SPI chip. If any is detected, probe command will return its ID.

    sf probe

In case of Armada7040 following output should be seen:

    Detected supported SPI flash with ID=20BA21

Test read/write/erase operations. In order to check correctness of those processes, dmem UEFI Shell utility will be used.

    sf read 0x100000 0x100000 32

Next dump memory filled with data from SPI flash

    dmem 0x100000 0x20

Save output of this command. **(1)**
After that erase another part of SPI flash (remember that erase size should be multiple of erase sector - in case of Armada7040 0x10000).

    sf erase 0xe00000 0x10000

Read into RAM content of erased sector and then print this memory.

    sf read 0x200000 0xe00000 0x100

    dmem 0x200000 0x100

If everything works OK, set of 0xFF bytes should be seen on the screen.
Afterwards, write into erased sector data stored into RAM at 0x100000

    sf write 0x100000 0xe00000 32

Then read data from flash in order to check correctness

    sf read 0x300000 0xe00000 32

    dmem 0x300000 0x20

Compare output with data in point **(1)**
********************
**Optional test - update firmware using XDB.**

While running UEFI on Armada7040, set up connection between XDB and board (use "Try Hot Connect and Stop" debugger option) . Next, load ARMADA7040_EFI.img file with updated firmware into RAM at address 0x1000000. Afterwards run the target and perform following steps.

    sf probe
    sf update 0x1000000 0x0 <size_of_ARMADA7040_EFI.img>

This process may take a few minutes in case linux binaries are embedded into UEFI image. Then reboot the board. If everything works fine UEFI Shell prompt should be seen.
********************
**Update firmware with fupdate command**

Assuming that firmware image of size 0xc16000 bytes is stored at offset 0xe00000 in SPI flash, one can perform below steps to first, download image into Uefi.img file and second, update firmware from this image.

Navigate to one of filesystem (needs rw attributes)

    fs2:

Probe SPI bus in order to gather flash chip response

    sf probe

If supported flash is detected, read image and save it as Uefi.img

    sf readfile Uefi.img 0xe00000 0xc16000

Check if there is new Uefi.img file with proper size

    ls

Afterwards, use fupdate command to update firmware

    fupdate -f Uefi.img

It takes a while for SPI flash controller to update image, especially if file size is big. If everything works OK, after reboot, one should be able to see updated firmware.

#USB

In order to check if USB is working properly, plug in two non-empty USB DOK (usb2 or usb3 compatible) and boot UEFI Shell. View mapping table and see if there are new filesystems' mapping connected with PciRoot/Pci/USB/ devices.

    map

**NOTE:** Mappings may vary between resets.

**NOTE:** USB DOKs must be FAT formatted in order to work properly.

Assuming that fs0: and fs1: are filesystems on DOK1 and DOK2 respectively, navigate to DOK1:

    fs0:

Check information about this volume:

    vol

List content:

    ls

Copy some file between DOK's and name it file.test:

    cp <file_name> fs2:file.test

e.g:

    cp boot.nsh fs2:file.test

Then navigate to DOK2:

    fs1:

and view content:

    ls

There should be file.test if everything is working OK.

Reset the board and compare the contents of the DOK's.

**NOTE:** If there is no fs mapping after hot-plugging STICK run following command:

    map -u

### Booting Linux from USB DOK

Assuming that on USB DOK there are Linux kernel named `Linux.efi` and dtb named `devicetree.dtb`, we can test booting Linux from USB DOK.

Firstly, find your memory stick using map command:

    map

There should be filesystem assigned to device PciRoot()/Pci()/USB()/HD(). For the purpose of this tutorial, let's assume that it is named "fs1:". Navigate there:

    fs1:

Check if there is present linux kernel and dtb:

    ls

Boot Linux:

    Linux.efi dtb=devicetree.dtb console=ttyS0,115200 [optionally another bootargs]

e.g:

    Linux.efi dtb=devicetree.dtb root=/dev/nfs rw nfsroot=10.2.0.102:/nfsroot/users/mw/br-armv8-le-1/ ip=10.2.2.237:10.2.0.102:10.2.0.254:255.255.0.0:marvell:eth1:off console=ttyS0,115200 earlyprintk=ttyS0,115200 rootwait

#SATA

In order to check if SATA is working properly, plug in SATA Hard Disk Drive and boot UEFI Shell. View mapping table and see if there are new filesystems' mapping connected with PciRoot/Pci/Sata/ devices.

    map

**NOTE:** Mappings may vary between resets.

**NOTE:** SATA HDD must be FAT formatted in order to work properly.

**NOTE:** If HDD has multiple partitions, those will be seen as separate FSes.

### Managing files on two HDD partitions

Assuming that HDD has two partitions - fs1: and fs2: are filesystems on those partitions navigate to partition 1:

    fs1:

Check information about this volume:

    vol

List content:

    ls

Copy some file between partitions and name it file.test:

    cp <file_name> fs2:file.test

e.g:

    cp boot.nsh fs2:file.test

Then navigate to DOK2:

    fs2:

and view content:

    ls

There should be file.test if everything is working OK.

Reset the board and compare the contents of FSes.

### Copying file between SATA HDD and USB DOK

Assuming that we have DOK inserted into one of USB port and its filesystem is mapped as FS0: in UEFI, we can perform following test.

Copy some file between HDD and USB DOK. Name it file.test:

    cp <file_name> fs0:file.test

e.g:

    cp Image fs0:file.test

Then navigate to DOK2:

    fs0:

and view content:

    ls

There should be file.test on USB DOK if everything is working OK.

### Booting Linux from SATA HDD

Assuming that Linux kernel named `Linux.efi` and dtb named `devicetree.dtb` is present on TFTP server (not obligatory - those files may be present at disk so far) , we can test booting Linux from SATA HDD.

Firstly, find your HDD using map command:

    map

There should be filesystem assigned to device PciRoot()/Pci()/Sata()/HD(). For the purpose of this tutorial, let's assume that it is named "fs1:". Navigate there:

    fs1:

Configure network interface:

    ifconfig -s eth<interface_number> dhcp

e.g.

    ifconfig -s eth2 dhcp

Download kernel Image:

    tftp <serverip> <path/to/Image>

e.g.

    tftp 10.2.0.102 users/jsd/a7040_rz/Image Linux.efi

Download dtb:

    tftp <serverip> <path/to/dtb>

e.g.

    tftp 10.2.0.102 users/jsd/a7040_rz/armada-7040-db-router.dtb devicetree.dtb

Boot Linux:

    Linux.efi dtb=devicetree.dtb console=ttyS0,115200 [optionally another bootargs]

e.g:

    Linux.efi dtb=devicetree.dtb root=/dev/nfs rw nfsroot=10.2.0.102:/nfsroot/users/mw/br-armv8-le-1/ ip=10.2.2.237:10.2.0.102:10.2.0.254:255.255.0.0:marvell:eth1:off console=ttyS0,115200 earlyprintk=ttyS0,115200 rootwait

### SD/MMC

In order to check if SD/MMC is working properly, inser SD card into slot and boot UEFI Shell. View mapping table and see if there are new filesystems' mapping connected with PciRoot/Pci/Sd/ devices.

    map

**NOTE:** Mappings may vary between resets.

**NOTE:** Sd card must be FAT formatted in order to work properly.

### Managing files on SD card

Assuming that fs1: is mapping of SD card, navigate there:

    fs1:

Check information about this volume:

    vol

List content:

    ls

### Copying file between SD card and USB DOK

Assuming that we have DOK inserted into one of USB port and its filesystem is mapped as FS0: in UEFI, we can perform following test.

Copy some file between SD card and USB DOK. Name it file.test:

    cp <file_name> fs0:file.test

e.g:

    cp Image fs0:file.test

Then navigate to DOK2:

    fs0:

and view content:

    ls

There should be file.test on USB DOK if everything is working OK.

### Booting Linux from SD card

Assuming that Linux kernel named `Linux.efi` and dtb named `devicetree.dtb` is present on TFTP server (not obligatory - those files may be present at SD card so far), we can test booting Linux from SD card.

Firstly, find your card using map command:

    map

There should be filesystem assigned to device PciRoot()/Pci()/Sd()/HD(). For the purpose of this tutorial, let's assume that it is named "fs1:". Navigate there:

    fs1:

Configure network interface:

    ifconfig -s eth<interface_number> dhcp

e.g.

    ifconfig -s eth2 dhcp

Download kernel Image:

    tftp <serverip> <path/to/Image>

e.g.

    tftp 10.2.0.102 users/jsd/a7040_rz/Image Linux.efi

Download dtb:

    tftp <serverip> <path/to/dtb>

e.g.

    tftp 10.2.0.102 users/jsd/a7040_rz/armada-7040-db-router.dtb devicetree.dtb

Boot Linux:

    Linux.efi dtb=devicetree.dtb console=ttyS0,115200 [optionally another bootargs]

e.g:

    Linux.efi dtb=devicetree.dtb root=/dev/nfs rw nfsroot=10.2.0.102:/nfsroot/users/mw/br-armv8-le-1/ ip=10.2.2.237:10.2.0.102:10.2.0.254:255.255.0.0:marvell:eth1:off console=ttyS0,115200 earlyprintk=ttyS0,115200 rootwait

### Card detection

Assuming there is no card inserted into slot, we can check detection mechanism.

Check file systems' mapping, before inserting card:

    map

Then, insert SD card into slot and remap filesystems

   map -u

There should appear filesystem connected with SD card.

#Firmware update

### Firmware update from USB stick
Assuming that there is proper UEFI image named `flash-image.bin` on USB stick, updating firmware may be performed from it.

Firstly, find your memory stick using map command:

    map

There should be filesystem assigned to device PciRoot()/Pci()/USB()/HD(). For the purpose of this tutorial, let's assume that it is named "fs0:". Navigate there:

    fs0:

Check if there is present UEFI image:

    ls

Update firmware:

    fupdate -f flash-image.bin

### Firmware update from USB stick 2 (multi-feature test)
Assuming there are two sticks plugged into USB ports (and mapped to fs0: and fs1:), we can test sf, fupdate and usb system while rewritting firmware image. Peform following steps:

Navigate to first stick filesystem:

    fs0:

Assuming there is enough space for Uefi image on USB memory, we can store old firmware on stick:

    sf probe
    sf readfile UEFI.img 0x0 <UEFI_image_size>

e.g:

    sf readfile UEFI.img 0x0 4412408

Check if there is new UEFI.img file:

    ls

Copy firmware image between USB sticks:

    cp UEFI.img fs1:UEFI.img

Navigate to fs1: and check content:

    fs1:
    ls

There should be UEFI.img binary file.

Next, reset board and then break old firmware by erasing first 0x10000 bytes of flash memory:

    sf probe
    sf erase 0x0 0x10000

Navigate to fs1:

    fs1:

Finally, use fupdate command to update firmware from USB stick:

    fupdate -f UEFI.img

Reset board. If everything is OK, board should successfully reboot.

### Update firmware from network

Navigate to one of filesystems (in this tutorial it is fs2:)

    fs2:

Set up one of network interfaces via DHCP

    ifconfig -s <ethX> dhcp

eg:

    ifconfig -s eth0 dhcp

Check if network settings are correct:

    ifconfig -l

Then use fupdate command with '-t' flag in order to update firmware with image from TFTP server

    fupdate -t <Host> <RemoteFilePath>

e.g:

    fupdate -t 10.2.0.102 users/jsd/a7040_rz/flash-image.bin

#ComPhy
In order to test ComPhyLib in UEFI, we will use 2 USB sticks, PCIe network card and Linux kernel.

Firstly prepare hardware:
 - Plug two sticks into USB ports
 - Plug e1000 network card into PCIe Port 2 (SerDes Lane 5)

Then, after burning UEFI, run following command in order to check if USB sticks are visible in Shell:

    map

Next, boot Linux according to **Booting Linux from USB DOK** - setting bootargs properly in order to mount via NFS using e1000 card, e.g:


    Linux.efi dtb=devicetree.dtb root=/dev/nfs rw nfsroot=10.2.0.102:<path/to/nfs/filesystem> ip=10.2.2.237:10.2.0.102:10.2.0.254:255.255.0.0:marvell:eth3:off console=ttyS0,115200 earlyprintk=ttyS0,115200 rootwait

Check in logs, if kernel discovered two sticks and PCIe network card. It should also mounted successfully via NFS.

*Example logs:*

    (...)    
    [    2.688985] e1000: Intel(R) PRO/1000 Network Driver - version 7.3.21-k8-NAPI    
    [    2.696070] e1000: Copyright (c) 1999-2006 Intel Corporation.    
    [    2.701887] e1000e: Intel(R) PRO/1000 Network Driver - 3.2.6-k    
    [    2.707750] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.    
    [    2.713750] e1000e 0000:01:00.0: enabling device (0000 -> 0002)    
    [    2.720068] e1000e 0000:01:00.0: Interrupt Throttling Rate (ints/sec) set to dynamic conservative mode    
    [    2.729482] e1000e 0000:01:00.0 0000:01:00.0 (uninitialized): Failed to initialize MSI-X interrupts.  Falling back to MSI interrupts.    
    [    2.741574] e1000e 0000:01:00.0 0000:01:00.0 (uninitialized): Failed to initialize MSI interrupts.  Falling back to legacy interrupts.    
    [    2.865205] e1000e 0000:01:00.0 eth3: registered PHC clock    
    [    2.870730] e1000e 0000:01:00.0 eth3: (PCI Express:2.5GT/s:Width x1) 00:1b:21:62:f9:38    
    [    2.878688] e1000e 0000:01:00.0 eth3: Intel(R) PRO/1000 Network Connection    
    [    2.885609] e1000e 0000:01:00.0 eth3: MAC: 3, PHY: 8, PBA No: E25867-006    
    [    2.892390] igb: Intel(R) Gigabit Ethernet Network Driver - version 5.3.0-k    
    [    2.899386] igb: Copyright (c) 2007-2014 Intel Corporation.    
    (...)    
    [    4.660862] sd 3:0:0:0: [sda] 3915776 512-byte logical blocks: (2.00 GB/1.86 GiB)    
    [    4.668816] sd 3:0:0:0: [sda] Write Protect is off    
    [    4.674081] sd 3:0:0:0: [sda] No Caching mode page found    
    [    4.679440] sd 3:0:0:0: [sda] Assuming drive cache: write through    
    [    4.687856]  sda: sda1    
    [    4.691269] sd 3:0:0:0: [sda] Attached SCSI removable disk    
    [    4.734893] scsi 2:0:0:0: Direct-Access     Kingston DataTraveler 3.0 PMAP PQ: 0 ANSI: 6    
    [    5.612059] e1000e: eth3 NIC Link is Up 100 Mbps Full Duplex, Flow Control: Rx/Tx    
    [    5.619699] e1000e 0000:01:00.0 eth3: 10/100 speed: disabling TSO    
    [    5.647166] IP-Config: Complete:    
    [    5.650412]      device=eth3, hwaddr=00:1b:21:62:f9:38, ipaddr=10.2.2.237, mask=255.255.0.0, gw=10.2.0.254    
    [    5.660130]      host=marvell, domain=, nis-domain=(none)    
    [    5.665565]      bootserver=10.2.0.102, rootserver=10.2.0.102, rootpath=    
    [    5.869344] sd 2:0:0:0: [sdb] 15364416 512-byte logical blocks: (7.86 GB/7.32 GiB)    
    [    5.877074] sd 2:0:0:0: [sdb] Write Protect is off    
    [    5.882024] sd 2:0:0:0: [sdb] No Caching mode page found    
    [    5.887377] sd 2:0:0:0: [sdb] Assuming drive cache: write through    
    [    5.919321]  sdb: sdb1    
    [    5.922665] sd 2:0:0:0: [sdb] Attached SCSI removable disk    
    (...)    
    [    5.962755] VFS: Mounted root (nfs filesystem) on device 0:15.    
    (...)    
    Starting network...    
    ip: RTNETLINK answers: File exists    
    Starting lighttpd: OK    
    Starting vsftpd: OK    
    Starting SMB services: done    
    Starting NMB services: done    

    Welcome to Buildroot    
    buildroot login: root    
    #    

# Network
### Basic operation
##### eth0
On first, list interfaces:

    ifconfig -l

Number of interfaces (and their state) depends on PCD configuration. As for r20160422 release, three interfaces are present: eth0 (always-up SFP), eth1 (always-up switch), eth2 (onboard rj-45). State of the latter should change if cable is plugged/unplugged ("Media present"). 

Setup eth0 interface:

    ifconfig -s eth0 static <ip addr> <netmask> <gateway ip>

e.g:

    ifconfig -s eth0 static 10.2.2.103 255.255.0.0 10.2.0.254

Alternatively, interface can be setup via DHCP:

    ifconfig -s eth0 dhcp

In order to check TX/RX path send ping to another machine:

    ping -_s <ip address of interface> <destination address>

e.g:

    ping -_s 10.2.2.103 10.2.0.102

'ping' will provide information if transmission was succesful. 

Additionally, 'tftp' command is available. Following example downloads file to filesystem fsX:

    fsX:
    tftp <ip address of server> <filename on server> <filename locally>

eg:

    fs0:
    FS1:\> tftp 10.2.0.102 users/jsd/a7040_rz/u-boot-spl.bin spl.bin

### Peridot
##### eth1
In order to check if switch is working properly, following test may be performed.

Insert network cable into first switch port and then configure interface:

    ifconfig -s eth1

Check network configuration:

    ifconfig -l eth1

Try to ping some address:

    ping -_s <ip address of interface> <destination address>

e.g:

    ping -_s 10.2.2.155 10.2.0.102

'ping' will provide information if transmission was succesful.

Change switch port (e.g. insert cable into port 4 of Peridot switch)

Check network configuration:

    ifconfig -l eth1

Navigate to some filesystem:

    fs1:

Perform downloading file from tftp server:

    tftp <ip address of server> <filename on server> <filename locally>

eg:

    FS1:\> tftp 10.2.0.102 users/jsd/a7040_rz/flash-image.bin flash-image.bin

Finally, change port one more time (e.g. insert cable into port 7 of Peridot switch) and combine above tests.

Check network configuration:

    ifconfig -l eth1

Try to ping some address:

    ping -_s <ip address of interface> <destination address>

e.g:

    ping -_s 10.2.2.155 10.2.0.102

'ping' will provide information if transmission was succesful. Then navigate to some filesystem:

    fs1:

Perform downloading file from tftp server:

    tftp <ip address of server> <filename on server> <filename locally>

eg:

    FS1:\> tftp 10.2.0.102 users/jsd/a7040_rz/flash-image.bin flash-image.bin

##### eth2
On first, list interfaces:

    ifconfig -l

Number of interfaces (and their state) depends on PCD configuration. As for r20160422 release, three interfaces are present: eth0 (always-up SFP), eth1 (always-up switch), eth2 (onboard rj-45). State of the latter should change if cable is plugged/unplugged ("Media present"). 

Setup eth2 interface:

    ifconfig -s eth2 static <ip addr> <netmask> <gateway ip>

e.g:

    ifconfig -s eth2 static 10.2.2.103 255.255.0.0 10.2.0.254

Alternatively, interface can be setup via DHCP:

    ifconfig -s eth2 dhcp

In order to check TX/RX path send ping to another machine:

    ping -_s <ip address of interface> <destination address>

e.g:

    ping -_s 10.2.2.103 10.2.0.102

'ping' will provide information if transmission was succesful. 

Additionally, 'tftp' command is available. Following example downloads file to filesystem fsX:

    fsX:
    tftp <ip address of server> <filename on server> <filename locally>

eg:

    fs0:
    FS1:\> tftp 10.2.0.102 users/jsd/a7040_rz/u-boot-spl.bin spl.bin

### Booting Linux from network

Firstly, list interfaces:

    ifconfig -l

Set address statically or using dhcp

    ifconfig -s eth0 dhcp

It may take a few second until it's finalized. Then check port's status

    ifconfig -l

Find filesystem, where the files will be downloaded:

    map -u

Navigate there. For purpose of this tutorial, let's choose fs3:

    fs1:

Download Image:

    tftp <serverip> <path/to/Image>

e.g.

    tftp 10.2.0.102 users/bsz/Image Linux.efi

Download dtb:

    tftp <serverip> <path/to/dtb>

e.g.

    tftp 10.2.0.102 users/bsz/devicetree.dtb devicetree.dtb

Boot Linux:

    Linux.efi dtb=devicetree.dtb console=ttyS0,115200 [optionally another bootargs]

e.g:

    Linux.efi dtb=devicetree.dtb root=/dev/nfs rw nfsroot=10.2.0.102:/nfsroot/users/mw/br-armv8-le-1/ ip=10.2.2.237:10.2.0.102:10.2.0.254:255.255.0.0:marvell:eth1:off console=ttyS0,115200 earlyprintk=ttyS0,115200 rootwait