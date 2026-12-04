# qemu-cdda-patch
Patch for pass-through of CD audio to scsi-generic device.

**Add command definitions and transfer length handling for legacy SCSI-2 CD-DA audio commands in scsi-generic so pre-MMC-5 guest drivers can control audio playback on passed-through optical drives.**

Usage:
- Clone the QEmu repository, and clone this patch repository.
- Use either: \
`patch -d </path.to/qemu source> -p1 < </path.to/qemu-cdda-patch>` \
or \
`git apply </path.to/qemu-cdda-patch>` inside QEmu source directory.

This patch was drafted for `QEMU emulator version 11.1.92 (v11.2.0-rc2-97-g1c2833104b)`

_Disclaimer: Googles' Gemini (AI search) was used to cross-reference op codes and draft logic._
