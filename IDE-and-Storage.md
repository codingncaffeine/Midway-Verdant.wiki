# IDE and Storage

The console has one IDE channel with two devices on it: an **8 GB hard disk** as master and a **DVD drive** as slave. The disk is locked with the ATA security feature set, using a password the kernel derives from the console's EEPROM; the DVD drive is an ATAPI device. Both hang off the MCPX's IDE function (PCI 0:9.0), which has a primary channel at the legacy task-file ports and a bus-master DMA engine. This page documents the controller, the disk (identify, security, sector I/O), the image handling, the ATAPI drive and the game disc images it reads, and the timing model.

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

The usual ATA registers: data (16-bit), error/features, sector count, LBA low/mid/high, device (bit 4 selects slave, bit 6 selects LBA), status/command. The channel keeps one task file per device and routes by the device-select bit. Every command-block write except the command goes to **both** drives, and only the selected one takes data and commands: a driver may load the task file (features, count, LBA) and then select the drive.

- Reading **status** acknowledges the interrupt; reading **alternate status** (port 0x3F6) does not.
- A command written while BSY is set is lost.
- Writing the control register: bit 2 is SRST (software reset, edge-detected; a reset keeps the drive's security state), bit 1 is nIEN (interrupt mask), bit 7 is HOB (selects the high-order bytes of the 48-bit registers for reads).
- A position with no device attached reads as status zero, as an open cable does.
- Interrupts are raised as a level on IRQ 14 and dropped by the status read or by writing a new command.

### Bus-master DMA

A standard SFF-8038-style engine:

- **Command** (+0): bit 0 start, bit 3 direction. Writing start while a DMA command is pending lets the device proceed (a scheduled continuation one microsecond later).
- **Status** (+2): bit 0 active, bit 1 error and bit 2 interrupt (both write-one-to-clear), bits 5-6 software-owned. The interrupt bit follows every device interrupt.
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

- **A blank drive is created on demand.** `--create-hdd FILE` writes a sparse 8 GB retail-layout drive: the five partitions (X, Y, Z, C, E) at the retail offsets, formatted FATX, with E: holding the empty TDATA and UDATA folders games save under. C: is empty, so without a game disc the kernel finds no dashboard; games boot. On Windows the new file is flagged sparse before it is written (NTFS otherwise allocates all 8 GB); ext4, btrfs, xfs and APFS keep it sparse by themselves. The libretro core's Hard drive option picks Drive 1 to 3, each its own file, created on first use.
- `mv-fatx ls IMAGE PARTITION [PATH]` lists a folder and `mv-fatx get IMAGE PARTITION PATH OUT` copies a file or a folder out of a raw or qcow2 image in the retail layout (the superblock, the 16- or 32-bit allocation table and 64-byte directory entries per the public FATX description). It reads a test program's results and saves off the drive.
- A qcow2 image is not booted directly: convert it to raw first (`qemu-img convert -O raw`).
- Without `--hdd` there is no drive on the cable, and the DVD drive is the only device.
- `--hdd-unlocked` presents the drive unlocked; useful when testing without an EEPROM.
- Writes go straight through to the file. **Test runs should use a scratch copy, never an image that holds data you care about.**

## The DVD drive (ATAPI)

The slave is an ATAPI drive. It identifies as a DVD-ROM device with 12-byte packets.

### Reset and identify

- After reset the signature registers carry the ATAPI signature and DRDY is clear until a command.
- IDENTIFY PACKET DEVICE (0xA1) returns the ATAPI identify block: removable, CD/DVD, 12-byte packets; DMA modes and UDMA modes 0-2 advertised; the PACKET feature set.
- IDENTIFY DEVICE (0xEC) on an ATAPI device aborts with the signature, as the standard requires.
- ATAPI packet data moves through the bus master when the DMA feature bit asks for it.

### Commands and packets

- ATA commands: DEVICE RESET (0x08), SET FEATURES, a few power commands.
- PACKET (0xA0): the 12-byte command block follows on the data port; interrupt reason and byte-count limit are maintained as the standard describes. Long PIO transfers are supported.

| Packet | Behaviour |
|---|---|
| TEST UNIT READY (0x00) | Ready with a disc; check condition, medium not present (sense 2/3A/00) without one; not ready, becoming ready (02/04/01) while the disc spins up |
| REQUEST SENSE (0x03) | Returns the stored sense |
| INQUIRY (0x12) | CD/DVD device, removable |
| START STOP UNIT (0x1B), PREVENT ALLOW MEDIUM REMOVAL (0x1E) | Accepted |
| GET EVENT STATUS NOTIFICATION (0x4A) | Media class, no change |
| GET CONFIGURATION (0x46) | A profile list with the DVD-ROM and CD-ROM profiles and no current profile |
| READ CAPACITY (0x25) | The last sector of the game partition and the 2048-byte block size |
| READ (10/12) (0x28/0xA8) | Sectors of the game partition (below) |
| READ DVD STRUCTURE (0xAD) | The structure reads the kernel makes: with a disc, the game partition selected and authenticated, book type D (an Xbox game disc) version 1 |
| MODE SENSE/SELECT (10) (0x5A/0x55) | MODE SENSE answers the security and capabilities pages (even without a disc); MODE SELECT takes the parameter list, including the security page with a challenge, from the host |
| READ TOC (0x43) | Answered |
| Anything else | Check condition: illegal request, invalid command |

Without a disc, the media commands end with check condition, medium not present; the kernel's initialisation (SET FEATURES, IDENTIFY PACKET DEVICE, TEST UNIT READY, REQUEST SENSE) is satisfied either way.

### Game disc images

`--dvd FILE` (the libretro core's game path) puts an image in the tray. Two layouts are recognised by the XDVDFS volume descriptor in sector 32 of the game partition:

- **XISO**: the game partition alone.
- **Full dump** (Redump layout): the video partition first, the game partition at byte offset 0x18300000.

The drive reads 2048-byte sectors of the game partition, reports the disc authenticated with the game partition selected, and answers the structure reads. The image is read-only. The kernel accepts the disc, reads the volume and launches the game's executable from it.

**Spin-up.** After power-on, the reset line or a tray load, the disc spins up for 2 seconds, and media commands meanwhile end with NOT READY, BECOMING READY while the host polls. Answering at once let the kernel read the game's header before its boot animation was ready to take the game's logo, so the logo never appeared under the console's own.

**Reader thread.** A READ in DMA mode starts the read on a thread of the image's own and collects it when the bus master begins the data phase; the drive's modelled time runs meanwhile, and a reset or another command collects and drops it. Before this, every READ was a blocking `fread` on the CPU's thread, and from a disc image on a spinning disk a cold read held single frames for 70-270 ms. After each read the thread reads 512 KiB (256 sectors) on from its end, which streaming titles ask for next. On Linux a second thread reads the whole game partition once at the idle I/O class (when it fits in half the available memory) so the page cache holds it, and stops when the image closes or memory is short. Measured from a cold cache on an on-rails shooter's boot and first levels: waits fell from 960 to 154 ms and frames over 16.7 ms from 26 to 11 (the rest being first-time shader compiles).

Not modelled: the tray hardware (the START STOP load/eject is not reflected in the SMC's tray state), and the disc's copy-protection challenge responses beyond reporting the disc authenticated.

## Timing

Completions are scheduled events on the master timeline, never instant.

- Every command pays a fixed overhead of **60,000 CPU cycles** (about 82 microseconds).
- A transfer of N sectors adds the time of Ultra DMA mode 2 at **33 MB/s** (`N x 512 x 1000 / 33` nanoseconds), applied to PIO reads and writes as well as to bus-master DMA.
- Rotational latency and seek time are not modelled.

The 33 MB/s and the overhead are modelled values, not measured from hardware: they bound the timing from the public ATA tables but have not been confirmed against a real console.

## Tests and instruments

- The boot smoke test reaches the unlock and the configuration-sector write when an image is supplied.
- The end-of-run summary shows each IDE drive's status, error and last command and the bus master's state, so a command still in flight is visible. The unload report of the libretro core counts host time spent in disc and disk image I/O, read-ahead hits and warmed bytes.
- `--trace pio` logs each IDE command with its parameters, `--trace boot` logs the lock state changes.
- The channel keeps counters for commands, sectors read and sectors written.

Unit tests (`Ide.*`, `DvdImage.*`, `HddFormat.*`) cover the security unlock and its refusal, software reset, ATAPI REQUEST SENSE over PIO and the bus master, the bus-master interrupt bit on an ATAPI error, MODE SENSE without media, the disc spin-up, task-file writes reaching both devices, the image kinds and the blank drive's layout. The ATA data commands are otherwise checked through the kernel's own traffic on the boot path.

## Open items

- 48-bit LBA is not implemented; the kernel's 8 GB disk fits in 28 bits.
- Seek and rotational timing, and write-cache behaviour, are not modelled; disc read timing is the modelled transfer time.
- A native qcow2 reader is not part of the booting path (only `mv-fatx` reads qcow2).

Provenance for each fact above: see [[Clean-Room Receipts]].
