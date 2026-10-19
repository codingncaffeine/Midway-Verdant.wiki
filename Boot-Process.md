# Boot Process

This page walks the console's firmware through the emulated machine in the order it runs, and says for each step how it was observed. It is deliberately written at the hardware boundary: what the firmware reads, writes and waits on, never how its code is built. The firmware itself (boot ROM, flash image, kernel) is supplied by the person running the emulator and is never described beyond what a bus trace shows. For the hardware each step touches, follow the links; for the instruments used, see [[Debugging and Tooling]].

## Overview with observed times

Guest time from the reset line, fast mode, with a boot ROM and a flash image:

| Step | Observed at | How it is detected |
|---|---|---|
| Reset vector fetched from the boot ROM | 0 | First instruction fetch from the overlay page |
| Boot ROM hides itself | about 5.5 ms | Write to the LPC bridge's configuration register 0x80, bit 1 |
| Second-stage loader decrypted into RAM | about 5.7 ms | Its signature appears at a known RAM address |
| SMC challenge answered | about 7.9 ms | Two-byte response written to the SMC |
| Kernel image in RAM | about 10.3 ms | The executable header's signature appears at the kernel's load address |
| Kernel idles at its EEPROM check (blank EEPROM) or goes on to unlock the disk (valid EEPROM) | after that | Bus traffic |

The firmware this project was developed against writes nothing to the POST port (0x80), the classic progress instrument. The milestones therefore come from RAM markers and device events, polled by the machine loop. See [[MCPX Legacy Devices]].

## 1. Power-on and the boot ROM

The CPU resets into real mode with its first fetch at the top of the 4 GiB space. A 512-byte boot ROM inside the MCPX is overlaid on the last 512 bytes of the flash window, so the reset vector reads the boot ROM, not the flash (see [[Flash and Boot ROM]]). The boot ROM:

1. Switches the CPU into protected mode.
2. Runs a small interpreter over an **initialisation script** stored near the start of the flash. The script is a list of simple operations: memory and port reads and writes, PCI configuration reads and writes, read-modify-write with masks, conditional branches. What it does is configure the chipset before RAM is usable.
3. Sets up the memory type ranges and caching.
4. Locates the second-stage loader in the flash, decrypts it into RAM, checks it, and jumps to it.

### What the script does to the hardware (observed)

- **PCI configuration writes**: LPC bridge BAR0 (the ACPI block at 0x8000), the AGP bridge's bus numbers, a host-bridge register in the 0x80 range, and the NV2A's BAR0 and BAR1. The NV2A's registers are placed at an early address (0x0F000000) with its frame-buffer window at 0xF0000000 while the script runs; the kernel later moves BAR0 to its final place. See [[PCI and Memory Map]].
- **GPU register initialisation**: writes to PFB, PRAMDAC and PMC to set the memory and clock configuration (the "strap" registers). The model accepts and stores them.
- **SMBus controller set-up**: its two I/O BARs at 0xC000 and 0xC200.
- **Video encoder writes** over SMBus and a **read of the SMC's version** (three characters). See [[SMBus SMC and EEPROM]].

The script finishes without a visible effect on the model; its completion is inferred from the boot ROM going on to hide itself. Nothing in it needs a working GPU or a working SMC beyond answering.

## 2. The second-stage loader

Once running from RAM the loader:

- **Hides the boot ROM**: a write to the LPC bridge's configuration register 0x80 with bit 1 set. The boot ROM's own interpreter refuses to set that bit; the loader does. After the hide the top 512 bytes of the window read as flash again, and the fast mode swaps one memory slot (see [[Flash and Boot ROM]]).
- **Answers the SMC's watchdog challenge**: reads four challenge bytes, writes two response bytes. If every challenge byte were zero the loader would shut the console down, so the model hands out a non-zero challenge. After the response the loader writes the SMC's first register with zero.
- **Enables the IDE and network functions** with a write to the LPC bridge's configuration register 0x8C.
- **Copies the kernel out of the flash, decrypts it, decompresses it** and checks the result is an executable image. The image appears in RAM as an executable file header at the kernel's load address.
- **Calls the kernel's entry point** with a command-line string and the keys it needs.

The runner reports the three events, each with its guest time, as the `rom hidden`, `smc challenge`, `bootloader` and `kernel` milestones.

## 3. The kernel's initialisation

The kernel brings up the machine as a PC operating system would, then the console-specific parts. Observed in the traces, in order:

### Legacy devices

- **Interrupt controllers**: ICW1 selects edge triggering and cascade, ICW4 8086 mode; both vector bases are set; the ELCR is written to mark two slave lines level-triggered.
- **Timer**: channel 0 is programmed in mode 2 with the one-millisecond reload that fixes the input clock at 1.125 MHz.
- **Clock**: register A and register B are written (a divider and rate, 24-hour BCD with all interrupts off), then the time is read. 
- **PM block**: general-purpose event enables, a byte at +0xCF toggled repeatedly (a GPIO; what it drives is unknown), and a few other registers. See [[MCPX Legacy Devices]].
- **Super I/O probe**: two ports only development kits populate are probed; the open bus answers.

### PCI and memory

- **PCI scan** of every function on bus 0: configuration space reads for each. The two functions that freeze hardware (0:0.1 and 0:0.2) are read too; the model answers all ones.
- **Memory-size probe**: writes and reads at addresses above 64 MiB. The open bus makes the readback fail, so the kernel concludes it is on a 64 MiB console. See [[PCI and Memory Map]].

### SMC and EEPROM

- **SMC traffic**: the AV pack register, the interrupt-reason register, and the scratch register (read, then written back with a boot flag set).
- **The EEPROM read**: the whole 256 bytes as 128 word reads. With a **blank** EEPROM the kernel finds nothing to validate and sits in its idle loop; this is what the first runs showed. With an image generated from the kernel's own key the check passes and the boot continues. See [[SMBus SMC and EEPROM]].

### Storage

- **IDE unlock**: the kernel reads the hard disk's identify block, derives a password from the hard-disk key (taken from the EEPROM) and the drive's model and serial strings, and issues SECURITY UNLOCK. The model's password oracle derives the same value; the disk unlocks. It then writes its configuration sector. See [[IDE and Storage]].
- **DVD drive initialisation**: SET FEATURES, IDENTIFY PACKET DEVICE, TEST UNIT READY, REQUEST SENSE. With no medium the unit answers "not ready, medium not present", which the kernel accepts.

### Audio

- **APU and AC'97 initialisation**: a series of register writes to the APU's global registers, the voice processor (lists set to the empty marker) and the control words of the two DSPs, and AC'97 channel resets. The kernel expects the reset bits to **self-clear** and the codec-ready status to read ready, and polls the voice processor's free-entry count before each method; the live devices satisfy these. See [[APU and DSP56300]] and [[ACI AC97]].
- The kernel hands the APU its RAM: the page tables for the scratch and FIFO spaces, and buffers for the voice processor. The GP's control word is written 0, then 1, then 3: the DSP is held in reset, then released.

### GPU

- **Identity and idle waits**: PMC's chip identity is read; the PFB command bit at 0x100410 is set and polled until it clears; PFIFO, PGRAPH and PMC interrupt status are read as zero, CACHE1 and the runout buffer as empty. The CRTC retrace bit is polled. Interrupt status registers are write-one-to-clear. See [[NV2A GPU]].
- **Channel set-up**: RAMHT and RAMFC are programmed, instance memory is filled with the DMA objects and graphics objects the stream will bind, the pusher's DMA object is bound and DMA_PUT is written.

## 4. The boot animation's command stream

With the DMA pusher enabled, the pushbuffer walker consumes the kernel's stream. In a captured run it walks about 159,000 methods across four classes: the 3D engine (0x97), memory-to-memory (0x39), image blit (0x9F) and 2D surfaces (0x62). The stream:

- binds its objects with SET_OBJECT,
- sets up vertex arrays and a vertex program and its constants,
- configures textures (a render target as a texture, cube maps, a depth texture), the register combiners, blending and depth state,
- clears and draws, and
- **releases a counting semaphore once per frame**. The release is the frame marker for captures and replays.

The first 230 ms are six 256x256 environment faces, rendered into targets laid out in memory, followed by one draw that downsamples a 1280x480 buffer into the 640x480 frame buffer that PCRTC START points at. The vertical-blank interrupt runs at 59.94 Hz throughout. See [[NV2A GPU]] for the renderer's reading of the stream.

## 5. The audio handshake

After those first frames the kernel waits on a flag of its own. The wait is a **voice handshake** with the audio hardware: the kernel configures a looping 32-sample voice, turns it on, later turns it off, and waits until the hardware reports that voice idle through a front-end trap, delivered as an interrupt whose handler clears the flag. Earlier probes that raised single interrupt bits did nothing because the kernel's handler ignores any interrupt without the summary bit. The live APU's voice setup engine raises the trap on the next frame after the voice-off, and the kernel resumes, restarts its audio engine and starts more voices; the GPU stream then grows from about 159 thousand methods over 14 frames to about 285 thousand over 25 and on to the end of the animation. See [[APU and DSP56300]].

The animation's visible draws use the fixed-function transform mode and a 2D image blit, both of which the live renderer now handles. The kernel then runs the animation to its end on its own timeline: the cube-face environment, the logo, and a closing logo that the animation renders, copies into a texture with the blit and shows for the closing seconds. Its sound is synthesised by the voice processor and the two DSP cores and played by the AC'97 controller; the kernel cues the closing jingle on that timeline, and when the animation ran behind its own sound clock under load it never cued it. Both are checked by an automated test (`av-smoke.sh`) that the animation renders as many frames as a run without the GPU and that the jingle's voice starts, also with the host loaded, which works because the fast mode's time is the work the virtual CPU did, not the host's clock. See [[CPU and Fast Mode]].

## 6. After the animation

Once the animation ends the kernel mounts its hard-disk partitions and starts a game disc or the dashboard. With a disc in the tray the kernel waits out the drive's two-second spin-up (media commands answer NOT READY, BECOMING READY meanwhile), reads the volume and launches the game's executable from the disc image. The game then talks to the same hardware through its own libraries: the USB controllers and the gamepad behind the front-panel hub, the network controller (brought up with the link down), the DirectSound-style voice methods on the APU, and the GPU's pushbuffer. A front-panel reset restarts the machine from the boot ROM (a warm reboot, RAM kept). See [[IDE and Storage]], [[USB and Network]] and [[Status]].

## Milestones and bands

The machine loop records milestones from device events and RAM markers; the runner reports them, and `--until rom-hidden|bootloader|kernel` stops the run at one.

| Milestone | Detected by | Smoke-test band (guest time) |
|---|---|---|
| `rom hidden` | LPC config register 0x80 bit 1 written | 1 to 50 ms |
| `bootloader` | Second-stage loader's signature in RAM | 1 to 50 ms |
| `smc challenge` | Second response byte written | 1 to 60 ms |
| `kernel` | Executable header with its inner signature in RAM | 2 to 100 ms |
| Timer interrupts | Interrupts injected for IRQ 0 over the run | 950 to 1050 per second |
| Final CPU state | Registers at the end of the run | Protected mode, instruction pointer in the kernel's address range |

The bands are wide on purpose: they prove the order and the rate, not a point value, and they fail when the chain breaks.

## What the traces taught

Several of the most informative moments in the boot were the model being wrong and the firmware being right:

- A blank EEPROM left the kernel idling; the fix was to generate a valid image with the kernel's own key.
- The hard disk stays locked until the kernel's own derived password is checked against what the model derives: the password oracle is the fix and the mismatch refusal is its control.
- Status registers that did not self-clear (the PFB bit, the AC'97 channel resets) left the kernel polling forever.
- The GPU wait states must read idle and empty at the right moments.
- A fixed all-ones answer to the audio status polls let the kernel proceed past the init, then it stopped at a wait only the voice engine's trap can satisfy.

Each is a row in [[Clean-Room Receipts]].
