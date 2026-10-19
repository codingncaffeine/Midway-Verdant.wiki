# Flash and Boot ROM

Two pieces of read-only memory sit at the top of the CPU's address space: the **flash**, which holds the console's initialisation script, the second-stage loader, the compressed kernel and the rest of the firmware, and a **512-byte boot ROM** inside the MCPX that is overlaid on the last 512 bytes of the flash window at power-on and hides itself once the second-stage loader has run. The CPU's reset vector lies inside the boot ROM, so the overlay is the first thing the model has to get right. This page documents both as implemented, and how they are presented to the fast mode as memory slots.

Neither the boot ROM nor the flash contents are described here: the emulator treats both as opaque byte arrays that the person running it supplies from their own console. What this page documents is the hardware around them.

## The flash window

| Property | Value |
|---|---|
| Window | 16 MiB at 0xFF000000-0xFFFFFFFF |
| Image sizes accepted | 256 KiB, 512 KiB, 1 MiB (anything else is refused with a message) |
| Mirroring | The image is repeated to fill the whole window, so a 256 KiB image appears 64 times and a 1 MiB image 16 times |
| Reads | Byte, word and dword reads assemble little-endian from the window |
| Writes | Ignored and traced (`flash` category). Flash programming is not emulated; the kernel never writes its flash in normal operation |

The mirroring is the hardware behaviour of a flash chip smaller than the decoded range: the address lines above the chip's size are not connected, so the image repeats. It matters because the firmware places its code relative to the top of the 4 GiB space (the reset vector region) and its initialisation script near the bottom of the window; both resolve into the image whatever its size.

### Window and slot presentation

The window is held in a single page-aligned host buffer built once at load time. Under the fast mode the buffer is mapped read-only into the guest (see below), so instruction fetch and data reads from flash never leave the hypervisor. The bus also registers the window as an MMIO handler for the tools and for any access that reaches the bus, so the same bytes are visible there too, with the overlay applied (`Flash::read8` honours the overlay).

## The boot ROM overlay

The boot ROM is exactly 512 bytes (a different size is refused). It sits at **0xFFFFFE00-0xFFFFFFFF**, on top of the last 512 bytes of the flash window, and is visible from power-on.

- At reset the CPU starts in real mode at the usual x86 reset location, whose physical address is 0xFFFFFFF0. That is inside the overlay, so the first instruction fetched comes from the boot ROM rather than from the flash.
- The boot ROM runs a small interpreter over an initialisation script stored in the flash, then takes the second-stage loader out of the flash, decrypts it into RAM and transfers control to it (see [[Boot Process]]).
- Once the second-stage loader has run it **hides the boot ROM**. After that the top 512 bytes of the window read as flash again.

### The hide bit

The control is a bit in the LPC bridge's PCI configuration space (function 0:1.0, see [[PCI and Memory Map]]): **register 0x80, bit 1**. Any write to that register with bit 1 set hides the ROM. The write is recognised at any access width and byte offset that covers register 0x80, so byte, word and dword config writes all work.

- Hiding is one-way in the model: once the ROM is hidden a register write that clears the bit does not restore the overlay. A machine reset does: the SMC's reset request (the front-panel reset, or `--reset-at` in the runner) restarts the console with the CPU at its vector, every PCI function's BARs unmapped, the boot ROM shown again, and the interrupt controllers, timer, SMBus controller, GPU, APU, AC'97 controller and drives at power-on, with RAM kept.
- The boot ROM's own interpreter refuses to set that bit itself. The second-stage loader does.
- Hiding fires a notification to every interested party: the machine records a milestone with the timeline stamp (the `rom hidden` milestone the runner and the smoke test report), and the fast mode swaps its memory slot (below).
- Hiding a ROM that is already hidden, or that was never loaded, does nothing.

### The overlay page

The model keeps a second 4 KiB buffer: the last page of the flash window with the boot ROM laid over its top 512 bytes. It is rebuilt whenever an image or a ROM is loaded. This buffer exists because a memory slot in a hypervisor must be page-granular; the 512-byte overlay cannot be a slot of its own.

## Under KVM: memory slots

The fast mode (see [[CPU and Fast Mode]]) presents the top of the address space with two read-only slots instead of one:

| Slot | Guest range | Backed by |
|---|---|---|
| Flash | 0xFF000000, 16 MiB minus 4 KiB | The mirrored flash window, read-only |
| Top page | 0xFFFFF000, 4 KiB | While the ROM is visible: the overlay page. After the hide: the plain last page of the flash window |

When the hide notification fires, the backend deletes the top-page slot (by setting its size to zero), then adds it again pointing at the plain flash page. The slot change completes before the guest resumes, so the CPU sees the flash from the next instruction onward. A failure in the swap stops the CPU with an internal error rather than letting the guest run on stale memory.

Reset state for the vCPU is chosen to put the first fetch at the reset location: code segment selector 0xF000 with its base at 0xFFFF0000 and the instruction pointer at 0xFFF0, real mode, the cache-disable and not-write-through bits set in CR0 as at power-on (`0x60000010`), all other segments with base zero and limit 0xFFFF.

Writes to the read-only slots exit to the bus, where the flash handler ignores them.

## What the traces confirmed

- With a boot ROM and a flash image supplied, the first instruction fetched comes from the overlay and the boot ROM runs.
- The ROM hides about **5.5 ms** of guest time after reset, by a write to LPC register 0x80 with bit 1 set.
- Immediately after the hide the second-stage loader's signature appears in RAM (~5.7 ms) and the run continues to the kernel (~10.3 ms): the swap of the top-page slot works while the guest is executing from that very page region.
- The smoke test bands these milestones: ROM hidden within 1-50 ms, second-stage loader within 1-50 ms, kernel within 2-100 ms.

## Top of memory, byte by byte

| Range | While the ROM is visible | After the hide |
|---|---|---|
| 0xFF000000 up to 0xFFFFEFFF | Flash (mirrored) | Flash (mirrored) |
| 0xFFFFF000 up to 0xFFFFFDFF | Flash, last page, first 3584 bytes | Same |
| 0xFFFFFE00 up to 0xFFFFFFEF | Boot ROM bytes | Flash |
| 0xFFFFFFF0 up to 0xFFFFFFFF | Boot ROM bytes, including the reset vector | Flash |

The two ranges differ only in the last 512 bytes. This is why one 4 KiB slot is enough: the plain flash page and the overlay page agree everywhere except the top 512 bytes.

## Why a slot swap and not a bus handler

The first idea for the overlay is to leave the top page unmapped so that every access exits to the bus, where a handler can choose between ROM and flash. That works, and it is what the bus-level read path does for tools (`Flash::read8`). It would not do for the fast mode: the very first instructions after reset run from this page, and a hypervisor exit per instruction fetch, which is slow exactly where the first instructions run. The model instead:

1. maps the flash read-only for the whole window except the last page,
2. maps the last page read-only from a buffer that already contains the overlay,
3. swaps that one slot when the hide bit is written.

The cost is one page-sized slot update, once. The bus-level path stays as the reference behaviour that the tools and any future CPU core use, so both paths read the same bytes by construction.

## Instruments

- `--trace flash` logs flash events, including ignored writes (address, size, value) in the range.
- `--trace boot` logs `MCPX ROM hidden (LPC config 0x80 bit 1)` with the timeline stamp.
- The runner prints the `rom hidden` milestone in its end-of-run line, and `--until rom-hidden` stops the run there.
- The `cpu` trace category logs the reset state (selector and signature) at start.

## Tests

- `Flash.ImageIsMirroredAndTheRomOverlaysUntilHidden` checks the three things in the name: mirroring across the window, the overlay at the top 512 bytes, and the readback after the hide.
- The boot smoke test (`tests/boot/boot-smoke.sh`) runs the milestones with a real boot ROM and flash image when they are available and skips otherwise (CI has no dumps and never will).

## Differences between boot ROM revisions

The boot ROM is not the same silicon in every console. Revisions differ in how they verify the second-stage loader and in whether the hide control can be cleared again once set. Only the revision the project was developed against is exercised; the model's one-way hide is what that revision does. Other revisions are not covered until a dump of one is in hand and traces confirm the difference.

## Open items

- Machine reset (power-cycling the model with the ROM visible again) is not implemented; `reset()` on the CPU backend resets the CPU state, but the overlay is only visible at construction.
- Flash programming (commands that erase and write the chip) is not modelled.

Provenance for each fact above: see [[Clean-Room Receipts]].
