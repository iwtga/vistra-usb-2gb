# Vistra USB flash drive — reverse-engineering notes

Decade-old (~2013-era) "Vistra"-branded USB 2.0 flash drive. Expendable unit.
Started 2026-12-29. "Vistra" is only a printed sticker brand (vistra.com reseller);
the silicon is a generic Silicon Motion controller.

## Identity (host-visible)

| Field | Value |
|---|---|
| USB VID:PID | `090c:1000` (Silicon Motion / Feiya, "Flash Drive") — already in usb.ids |
| bcdDevice | 11.00 |
| USB strings | Mfr `USB`, Product `Flash Disk` |
| Serial | FBF1008180000721 |
| Class | USB 2.0, Mass Storage, Bulk-Only Transport (BOT), SCSI subclass |
| Endpoints | 1 interface, 2 bulk EPs (0x81 IN / 0x02 OUT), 512-byte packets |
| Reported capacity | 2.00 GB (3,915,776 x 512-byte blocks) |
| SCSI INQUIRY | Vendor `USB`, Product `Flash Disk`, Rev `1100`, resp_data_format=1 |
| Controller signature | **INQUIRY bytes 5-7 = "smi"** -> Silicon Motion controller (confirmed) |
| Seq read speed | 16.7 MB/s (hdparm -t --direct) |

## SCSI command-set fingerprint (which diagnostics it rejects)
- VPD pages: NOT supported (only bogus 0x1f echoed back) — no serial/devid VPD
- READ CAPACITY(16): Invalid opcode (only RC10 supported)
- LOG SENSE: not supported (Invalid opcode)
- MODE SENSE(10): supported. Pages returned:
  - 0x01 Read-Write error recovery
  - 0x05 Flexible disk (OBSOLETE) — CHS 16 heads x 63 sec x 3936 cyl (floppy emulation)
  - 0x1b (device-specific)
  - 0x1c Informational exceptions control
- medium type 0x42, longlba=1

Interpretation: SCSI-1-era minimal command set + floppy/CHS geometry emulation =
genuinely old (~decade) Silicon Motion UFD controller (SM32xx class).

## INQUIRY raw hex
    00 00 00 01 1f 73 6d 69  55 53 42 20 20 20 20 20   .....smiUSB
    46 6c 61 73 68 20 44 69  73 6b 20 20 20 20 20 20   Flash Disk
    31 31 30 30                                         1100

## Upstream contribution status
- usb.ids: 090c:1000 "Flash Drive" ALREADY present. Nothing to add.
- kernel: plain BOT mass storage, works on usb-storage with no quirk. Nothing to add.
- No vendor interface / HID side channel / proprietary host protocol.
=> Only deliverable: CC0 identification note (brand "Vistra" is undocumented online)
   + fake-capacity / surface verdict (below).

## Fake-capacity verdict: GENUINE (f3probe 8.0, destructive)
- Usable size == Announced size == 3915776 blocks (1.87 GB) — real NAND, NOT a fake.
- Module 2.00 GB (2^31 B); physical block 512 B; cache ~0.
- Op timing: read 115us avg (4747 ops), write 59us avg (1,818,689 ops). Probe 1'48".

## Surface + sustained speed (f3write/f3read 8.0, full fill)
- Full fill 1.86 GB: Data OK, Data LOST 0, Corrupted 0, Slightly changed 0, Overwritten 0.
  => NAND healthy, no worn/bad blocks despite ~decade age.
- Sustained write: 8.23 MB/s. Sustained read: 18.07 MB/s. (honest USB-2.0 budget flash)

## CONCLUSION — nothing to contribute upstream
Confirmed dead end for upstream OSS, like Portronics Conch / Sony MDR / Zeb Phero:
- usb.ids: 090c:1000 "Flash Drive" already present.
- Linux kernel: plain BOT mass storage, enumerates & works on usb-storage, no quirk needed.
- No vendor interface, HID channel, or proprietary host protocol to reverse.
- Controller is a generic, long-documented Silicon Motion SM32xx-class UFD chip.
Only artifact of value: this identification record (brand "Vistra" is otherwise
undocumented) + the genuine-capacity / health data point. Published as CC0.
