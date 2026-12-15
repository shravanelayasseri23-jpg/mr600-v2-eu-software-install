# MR600 V2 (EU) reproducibility checklist

Use this file when asking another owner to review or reproduce the experiment. Do not ask testers to run the opaque helper binary from the original session.

## Test unit

- [ ] Photograph/record the underside hardware label (redact serial number and MAC addresses before public posting).
- [ ] Confirm `Archer MR600(EU) V2` exactly.
- [ ] Record OEM firmware version/build and region.
- [ ] Record flash chip ID/capacity and SoC information.

## OEM access

- [ ] Document the exact method used to obtain the root shell.
- [ ] Confirm the root-shell method works on an unmodified stock build.
- [ ] Record whether Telnet/SSH/root services are stock, debug-enabled, or enabled by a separate exploit/configuration.

## Image provenance

- [ ] Use the Firmware Selector for `tplink_mr600-v2-eu` / `ramips/mt7621`.
- [ ] Record exact release, filename, size, official SHA-256, and download URL.
- [ ] Do not reuse the hard-coded digest from the original helper without checking it against the current official metadata.

## Flashing implementation

- [ ] Publish source code, not only a MIPS `.so`.
- [ ] Explain how the helper resolves `writeFlash` and its ABI.
- [ ] Review the `/dev/flash0` ioctl semantics and error handling.
- [ ] Confirm offset `0x20000`, write length `0xFA0000`, and `0xFF` padding from official image and device-tree metadata for the exact target.
- [ ] Verify no write overlaps U-Boot, ROM file, config, filler, or radio calibration.
- [ ] Add post-write read-back verification.
- [ ] Test failure handling and interruption scenarios on sacrificial/recoverable hardware.

## Post-install validation

- [ ] Save `ubus call system board` output.
- [ ] Save `/etc/openwrt_release`.
- [ ] Save `/proc/mtd` and `/proc/cmdline`.
- [ ] Confirm radio calibration is read from the correct `0xFF0000` region.
- [ ] Test 2.4 GHz and 5 GHz Wi-Fi.
- [ ] Test LAN and WAN switching/routing.
- [ ] Test LTE modem detection, SIM, APN, QMI and data connection.
- [ ] Test LEDs, buttons, reboot and sysupgrade.
- [ ] Record whether configuration survives reboot.

## Recovery

- [ ] Capture complete backups of all flash regions, including bootloader, firmware, OEM config, ROM file, filler, and radio calibration.
- [ ] Verify backup hashes against on-device reads.
- [ ] Document a tested restoration method.
- [ ] State clearly if recovery requires UART or external flash programming.

## Publication gate

- [ ] One additional MR600 V2 (EU) independently reproduces the method.
- [ ] Reviewer has access to auditable source and image checksums.
- [ ] The OpenWrt forum peer-review thread is linked here.
- [ ] If added to the OpenWrt Wiki, label the procedure experimental until the maintainer agrees it meets the wiki's testing/verifiability guidance.
