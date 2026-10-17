# IDE and Storage

The console has one IDE channel with two devices on it: an **8 GB hard disk** as master and a **DVD drive** as slave. The disk is locked with the ATA security feature set, using a password the kernel derives from the console's EEPROM; the DVD drive is an ATAPI device. Both hang off the MCPX's IDE function (PCI 0:9.0), which has a primary channel at the legacy task-file ports and a bus-master DMA engine. This page documents the controller, the disk (identify, security, sector I/O), the image handling, the ATAPI drive as far as it is modelled, and the timing model.

## The controller

| Item | Value |
|---|---|
| PCI function | 0:9.0, class 0x01018A, interrupt line 14 |
| Task file | Ports 0x1F0-0x1F7 |
| Control / alternate status | Port 0x3F6 |
| Bus master | BAR4, 16 bytes of I/O (0xFF60 on a retail console) |
| Channels wired | Primary only |

The LPC bridge's register 0x8C enables the IDE and network functions; the firmware writes it before it touches either. The model records the write and traces the enable state, but the IDE function answers regardless.

### Task file

The usual ATA registers: data (16-bit), error/features, sector count, LBA low/mid/high, device (bit 4 selects slave, bit 6 selects LBA), status/command. The channel keeps one task file per device and routes by the device-select bit.

- Reading **status** acknowledges the interrupt; reading **alternate status** (port 0x3F6) does not.
- A command written while BSY is set is lost.
- Writing the control register: bit 2 is SRST (software reset, edge-detected), bit 1 is nIEN (interrupt mask), bit 7 is HOB (selects the high-order bytes of the 48-bit registers for reads).
- A position with no device attached reads as status zero, as an open cable does.
- Interrupts are raised as a level on IRQ 14 and dropped by the status read or by writing a new command.

### Bus-master DMA

A standard SFF-8038-style engine:

- **Command** (+0): bit 0 start, bit 3 direction. Writing start while a DMA command is pending lets the device proceed (a scheduled continuation one microsecond later).
- **Status** (+2): bit 0 active, bit 1 error and bit 2 interrupt (both write-one-to-clear), bits 5-6 software-owned.
- **PRD table pointer** (+4): dword-aligned physical address, byte-writable.

The table is walked as `{address, byte count | end-of-table in bit 31}` entries; a byte count of zero means 64 KiB; odd bits are masked. A walk that cannot complete (table or target outside RAM, or it runs out before the transfer does) sets the error bit and aborts the command.

## The hard disk

An ATA-5-class drive over a raw image. Default identity: model "MIDWAY VERDANT HD 8GB", serial "MV0000000001", firmware "MV01". The identity matters: the unlock password is derived from the model and serial strings, so whatever IDENTIFY reports is what the kernel hashes.

### IDENTIFY DEVICE

The 512-byte identify block follows the ATA structure:

- Words 1/3/6 and 54-58: the default CHS geometry (16 heads, 63 sectors per track, capped at 16383 cylinders); words 60-61: the LBA capacity (28-bit; capped).
- Strings (serial, firmware, model) are stored space-padded with the characters of each 16-bit word swapped, as ATA specifies.
- Capabilities: LBA and DMA, IORDY; multiword DMA modes 0-2 and Ultra DMA modes 0-2, mode 2 active; PIO modes 3 and 4; ATA-2 through ATA-6 supported; the security, look-ahead, write-cache, NOP and FLUSH CACHE features advertised.
- Security word (128): supported, enabled, locked, frozen and the "maximum" security level, per the current state.
- The integrity word carries the signature byte and a checksum making the block's byte sum zero.

### Commands

| Command | Behaviour |
|---|---|
| IDENTIFY DEVICE (0xEC) | As above. |
| READ SECTORS (0x20/0x21), READ MULTIPLE (0xC4) | PIO: the first block is ready after the transfer time; further blocks follow. A READ MULTIPLE before SET MULTIPLE aborts. |
| WRITE SECTORS (0x30/0x31), WRITE MULTIPLE (0xC5) | PIO: DRQ is raised at once for the first block. A read-only image aborts. |
| READ DMA (0xC8/0xC9), WRITE DMA (0xCA/0xCB) | Bus-master DMA through the PRD table. |
| READ VERIFY (0x40/0x41) | Succeeds after the transfer time. |
| SET MULTIPLE (0xC6), SET FEATURES (0xEF) | Accepted. A feature that is not one of the usual transfer-mode and cache toggles aborts. |
| CHECK POWER MODE (0xE5) | Reports active/idle (0xFF). |
| Flush and standby/idle family | Accepted; the flush forms flush the image. |
| EXECUTE DEVICE DIAGNOSTIC (0x90) | Passes. |
| SECURITY commands | See below. |

Any other command aborts and is traced.

### The ATA security feature set

The drive **powers up locked** (unless the runner is given `--hdd-unlocked`). While locked, every command that reads or writes media is refused with an abort; IDENTIFY, SET FEATURES and the SECURITY commands still work.

The SECURITY commands each take a 512-byte data block: a control word (bit 0 selects the master password) and a 32-byte password.

| Command | Behaviour |
|---|---|
| SECURITY SET PASSWORD (0xF1) | Stores a user password and enables security. A master-password set is accepted and ignored. |
| SECURITY UNLOCK (0xF2) | An unlocked drive accepts it. Otherwise: with the master bit set it aborts (the drive is at the maximum security level, where the master password cannot unlock); with the normal (non-master) password it compares against the expected password and either unlocks or aborts. |
| SECURITY DISABLE PASSWORD (0xF6) | Compares as above and clears security. |
| SECURITY ERASE PREPARE / UNIT (0xF3 / 0xF4) | Accepted; the erase leaves the image alone and drops security. |
| SECURITY FREEZE LOCK (0xF5) | Freezes the security state; further changes abort. |

### The password oracle

The expected password is not stored. It comes from an **oracle** the machine installs: a function that returns the password the kernel will present, computed as

```
password = HMAC-SHA1(hdd_key, model || serial)   (trailing spaces trimmed, zero-padded to 32 bytes)
```

where `hdd_key` is the hard-disk key from the EEPROM (see [[SMBus SMC and EEPROM]]), taken out of the EEPROM image the guest sees and decrypted with the kernel's own EEPROM key. Without an oracle (no EEPROM, or no key yet), any password unlocks, and the trace says so. A mismatch aborts the command and is traced as `HDD unlock refused: password mismatch`, which is the control for the whole chain.

The machine runs this against the real kernel: the password the kernel derived matched, the disk unlocked, and the kernel then wrote its configuration sector to the disk.

## Images

The disk image is a **raw** file: 512-byte sectors, read and written in place, sparse files stay sparse. The file size must be a whole number of sectors. A retail layout is 8 GiB.

- A qcow2 image is not read directly: convert it to raw first (`qemu-img convert -O raw`).
- Without `--hdd` there is no drive on the cable, and the DVD drive is the only device.
- `--hdd-unlocked` presents the drive unlocked; useful when testing without an EEPROM.
- Writes go straight through to the file. **Test runs should use a scratch copy, never an image that holds data you care about.**

## The DVD drive (ATAPI)

The slave is an ATAPI drive modelled up to what the kernel's initialisation touches. It identifies as a DVD-ROM device with 12-byte packets.

### Reset and identify

- After reset the signature registers carry the ATAPI signature and DRDY is clear until a command.
- IDENTIFY PACKET DEVICE (0xA1) returns the ATAPI identify block: removable, CD/DVD, 12-byte packets; DMA modes and UDMA modes 0-2 advertised; the PACKET feature set.
- IDENTIFY DEVICE (0xEC) on an ATAPI device aborts with the signature, as the standard requires.

### Commands and packets

- ATA commands: DEVICE RESET (0x08), SET FEATURES, a few power commands.
- PACKET (0xA0): the 12-byte command block follows on the data port; interrupt reason and byte-count limit are maintained as the standard describes.

| Packet | Behaviour |
|---|---|
| TEST UNIT READY (0x00) | Check condition: not ready, medium not present (sense 2/3A/00). |
| REQUEST SENSE (0x03) | Returns the stored sense. |
| INQUIRY (0x12) | CD/DVD device, removable. |
| START STOP UNIT (0x1B), PREVENT ALLOW MEDIUM REMOVAL (0x1E) | Accepted. |
| GET EVENT STATUS NOTIFICATION (0x4A) | Media class, no change, no media. |
| GET CONFIGURATION (0x46) | A profile list with the DVD-ROM and CD-ROM profiles and no current profile. |
| READ CAPACITY (0x25), READ (10/12) (0x28/0xA8), READ TOC (0x43), READ DVD STRUCTURE (0xAD), MODE SENSE/SELECT (10) (0x5A/0x55) | Check condition: medium not present. |
| Anything else | Check condition: illegal request, invalid command. |

The kernel's initialisation of the drive runs through SET FEATURES, IDENTIFY PACKET DEVICE, TEST UNIT READY and REQUEST SENSE, and the model answers all four in a way the kernel accepts.

Not modelled: any media at all (no image reading, no XISO or Redump handling), the drive's disc authentication handshake (a vendor mode page the kernel drives), the tray, and the START STOP load/eject being reflected in the SMC's tray state.

## Timing

Completions are scheduled events on the master timeline, never instant.

- Every command pays a fixed overhead of **60,000 CPU cycles** (about 82 microseconds).
- A transfer of N sectors adds the time of Ultra DMA mode 2 at **33 MB/s** (`N x 512 x 1000 / 33` nanoseconds), applied to PIO reads and writes as well as to bus-master DMA.
- Rotational latency and seek time are not modelled.

The 33 MB/s and the overhead are modelled values, not measured from hardware: they bound the timing from the public ATA tables but have not been confirmed against a real console.

## Tests and instruments

- The boot smoke test reaches the unlock and the configuration-sector write when an image is supplied.
- `--trace pio` logs each IDE command with its parameters, `--trace boot` logs the lock state changes.
- The channel keeps counters for commands, sectors read and sectors written.

There is no dedicated unit test yet for the ATA and ATAPI command paths; their behaviour is checked through the kernel's own traffic on the boot path.

## Open items

- A disc: XISO and Redump-format images, and the authentication handshake, are the next step for the drive.
- 48-bit LBA is not implemented; the kernel's 8 GB disk fits in 28 bits.
- Seek and rotational timing, and write-cache behaviour, are not modelled.
- A native qcow2 reader is not part of the emulator.

Provenance for each fact above: see [[Clean-Room Receipts]].
