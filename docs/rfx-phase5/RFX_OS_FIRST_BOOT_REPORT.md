# RFX OS — First Boot Report (Rerun)

## Overall status

**PARTIALLY COMPLETE.** The generated AMD64 images booted in QEMU and reached graphical user interfaces. The ISO reached the LiberNT desktop, and the disk image reached LiberNT Setup. Keyboard input, DHCP networking, graphics initialization, and VM snapshot rollback were verified. Mouse input and a complete installed-system boot were not verified.

Note: This report documents an isolated sandbox run. Absolute `/workspace/...` paths refer to that sandbox and are not included in this repository. The desktop capture is included as `LiberNT-desktop-qemu.png`; the other evidence filenames remain sandbox-only.

## Test environment

- Host: Debian GNU/Linux 13, x86_64.
- Hypervisor: QEMU 10.0.13 with TCG emulation; KVM was unavailable.
- Virtual machine: `pc` machine, `qemu64` CPU, 2 GiB RAM, 2 virtual CPUs.
- ISO test: read-only CD with no virtual hard disk.
- Disk test: disposable QCOW2 overlay backed by the generated `LiberNT.img`.
- Network: QEMU user-mode networking with an `e1000` virtual NIC.
- Logging: serial log plus QEMU monitor screen captures.
- No host physical storage was attached or written.

## ISO boot: `LiberNT.iso`

The ISO was attached read-only as a CD with no virtual hard disk. The VM reached the LiberNT desktop. OCR identified desktop icons including:

- This PC
- Network
- Simple Web Browser
- Recycle Bin
- systemprofile
- Install
- Read Me

The serial log showed DHCP activity, including a lease bound to `10.0.2.15`. DWM initialized with the Microsoft Basic Render Driver at 1280x800 and enabled composition.

Repository capture:

![LiberNT desktop running in QEMU](LiberNT-desktop-qemu.png)

Keyboard verification was performed with Ctrl+Esc. The Start menu opened, and OCR read application entries and power options including Command Prompt, Device Manager, Task Manager, Lock, Restart, and Shut down.

Relevant sandbox evidence:

- `vm-iso-rerun/serial.log`
- `vm-iso-rerun/desktop.png`
- `vm-iso-rerun/start-menu.png`

## Disk-image boot: `LiberNT.img`

The raw image was attached through a disposable QCOW2 overlay. Serial output showed early kernel initialization, ACPI, PCI, graphics, input, and processor initialization. The graphical Setup interface subsequently appeared.

OCR of the captured Setup screens verified:

1. Language and keyboard selection.
2. Computer name and account creation after pressing Enter.
3. Return to language and keyboard selection after snapshot restoration.

The Setup log also identified a fixed virtual disk and guessed FAT32 and NTFS filesystems. No installation was completed, so this is not evidence of a successful installed-system boot.

Relevant sandbox evidence:

- `vm-disk-rerun/serial.log`
- `vm-disk-rerun/before-snapshot.png`
- `vm-disk-rerun/changed-after-snapshot.png`
- `vm-disk-rerun/restored-snapshot-final.png`

## Input, storage, network, and crash checks

| Check | Result | Evidence / limitation |
|---|---|---|
| Bootloader and kernel start | Verified | Serial initialization messages in both VM logs |
| Graphical user interface | Verified | Setup screens and desktop captures |
| Keyboard | Verified | Setup navigation and Ctrl+Esc Start menu |
| Mouse | Not verified | Click testing did not produce a confirmed visible result |
| Virtual storage detection | Verified at Setup level | Fixed disk and FAT32/NTFS detection in the disk VM log |
| Networking | Verified at DHCP level | DHCP lease in the ISO VM log |
| Full Internet/application test | Not performed | No browser or external application test was run |
| BSOD or kernel crash | Not observed | No crash signature was found; nonfatal warnings remain in the logs |
| Installed desktop | Not tested | Setup was not completed |
| UEFI / Secure Boot | Not tested | ISO metadata only; BIOS boot was tested |

The logs contain debug-build `fixme`/`err` messages, invalid I/O-port warnings, a UBSAN shift warning in `sdk/lib/fast486/opgroups.c:251:44`, and read-only CD/pagefile warnings. These were not silently removed. No BSOD or kernel panic signature was observed.

## Snapshot and rollback verification

A fresh QCOW2 overlay was used for the rollback test. QEMU commands:

```text
savevm rfx-phase5-rerun-baseline
sendkey ret
loadvm rfx-phase5-rerun-baseline
info snapshots
```

`info snapshots` listed `rfx-phase5-rerun-baseline`. The VM changed from the language page to the account page after Enter, then returned to the language/keyboard page after `loadvm`.

Sandbox evidence:

- `logs/rollback-savevm-rerun.log`
- `logs/rollback-loadvm-rerun.log`
- `logs/rollback-info-snapshots-rerun.log`
- `vm-disk-rerun/before-snapshot.png`
- `vm-disk-rerun/changed-after-snapshot.png`
- `vm-disk-rerun/restored-snapshot-final.png`

## Phase 5 completion checklist

| Criterion | Status |
|---|---|
| Development environment documented | COMPLETE |
| Approved upstream source builds | COMPLETE |
| Bootable image generated | COMPLETE |
| Image boots in QEMU | COMPLETE |
| Logs and test evidence preserved in the sandbox | COMPLETE; not included in this PR |
| Independent clean second-build reproduction | NOT VERIFIED |
| Known limitations documented | COMPLETE |
| Backup and rollback procedure verified | COMPLETE |
| Mouse input verified | NOT VERIFIED |
| Full installation and installed-desktop boot | NOT STARTED |

## Required follow-up

1. Perform an independent clean build and compare logs and artifact hashes.
2. Repeat mouse testing with a confirmed pointer location and visible result.
3. Test installation into a disposable virtual disk, reboot, and verify the installed desktop.
4. Test UEFI and Secure Boot separately before claiming support.
5. Test physical hardware only through an approved, isolated test plan.
