# PCI and Memory Map

The console is a single-bus PC in all but name: a host bridge and DRAM controller, an MCPX southbridge presenting a group of PCI functions on bus 0, and the NV2A GPU behind an AGP bridge on bus 1. This page documents the PCI configuration mechanism as implemented, the functions with the BARs and interrupt lines the model gives them, the BAR relocations the firmware performs, and the physical address map the bus serves.

## Configuration mechanism #1

Ports 0xCF8 (CONFIG_ADDRESS) and 0xCFC-0xCFF (CONFIG_DATA), per PCI Local Bus 2.2.

- CONFIG_ADDRESS is a 32-bit latch readable and writable at any width and byte offset. Bit 31 enables; bits 23:16 select the bus, 15:11 the device, 10:8 the function, 7:2 the register dword. The low two bits of the address come from the CONFIG_DATA port offset.
- A data read with bit 31 clear returns all ones.
- A read from an address with no function returns all ones at the access width; a write is dropped. Both are traced.
- Reads of **0:0.1 and 0:0.2 are special**: on real hardware they freeze the machine. The model answers all ones (the same as an absent function) and traces that the firmware tried. The kernel's PCI scan reads every function of every device on bus 0 and does not hang.

### Standard header semantics

`PciDevice` gives every function 256 bytes of configuration space with the standard rules:

- Vendor and device ID, revision, class code, header type, subsystem IDs, the capabilities pointer and the interrupt pin are read-only.
- The status register's bits are write-one-to-clear.
- **BARs are size-masked**: a memory BAR of size S keeps only the bits above S-1 (and the low flag bits); an I/O BAR keeps 16 bits above its size and bit 0 set. Writing all ones and reading back therefore reports the size, which is how the firmware sizes them. An unimplemented BAR reads as zero and ignores writes.
- A change of a BAR's decoded base calls the owning device, which maps or unmaps its range on the bus. The LPC bridge's PM block, the SMBus controller's I/O range, the IDE bus-master block and the GPU's registers all follow their BARs wherever software places them.
- Registers from 0x40 up are stored and read back unless a device intercepts them (the LPC bridge watches writes to 0x80 and 0x8C).

Test: `Pci.ConfigMechanismOneReachesDevicesAndBarsSizeThemselves`.

## Functions

All vendor IDs are 0x10DE. The class code, revision and interrupt line are what the model reports; BAR sizes are what the model decodes.

| Address | Function | Device ID | Class | BARs | IRQ line | Model |
|---|---|---|---|---|---|---|
| 0:0.0 | Host bridge | 0x02A5 | 0x060000 | register 0x10 preset, not a sized BAR | - | Placeholder: configuration space only. |
| 0:0.3 | DRAM controller | 0x02A6 | 0x050000 | - | - | Placeholder. |
| 0:1.0 | LPC / ISA bridge | 0x01B2 | 0x060100 | BAR0 I/O 256 B (ACPI block) | - | Implemented: ROM hide, IDE/NIC enable, PM block. |
| 0:1.1 | SMBus controller | 0x01B4 | 0x0C0500 | BAR0 I/O 16 B, BAR1 I/O 16 B (controller), BAR2 I/O 32 B | 11 | Implemented. |
| 0:2.0 | USB host controller 0 | 0x01C2 | 0x0C0310 | BAR0 memory 4 KiB | 1 | Implemented: OpenHCI with a root hub (see [[USB and Network]]). |
| 0:3.0 | USB host controller 1 | 0x01C2 | 0x0C0310 | BAR0 memory 4 KiB | 9 | Implemented: OpenHCI, nothing attached. |
| 0:4.0 | Network controller | 0x01C3 | 0x020000 | BAR0 memory 1 KiB, BAR1 I/O 16 B | 4 | Implemented with no cable (see [[USB and Network]]). |
| 0:5.0 | Audio processing unit | 0x01B0 | 0x040100 | BAR0 memory 512 KiB | 5 | Implemented (see [[APU and DSP56300]]). |
| 0:6.0 | AC'97 audio controller | 0x01B1 | 0x040100 | BAR0 I/O 256 B, BAR1 I/O 128 B, BAR2 memory 4 KiB | 6 | Implemented (see [[ACI AC97]]). |
| 0:8.0 | PCI-to-PCI bridge | 0x01B8 | 0x060400 | - | - | Placeholder, header type 1, secondary bus 2. |
| 0:9.0 | IDE controller | 0x01BC | 0x01018A | BAR4 I/O 16 B (bus master) | 14 | Implemented (see [[IDE and Storage]]). |
| 0:1E.0 | AGP bridge | 0x01B7 | 0x060400 | - | - | Placeholder, header type 1, secondary and subordinate bus 1. |
| 1:0.0 | NV2A GPU | 0x02A0 | 0x030000 | BAR0 memory 16 MiB, BAR1 memory 128 MiB (prefetchable), BAR2 memory 512 KiB (prefetchable) | 3 | Implemented: registers, pushbuffer walker, Kelvin state machine and Vulkan renderer (see [[NV2A GPU]]). |

Functions that have an interrupt line also report interrupt pin A. "Placeholder" means the function answers configuration cycles with the right identity and its BARs size and relocate correctly, and nothing more: the kernel's scan finds it, and its memory or I/O range is not yet decoded to a device.

The device IDs, classes and interrupt lines are taken from the public per-function configuration dumps on the community wiki. The firmware confirms them by finding and configuring the functions it needs (the LPC bridge, the SMBus controller, the IDE controller, the GPU).

## BAR relocations the firmware performs

The BARs start at zero. The firmware places them in stages:

| When | Function | Placement | Status |
|---|---|---|---|
| Boot ROM initialisation script | LPC bridge | BAR0 I/O at 0x8000 (the ACPI block) | Observed. |
| Boot ROM initialisation script | SMBus controller | BAR1 at 0xC000 and BAR2 at 0xC200 | Observed. |
| Boot ROM initialisation script | NV2A | BAR0 at 0x0F000000, then BAR1 at 0xF0000000 | Observed: the GPU's registers sit here during early initialisation. |
| Kernel | NV2A | BAR0 moved to 0xFD000000 | Observed: the register file is used there afterwards. |
| Firmware | APU | BAR0 at 0xFE800000 | Observed. |
| Firmware | Remaining functions | OHCI at 0xFED00000 and 0xFED08000, NIC at 0xFEF00000 and 0xE000, AC'97 at 0xD000, 0xD200 and 0xFEC00000, IDE bus master at 0xFF60 | Documented placements; only those backed by a device have been used. |

Because the bus follows each BAR, nothing in the model depends on the address a function lands at. The GPU's frame-buffer window (BAR1) is the exception: the bus serves the RAM alias only at 0xF0000000 and traces a warning if software puts the window elsewhere.

The firmware also writes the LPC bridge's configuration registers 0x80 (the boot ROM hide bit; see [[Flash and Boot ROM]]) and 0x8C (enables for the IDE and network functions), a host-bridge register in the 0x80 range, and the AGP bridge's bus-number registers. Writes to registers that nothing decodes are stored and read back.

## Physical address map

```
0x00000000-0x03FFFFFF  RAM, 64 MiB (retail)
0xF0000000-0xF3FFFFFF  GPU-side alias of the same RAM
0xFD000000-0xFDFFFFFF  NV2A registers (BAR0, once the kernel has placed it)
0xFE800000-0xFE87FFFF  APU registers (BAR0)
0xFEC00000-0xFEC00FFF  AC'97 memory-mapped registers
0xFED00000, 0xFED08000 USB host controllers
0xFEF00000-0xFEF003FF  network controller
0xFF000000-0xFFFFFFFF  flash window (16 MiB), boot ROM overlay on the top 512 bytes until hidden
```

| Region | Notes |
|---|---|
| RAM | A host buffer, page-aligned and zero-filled, backed by large pages when the host allows. 64 MiB by default; the size is a configuration value. A KVM slot maps it directly, so guest RAM accesses never reach the bus handler path. |
| GPU-side RAM alias | The same bytes as RAM, reachable at 0xF0000000 up to the installed RAM size. The kernel reaches the pushbuffer, textures and render targets through it as well as through the low mapping; both slots share one host buffer, so a write on one side is visible on the other. |
| NV2A registers | 16 MiB block, handled by the GPU device: see [[NV2A GPU]] for the sub-blocks. |
| APU registers | 512 KiB block: global registers, voice processor space, global processor and encode processor blocks. |
| Flash window | 16 MiB at 0xFF000000. See [[Flash and Boot ROM]]. |
| Everything else | Unmapped. |

### I/O port map

| Ports | Owner |
|---|---|
| 0x00-0x0F, 0xC0-0xDF | DMA controller registers (stored) |
| 0x1F0-0x1F7, 0x3F6 | IDE primary channel task file and control |
| 0x20-0x21, 0xA0-0xA1, 0x4D0-0x4D1 | PIC pair and ELCR |
| 0x40-0x43, 0x61 | PIT, port 0x61 |
| 0x70-0x73 | RTC |
| 0x80-0x8F, 0x92, 0xF0-0xF1 | POST port and ISA odds and ends |
| 0xCF8-0xCFF | PCI configuration mechanism #1 |
| 0x8000-0x80FF | ACPI power-management block (LPC BAR0) |
| 0xC000-0xC00F, 0xC200-0xC21F | SMBus controller (BAR1, BAR2) |
| 0xD000, 0xD200 | AC'97 mixer and bus master (BAR0, BAR1) |
| 0xE000 | Network controller I/O |
| 0xFF60-0xFF6F | IDE bus master registers (BAR4) |

See [[MCPX Legacy Devices]] for the legacy ports.

## Open-bus behaviour

- A memory read with no RAM and no mapped device returns all ones at the access width (0xFF, 0xFFFF or 0xFFFFFFFF). A write is dropped. Both are counted per page and traced once, in the `mmio` category.
- Port reads and writes with no owner behave the same way in the `pio` category.
- The kernel sizes RAM by writing and reading back at addresses above the 64 MiB boundary; with the open-bus rule the readback fails and it concludes it is running on a 64 MiB console.
- 64-bit MMIO accesses are split into two 32-bit accesses unless the device handles them whole; RAM accesses of eight bytes go straight to the host buffer.

## Tests

- `Bus.RamIsReachableDirectlyAndThroughTheGpuAlias`: a write on one side of the alias is read on the other.
- `Bus.MmioDispatchesByPageAndUnknownAccessesAreCounted`: mapped pages dispatch, unknown pages read as all ones and are counted.
- `Bus.PortDispatchAndSizes`: port dispatch at byte, word and dword widths.
- `BusDirty.DeviceWritesMarkPagesOnlyWhenTracking`: device writes to RAM mark pages for the capture tool only while tracking is on.
- `Pci.ConfigMechanismOneReachesDevicesAndBarsSizeThemselves`.

## Open items

- BAR2 of the GPU is defined and sized, but its role is not confirmed: the registers the firmware touches (including the instance memory) all live inside BAR0.
- The host bridge and DRAM controller registers the initialisation script pokes are accepted, stored and read back; their individual meanings are not modelled.
- The placements of the remaining functions are documented, not yet confirmed by trace.

Provenance for each fact above: see [[Clean-Room Receipts]].
