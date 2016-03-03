### r20160302

######edk2-r20160302
  https://github.com/MarvellEmbeddedProcessors/edk2/commits/edk2-r20160302
######opp-r20160302
  https://github.com/MarvellEmbeddedProcessors/edk2-open-platform/commits/opp-r20160302

It comprises multi board support (APN806-DB and Armada7040-rz-DB) with PinMux library, SPI, I2C drivers and shell commands allowing to control SPI flash, eeprom and update firmware.

Detailed list of new features:

* PinMux Library
    - configurable via PCD
    - allow defining single APN806 (Z1/A0) or APN806 + CP110 setups in boards' .dec files
    - easy to expand to support multi-chips configurations in future
* I2C
    - I2C master driver
    - Eeprom driver
    - Both Eeprom and master settings are configured using PCD entries
    - Shell command 'eeprom' allowing to read/write from/to I2C
* SPI
    - SPI master driver
    - SPI flash driver
    - Both flash and master settings are configured using PCD entries
    - Shell command 'sf' allowing to read/write from/to SPI flash both using physical addresses and filenames
* Ramdisk
    - Import and adjust ramdisk driver
    - Enable 64MB dynamically allocated space for virtual filesystem - handful for storing files read from
      SPI flash and from TFTP once the network is enabled
* Firmware update command
    - Add 'fupdate' command allowing burning new firmware in SPI flash directly from local filesystem or TFTP path
* Allow booting linux using JTAG
    - Add virtual volume support - linux binaries wrapped into uefi binary can be loaded to memory using JTAG and
      booted using EFI_STUB capability of Linux kernel
* Documentation
    - User guide and porting guide for each added feature as a part of platform support

Known issues:
Linux cannot boot successfully with PCSI (SMP) and PCIE enabled. This limitation will be removed after integration with ATF.
