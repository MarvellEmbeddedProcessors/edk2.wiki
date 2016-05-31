### r20160530

######edk2-r20160530
  https://github.com/MarvellEmbeddedProcessors/edk2/commits/edk2-r20160530
######opp-r20160530
  https://github.com/MarvellEmbeddedProcessors/edk2-open-platform/commits/opp-r20160530

Release comprise fixed sd/mmc support with WA for faulty multiblock read/write command, as well as multi-bus I2C support and improved eeprom command. Also Joe's fixes and improvements that helped verify more I2c buses and eMMC operation are included.

List of improvements:
* SD/MMC
    - align edk2 code to mainline
    - adjust generic code (enable PIO, disable voltage switching and more)
    - fix SD/MMC and PHY initialization
* I2C
    - add multi-bus support
    - adjust eeprom command
    - update porting guide
* SATA
    - add post-review improvement regarding CP110-A0 sata quirk

Known issues:
https://github.com/MarvellEmbeddedProcessors/edk2/issues

### r20160509

######edk2-r20160509
  https://github.com/MarvellEmbeddedProcessors/edk2/commits/edk2-r20160509
######opp-r20160509
  https://github.com/MarvellEmbeddedProcessors/edk2-open-platform/commits/opp-r20160509

Release comprises fixed SATA support, remvoed ICU library and also improvements already sent upstream in v4 revision.

List of improvements:
* SATA
    - Implement quirk via PciEmulation, so that SAM bit in CAP register is properly
      interpreted
    - Improve Serdes initialization for SATA in ComPhy
    - Remove polling on PxCMD.FR flag setting in MdedulePkg/AtaAtapiPassThru
* ICU library
    - Remove after moving it to ATF
* I2C/Eeprom
    - Simplify GUID handling
* MppLib
    - Fix possible usage of uninitialized memory
* Fupdate
    - Allow dynamic CRC calculation

### r20160422

######edk2-r20160422
  https://github.com/MarvellEmbeddedProcessors/edk2/commits/edk2-r20160422
######opp-r20160422
  https://github.com/MarvellEmbeddedProcessors/edk2-open-platform/commits/opp-r20160422

Release comprises all PHASE3 features, support for A70x0 A0 board and improvement in network performance.

List of improvements:
* Support for A70x0_rz A0 board
    - Create configuration file and build path based on A7040_rz Z1 platform
* Improve network performance
    - Fix tftp driver (patch in edk2 tree)
    - About 80 seconds reduced to ~25 on 10 MB of downloading data
* Full SOHO switch and SFP support
    - Alter ComPhyLib in order to initialize SGMII
    - Modify MvPhyDxe
* SATA
    - Improve PciEmulation driver to support SATA controllers
    - Enable SATA port for PciEmulation (the same approach as with XHCI)
* SD/MMC driver
    - SdMmcPassThru protocol implementation compatible with XENON driver
    - PciEmulation driver will be used to emulate XENON controller as PCI
      device (the same approach as with XHCI)
* Post review fixes

Known issues:
  https://github.com/MarvellEmbeddedProcessors/edk2/issues

### r20160412 - Intermediate

######edk2-r20160412
  https://github.com/MarvellEmbeddedProcessors/edk2/commits/edk2-r20160412
######opp-r20160412
  https://github.com/MarvellEmbeddedProcessors/edk2-open-platform/commits/opp-r20160412

Intermediate release comprise all post-review fixes of r20160408 (except for Pp2Dxe patches), 

List of improvements:
* Pp2Dxe
    - Re-enable second port usage. Although transfer-drop issue persists, after fixes
      the second port is fully operational and doesn't interfere with first one.
* Post review fixes
    - Minor corrections according to review (documentation, comments and cleanup)
* Reduce image size to 0.9MB (~1.1MB with ATF)
    - Boot time decreased to 3.63s after building with RELEASE flag (5.71s with DEBUG)
* Remove edk2-build.sh script and documentation
    - Now all modified code is in OpenPlatformPkg

Known issues:
  https://github.com/MarvellEmbeddedProcessors/edk2/issues

### r20160408

######edk2-r20160408
  https://github.com/MarvellEmbeddedProcessors/edk2/commits/edk2-r20160408
######opp-r20160408
  https://github.com/MarvellEmbeddedProcessors/edk2-open-platform/commits/opp-r20160408

Release comprises functional network support, rebased on the newest edk2-2016.04 and OPP branch submitted to mainline as v2, with firmware update command from file and network (PHASE 3 feature), post review fixes and comphy rework.

List of improvements:
* Rebase on v2 branch
    - Replace uart driver with NS-16550 library
    - Lots of minor fixes
    - Fix build and operation when building with 'RELEASE' flag
* Pp2Dxe
    - Enabled dhcp, boot linux from tftp and firmware update
    - Finalize cleanup
* Mdio & MDIO
    - Update printing information and debug messages, add comments
    - Change way of initialization and PCD description
* Comphy + UTMI
    - Split UTMI into separate library
    - Rework PCD representation according to review
* Firmware update
    - Fix regression after rebase due to changes in Shell code

Known issues:
- After the data is downloaded to UEFI with network, its speed decreases significantly. No impact on data integrity.
- Unable to mount to NFS via e1000 after building with 'RELEASE' flag

### r20160330

######edk2-r20160330
  https://github.com/MarvellEmbeddedProcessors/edk2/commits/edk2-r20160330
######opp-r20160330
  https://github.com/MarvellEmbeddedProcessors/edk2-open-platform/commits/opp-r20160330

Release comprises network support (with persisting TX issue) - MDIO, PHY, Pp2Dxe drivers, ComPhy + Utmi libraries, Parsing PCD helper librar, ICU and Reset libraries.

List of improvements:
* Pp2Dxe
    - Ingress enabled, egress with issues
* Mdio
    - Enable SMI bus control and phy configuration
* Phy
    - Configuration of 1512 phy
* Comphy + UTMI
    - Generic driver - up to 4 chips configurable
    - Configuration of AP806 and CP110 - PCIe, XHCI, SGMII enabled
    - SATA needs enhancments along with AHCI driver
    - Flexible Utmi configuration
* Others
    - Parsing PCD helper library for obtaining resources stored as strings
      in PCD's - updated PciEmulation
    - Reset library - enables rebooting from uefi shell
    - Fix for Mpp library according to remarks after phase 1
    - ICU library

Known issue:
- Although marked as sent, TX packets do not reach host.
- 1512 phy can be configured as rgmii only.

### r20160321 - Intermediate

######edk2-r20160321
  https://github.com/MarvellEmbeddedProcessors/edk2/commits/edk2-r20160321
######opp-r20160321
  https://github.com/MarvellEmbeddedProcessors/edk2-open-platform/commits/opp-r20160321

Update comprises rebase onto new baseline, submitted to linaro tree (2016.03). It consists of all hitherto support with booting linux example, as well as build script and howto. New feature is XHCI support.

List of improvements:
* Branch
    - Rebased onto 2016.03 edk2
* XHCI
    - Add XHCI support basing on new PciEmulation driver with generic way of PCD parsing

### r20160316 - Intermediate

######edk2-r20160316
  https://github.com/MarvellEmbeddedProcessors/edk2/commits/edk2-r20160316
######opp-r20160316
  https://github.com/MarvellEmbeddedProcessors/edk2-open-platform/commits/opp-r20160316

Update comprises small fixes after second round of Marvell review and rework of MppLib (change of PCD layout and the driver itself).

### r20160312 - Intermediate

######edk2-r20160312
  https://github.com/MarvellEmbeddedProcessors/edk2/commits/edk2-r20160312
######opp-r20160312
  https://github.com/MarvellEmbeddedProcessors/edk2-open-platform/commits/opp-r20160312

It comprises reworked branch according to Marvell review of r20160302 with SEC phase removal for ATF integration.

Detailed list of improvements:

* Branch
    - Improve commit logs to follow linaro edk2 convention
    - Squash commits for each funtionality
    - Add common Marvell.dec file for all current and future platforms
    - Add features in convention: one commit for adding support and documentation,
      second one for enabling on boards
    - Each new PCD is documented in a same commit
* Documentation
    - Update and cleanup
    - Move to Documentation/Marvell
    - Split porting guide and driver guidelines
* ATF
    - Remove SEC phase, doimage and spl binaries - bootable flash
      image should be built from ATF level now
* MppLib
    - Remove all references to PinMux
    - Rework code to be generic for all Marvell platforms
    - Up to 4 chips supported
* I2C
    - Add inline comments
    - Cleanup code
    - Remove unnecessary flags from eeprom command
* SPI
    - Add inline comments
    - Cleanup code
    - Remove unnecessary flags from sf command
* Firmware update command
    - Add header and magic verification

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
