# Vistra 2 GB USB flash drive — device identification

A hardware identification record for a ~decade-old **"Vistra"**-branded USB 2.0
flash drive (2 GB). "Vistra" is only a printed sticker brand; the drive is a
generic **Silicon Motion** controller reference design on the most widely reused
USB flash ID in existence, `090c:1000`.

This repo exists because the "Vistra" flash-drive brand is otherwise undocumented
online. There is **nothing to reverse-engineer and nothing to contribute upstream**
(the USB ID is already in `usb.ids`, and the drive works out of the box on Linux's
`usb-storage` with no quirk). It is published as a CC0 reference data point:
what the hardware actually is, and verified capacity/health measurements.

## Identity

| Field | Value |
|---|---|
| Brand (sticker) | Vistra |
| USB VID:PID | `090c:1000` — Silicon Motion, Inc. (formerly Feiya), "Flash Drive" |
| bcdDevice | 11.00 |
| USB strings | Manufacturer `USB`, Product `Flash Disk` |
| Device class | USB 2.0 · Mass Storage · Bulk-Only Transport (BOT) · SCSI subclass |
| Endpoints | 1 interface, 2 bulk endpoints (`0x81` IN / `0x02` OUT), 512 B packets |
| Controller | **Silicon Motion SM32xx-class UFD** (see "How we know" below) |
| SCSI INQUIRY | Vendor `USB`, Product `Flash Disk`, Revision `1100` |
| Announced capacity | 1.87 GB (3,915,776 × 512-byte blocks) |

## How we know it's a Silicon Motion controller

The SCSI standard INQUIRY response carries the vendor signature `smi` in the
reserved bytes immediately before the T10 vendor field:

```
offset 00:  00 00 00 01 1f 73 6d 69  55 53 42 20 20 20 20 20   .....smiUSB
offset 10:  46 6c 61 73 68 20 44 69  73 6b 20 20 20 20 20 20   Flash Disk
offset 20:  31 31 30 30                                         1100
```

Bytes 5–7 (`73 6d 69`) decode to `smi` — the Silicon Motion firmware signature.

## SCSI command-set fingerprint

An old, minimal (SCSI-1-era) command set, typical of a ~decade-old UFD controller:

- **VPD pages:** not supported (no serial-number / device-id pages).
- **READ CAPACITY(16):** unsupported (`Invalid opcode`) — only RC(10).
- **LOG SENSE:** unsupported (`Invalid opcode`).
- **MODE SENSE(10):** supported. Returns, notably, the obsolete **Flexible Disk**
  page (0x05) with floppy-style CHS geometry (16 heads × 63 sectors × 3936 cyl)
  plus Read-Write Error Recovery (0x01), a device-specific page (0x1b), and
  Informational Exceptions Control (0x1c).

## Verified measurements (`f3` 8.0, destructive)

| Test | Result |
|---|---|
| **Genuine capacity** (`f3probe --destructive`) | **Real** — usable == announced (3,915,776 blocks). Not a capacity-faked counterfeit. |
| **Surface integrity** (`f3write`/`f3read`, full fill) | 1.86 GB written & verified: **0 lost, 0 corrupted, 0 changed** — NAND healthy. |
| **Sustained write** | 8.23 MB/s |
| **Sustained read** | 18.07 MB/s (hdparm `--direct`: 16.7 MB/s) |

Tested on Linux 7.0, `usb-storage`. The drive enumerated, mounted, and passed a
full destructive read/write/verify cycle with no errors.

## Reproduce

```sh
sudo lsusb -v -d 090c:1000          # descriptors
sudo sg_inq -H /dev/sdX             # INQUIRY hex — look for "smi" at offset 5
sudo sg_modes -a /dev/sdX           # mode pages
sudo f3probe --destructive --time-ops /dev/sdX   # genuine-capacity test (ERASES)
# then mkfs + mount and:
f3write /mnt/point/ && f3read /mnt/point/         # surface + speed
```

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — public domain.
Facts about a mass-produced device; use freely.
