# TP-Link Archer MR600 V2 (EU): Software-Only OpenWrt Installation Research

An experimental project documenting the investigation and successful software-only installation of OpenWrt on a TP-Link Archer MR600 V2 (EU), without using a UART adapter, serial console, or additional hardware.

The goal is to explore whether the stock TP-Link firmware can be replaced with OpenWrt entirely through software, using an existing root shell, the router's own flash interface, and network-based file transfers.

## Project overview

The TP-Link Archer MR600 V2 is based on the MediaTek MT7621 platform and uses a MIPS32 little-endian architecture.

The conventional installation and recovery process can involve serial-console access. This project investigates an alternative approach that avoids opening the router or purchasing additional hardware.

The investigation involved:

- Inspecting the stock Linux environment and kernel configuration.
- Identifying the router's MTD flash partitions.
- Extracting and examining TP-Link's firmware-management components.
- Reverse-engineering MIPS ELF binaries using Python, pyelftools, and Capstone.
- Examining the firmware verification and flashing routines.
- Inspecting the U-Boot bootloader and its network-boot capabilities.
- Transferring firmware and binaries between Windows and the router using TFTP.
- Investigating the vendor's low-level flash interface.
- Attempting a software-only transition to OpenWrt.

## Installation outcome

OpenWrt's LuCI web interface successfully appeared after the experimental installation procedure.

The experiment was performed without:
- A USB-to-TTL adapter.
- UART or serial-console access.
- Opening the router.
- An external SPI programmer.
- Additional hardware purchases.

This is a result from one physical router. Independent reproduction and complete post-installation hardware validation have not yet been established.

## Technical discoveries

### 1. Stock firmware environment

The original firmware exposed a root shell running on:

- SoC: MediaTek MT7621
- Architecture: MIPS32
- Endianness: Little-endian
- Kernel: Linux 3.10.14
- Flash type: NOR
- Flash capacity: 16 MiB

The stock kernel configuration showed:

```text
# CONFIG_KEXEC is not set
```

This ruled out using the existing kernel's KEXEC facility for a conventional software-based RAM boot.

### 2. Firmware upgrade implementation

The stock web interface referenced two endpoints:

```text
/cgi/softup
/cgi/softburn
```

Inspection of the HTTP server and TP-Link management library revealed firmware-related functions, including:

```text
rdp_pre_verifyFirmware
rdp_verifyFirmware
rdp_updateFirmware

rsl_sys_pre_verifyFirmware
rsl_sys_verifyFirmware
rsl_sys_updateFirmware

oal_sys_writeAppFlash
oal_sys_writeAppBootFlash

readFlash
writeFlash
```

The investigation also identified firmware checks involving image integrity, signatures, hardware identifiers, product compatibility and firmware versions.

### 3. Bootloader investigation

The extracted bootloader identified itself as:

```text
U-Boot 1.1.3
```

Its embedded strings included options for loading Linux into SDRAM using TFTP.

This was an important discovery because it demonstrated that the bootloader contains network-based temporary boot functionality, even though the original running kernel does not support KEXEC.

### 4. Flash interface

The stock system exposed:

```text
/dev/flash0
```

A proprietary flash-writing implementation was identified in TP-Link's management library.

The investigated firmware-writing path used a destination offset of:

```text
0x020000
```

The exact write-driver semantics, failure behaviour and independent read-back verification still require further auditing.

## Tools used

- Windows 11
- Windows PowerShell and Command Prompt
- BusyBox
- TFTP / Tftpd64
- Python 3.11
- pyelftools
- Capstone
- MIPS ELF binaries
- OpenWrt firmware images

## Project status

This repository is a research record, not yet a validated universal installation guide.

The following work remains:

- Document the exact method used to obtain the initial root shell.
- Publish auditable source code for the installation helper.
- Independently verify the proprietary flash-writing interface.
- Add complete post-installation hardware information.
- Validate 2.4 GHz and 5 GHz wireless operation.
- Validate LTE modem functionality and mobile data connectivity.
- Test reboot behaviour and future OpenWrt upgrades.
- Obtain independent reproduction on another MR600 V2 (EU).

## Safety notice

Firmware modification can permanently damage a router.

The experimental installation method described here should not be treated as a guaranteed or officially supported procedure.

Do not execute opaque flashing binaries or reuse flash-writing commands without independently reviewing their source, image compatibility, partition boundaries and recovery implications.

The bootloader and radio calibration data are particularly important to preserve.

## Contributing

MR600 V2 (EU) owners, OpenWrt developers and embedded Linux enthusiasts are welcome to review the findings.

Useful contributions include:

- Device-tree corrections.
- Flash-layout verification.
- Firmware-image analysis.
- MIPS reverse-engineering.
- Recovery-method documentation.
- Independent installation testing.

The long-term objective is to establish a reliable, auditable software-only OpenWrt installation method for the Archer MR600 V2 (EU), particularly for users who do not have access to serial-console hardware.

---

**Project author:** Shravan

**Repository:** [mr600-v2-eu-software-install](https://github.com/shravanelayasseri23-jpg/mr600-v2-eu-software-install)

**Status:** Experimental research / successful single-device installation.
