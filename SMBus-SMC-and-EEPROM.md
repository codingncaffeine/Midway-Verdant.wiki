# SMBus, SMC and EEPROM

The MCPX's SMBus host controller connects the CPU to the board's small management devices: the **system management controller** (SMC, a PIC microcontroller that owns power, reset, the front LED, the fan, the tray, the AV-pack sense and the second-stage loader's watchdog challenge), a 256-byte **serial EEPROM** that holds the console's identity and settings, a **temperature monitor**, and a **video encoder**. The firmware talks to all of them over this bus, starting before the kernel exists: the boot ROM's initialisation script already reads the SMC's version.

This page documents the controller's registers and cycle timing, the slaves as implemented, and how an EEPROM image is generated with the running kernel's own key.

## The SMBus controller (PCI 0:1.1)

The controller is the MCPX's SMBus function (AMD-756 lineage in its register layout). It has three I/O BARs: BAR0 (16 bytes) and BAR2 (32 bytes) are defined and sized, and BAR1 (16 bytes) carries the controller registers. On a retail console the firmware places BAR1 at 0xC000 and BAR2 at 0xC200; the second block is written once by the kernel and otherwise unused. The interrupt line register reads 11.

### Registers (offsets from BAR1)

| Offset | Register | Behaviour |
|---|---|---|
| +0x00 | Status | Bit 0 abort, bit 1 collision, bit 2 protocol error, bit 3 busy, bit 4 cycle complete, bit 5 timeout. Writing a one clears that bit. |
| +0x02 | Control | Bits 2:0 cycle type, bit 3 start (self-clearing), bit 4 interrupt enable, bit 5 abort. |
| +0x04 | Address | Seven-bit slave address in bits 7:1, read flag in bit 0. |
| +0x06 | Data | 16-bit data; byte access reaches the low byte, +0x07 the high byte. |
| +0x08 | Command | The register or command byte sent after the address. |

The wiki's sample code tests the status value 0x34 as "fatal". The model follows the register layout of the public i2c driver for the same controller family instead and treats a collision, a protocol error or a timeout as a failed cycle; the test does the same.

### Cycle types

| Type | Cycle | Bytes on the wire |
|---|---|---|
| 0 | Quick (address only) | 1 |
| 1 | Send or receive byte | 2 |
| 2 | Byte data (command + byte) | 3 |
| 3 | Word data (command + word) | 4 |

A read with a command phase (type 2 or 3) adds one byte for the repeated start and address.

### Timing

A cycle takes the time it would on a 100 kHz bus: **nine bit-times per byte at 10 microseconds**, plus the repeated-start byte for reads. Setting the start bit marks the controller busy and schedules the completion as an event on the master timeline; software polls the status register or takes the interrupt. An abort cancels the pending completion and sets the abort bit.

### Completion

When the event fires the controller routes the cycle to the slave addressed:

- The slave is looked up by seven-bit address. An absent slave, or a slave that returns NACK, sets the **protocol error** bit; a slave that ACKs sets **cycle complete** and, for a read, latches the result in the data register.
- The interrupt output is the level `control.interrupt_enable AND (complete OR protocol error OR abort)`, routed to the interrupt controller on IRQ 11. Clearing the status bits drops the line.

Every completed cycle is traced in the `smbus` category (slave name, address, command, direction, data, NACK) and kept in a bounded log for tests.

Tests: `Smbus.CyclesTakeBusTimeAndReachTheRightSlave` checks the cycle duration and the routing, `Smbus.InterruptFollowsCompletionWhenEnabled` the interrupt level.

## Slaves on the bus

| Address (7-bit) | Device | Model |
|---|---|---|
| 0x10 | System management controller | Implemented: see below |
| 0x4C | Temperature monitor | Local and remote temperature registers, status, the usual limit registers as plain storage, manufacturer and die-revision identifiers |
| 0x45 | Video encoder | Stores written registers, answers probes; nothing downstream reads it |
| 0x54 | Serial EEPROM | Implemented: see below |

The video encoder class also has identities for the two other encoders used on later board revisions (addresses 0x6A and 0x70), but only the first is attached; the kernel finds it and configures it by SMBus writes. The temperature monitor is absent on the newest board revision; the model carries the older board's set.

## The system management controller (SMC)

The SMC is a microcontroller in the board's power section. Its internal firmware is not modelled; what is modelled is the register interface the console's other firmware sees. It is a byte-register device: reads and writes address a register number in the command byte. A register past the end of the implemented block NACKs.

### Registers

| Reg | Name | Behaviour as modelled |
|---|---|---|
| 0x01 | Version | Reads as a three-character string, one character per read, with a cursor that wraps after three; any write resets the cursor. The string is chosen by configuration (a revision enumeration). |
| 0x02 | Reset / power | Bit 0 requests a reset, bit 6 a power cycle, bit 7 power off. Power-off and power-cycle requests stop the machine; a reset request currently also stops it, because reboot is not modelled. |
| 0x03 | Tray state | 0x00 busy, 0x10 open, 0x40 closed without media, 0x60 closed with media. Default closed without media. |
| 0x04 | AV pack | 0 SCART, 1 HDTV, 2 VGA, 3 reserved, 4 S-Video, 5 undefined, 6 composite, 7 none. Default HDTV; configurable. |
| 0x05 / 0x06 | Fan mode / speed | Stored. |
| 0x07 / 0x08 | LED mode / sequence | Stored and traced. |
| 0x09 / 0x0A | CPU / board temperature | Fixed plausible values (degrees Celsius). |
| 0x0C | Tray eject | A write of zero requests an eject, anything else a load; routed to the optical drive callback. |
| 0x11 | Interrupt reasons | Reading returns the pending reasons and clears them. |
| 0x19 | Reset on eject | Stored. |
| 0x1A | Interrupt enable | Stored. |
| 0x1B | Scratch | The firmware reads it and writes it back (boot flags). The initial value is configurable (`--smc-scratch`). |
| 0x1C-0x1F | Challenge | Four bytes of a non-zero value. |
| 0x20-0x21 | Response | Two bytes; the second write completes the response and records a milestone. |

### The watchdog challenge

The second-stage loader reads the four challenge bytes and writes a two-byte response. The loader shuts the console down if every challenge byte is zero, so the model hands out a non-zero challenge, **accepts any response** and records it. Answering the challenge is the `smc challenge` milestone in the runner's report (about 7.9 ms after reset). The response is recorded and not checked: the function that relates challenge to response is not modelled.

### What the firmware confirmed

- The boot ROM's script reads the version early.
- The loader reads the challenge, writes the response and then writes zero to register 0x01.
- The kernel reads the AV pack (register 0x04), the interrupt reasons (0x11) and the scratch register (0x1B, and writes it back with a flag set), then reads the whole EEPROM.
- The scratch flags the model can present do **not** change the course of the boot: setting the "short animation" and "dashboard" flags left the kernel on the same wait (see [[APU and DSP56300]]). Their meaning stays documented, not confirmed.
- The tray and AV-pack values come from the community documentation and have not been confirmed by a behaviour of the kernel that depends on them.

## The EEPROM

The EEPROM is a 24C02-compatible 256-byte device at address 0x54, read and written by byte or word at the command offset. It is the one place the console stores its identity and per-user settings, and the kernel validates it on every boot.

### Layout

The structure is documented on the community wiki; the sections are:

| Range | Content |
|---|---|
| 0x00-0x13 | 20-byte hash of the encrypted block's plain text |
| 0x14-0x2F | Encrypted block: 8-byte confounder, 16-byte hard-disk key, 4-byte region |
| 0x30 | Checksum of the factory section |
| 0x34-0x5F | Factory section: serial number, MAC address, online key, video standard |
| 0x60 | Checksum of the settings section |
| 0x64-0xBF | Settings section: time zone settings, language, video and audio settings, parental controls, DVD region |

### Authentication and encryption

Per the community wiki's description of the console's disk and EEPROM security:

```
data_hash  = HMAC-SHA1(eeprom_key, confounder || hdd_key || region)
rc4_key    = HMAC-SHA1(eeprom_key, data_hash)
ciphertext = RC4(rc4_key, confounder || hdd_key || region)
```

`eeprom_key` is a 16-byte key that lives in the kernel image. Each of the two sections carries a one's-complement checksum chosen so that the 32-bit words of the section sum, with end-around carry, to all ones.

Test `Eeprom.SectionChecksumMakesTheReadAlgorithmAllOnes` checks the checksum, and `Eeprom.GeneratedImageVerifiesWithItsKeyOnly` that a generated image verifies with its own key and with no other. The primitives are tested against published vectors: `Crypto.Sha1KnownAnswers` (FIPS 180-1), `Crypto.HmacSha1Rfc2202`, `Crypto.Rc4KnownAnswersAndRoundTrip`.

### How an image is generated without holding a key

Embedding the key would put Microsoft key material in the repository. The emulator never does. Instead:

1. If an EEPROM image is supplied and exists, it is loaded and final.
2. Otherwise the EEPROM starts blank and is **provisioned the first time the guest touches it**. By then the kernel is unpacked in guest RAM, so the machine reads the kernel image's PE export table (exports are by ordinal; no names), finds the data export that is the EEPROM key and takes the 16 bytes out of guest memory.
3. The generator builds the encrypted block with an arbitrary hard-disk key (the model's own choice, since the disk image is unlocked with whatever it is), fills the factory section with a serial and MAC, and the settings section with defaults, computes both checksums, and encrypts. The kernel accepts the image because it was authenticated with the kernel's own key.
4. The image is written to the supplied path so later runs load it.

If the EEPROM is touched before the kernel is in RAM, generation is skipped with a trace line and the image stays blank.

The blank case is itself an observation. With an all-zero EEPROM the kernel reads all 128 words and then sits in its idle loop: it has nothing to validate against. That was the model being wrong and the firmware being right; generating a valid image was the fix (see the ledger).

### The hard-disk password

The kernel derives the hard-disk's unlock password from the hard-disk key in the decrypted EEPROM block and the drive's model and serial strings:

```
password = HMAC-SHA1(hdd_key, model || serial)   trimmed of trailing spaces, zero-padded to 32 bytes
```

The disk model uses the same derivation as an oracle to decide whether the password the kernel presents is right; see [[IDE and Storage]]. The oracle takes the key out of the EEPROM image the guest sees, decrypted with the kernel's key. The password the kernel derived matched the one the model computed, and the disk unlocked.

## Instruments

- `--trace smbus` logs every cycle with slave, command and data.
- `--trace boot` logs the SMC's reset, tray, LED and challenge events and `EEPROM generated with the kernel's own key`.
- `--smc-scratch N` sets the initial scratch register; `--eeprom FILE` names the image to load or write.

## Open items

- The SMC's challenge-response function is not modelled.
- SMC interrupt reasons are never raised (no buttons, no tray events yet).
- Fan and temperature registers hold fixed values; no thermal model.
- The encoder's registers are stored but never decoded; the video mode the encoder chooses plays no part in scanout yet.
- The tray and AV-pack values are documented, not yet confirmed by trace.

Provenance for each fact above: see [[Clean-Room Receipts]].
