# APU and DSP56300

The audio processing unit (APU, PCI 0:5.0) is the MCPX's audio engine. It is built around three blocks: a fixed-function **voice processor** (VP) that mixes voices into buses, and two programmable **DSPs** of the Motorola/NXP DSP56300 family, a **global processor** (GP) that post-processes the mixed buses and an **encode processor** (EP) that encodes them for the output. Audio leaves through FIFOs into the AC'97 codec interface (ACI, PCI 0:6.0). The firmware uploads its own DSP programs; they have to run for the boot animation to advance, which is why this page is largely about the DSP.

The APU is a live device in the running machine: register window, scatter-gather spaces, FIFO rings, a 1500 Hz frame tick driving the GP and EP, and a voice setup engine that raises the front-end trap the kernel waits for. Underneath it sits the DSP itself (decoder, core, DMA engine, processor wrapper).

## Structure (from the public documentation)

| Block | Role |
|---|---|
| VP | 256 voices (64 of them 3D-capable) feeding 32 mix bins |
| MIXBUF | 32 bins of 32 samples each; the GP reads and writes it as DSP memory |
| GP | DSP56300-family core, 24-bit words, memories X, Y and P; reads the mix bins, writes 6-channel frames through FIFOs |
| EP | The same core architecture; encodes the GP's output and feeds the ACI FIFOs |
| Timing | 48 kHz, 24-bit, 32-sample frames, so **1500 frames per second**, a frame every 0.6 ms |

The DSP clock is documented as about 160 MHz, which gives roughly 106,666 core cycles per frame. This is not yet confirmed.

The boot animation uses GP FIFO 0 to the ACI ([[ACI AC97]]) with the EP idle.

## The live device

The APU is a live device on the bus: one 512 KiB window (BAR0, PCI 0:5.0, IRQ 5) with the global registers, the voice processor's method window, and the two processors' blocks. Register names follow the public register listing; behaviour is what the traces showed.

| Offset | Register or block | Behaviour |
|---|---|---|
| +0x1000 | Interrupt status | Write one to clear; bit 0 is a derived summary (below) |
| +0x1004 | Interrupt enable | The kernel writes 0, then a mask, later the mask with bit 0 added |
| +0x1100 | Front-end control (FECTL) | Method mode in bits 7:5, trap reason in bits 11:8 |
| +0x1300, +0x1304 | Front-end decoded method and parameter | Filled when the front end traps |
| +0x1500, +0x1504 | Front-end force bits | Bit 15 of the second is "setup engine idle voice": trap to the host |
| +0x2000 | Setup engine control | Written 0 .. 0xF |
| +0x202C | Voice structure base | Where the 0x80-byte voice structures live in RAM |
| +0x2040, +0x2044 | GP scratch / FIFO scatter-gather table addresses | |
| +0x20D4, +0x20D8 | Highest valid entry index of each table | The kernel's FIFO table has two pages, so index 1 |
| +0x2054, +0x2060, +0x206C | List heads: 2D, 3D, multipass | 0xFFFF is empty |
| +0x3024.. | Output FIFO 0-3 ring registers (base, end, current) | |
| +0x3064.. | Input FIFO 0-1 ring registers | |
| +0x20000 | Voice processor method window | Free-entry count at +0x10 answers 0x80; the kernel polls it before each method |
| +0x30000 | GP block | X at +0, MIXBUF at +0x5000 (X:$1400), Y at +0x6000, P at +0xA000, reset word at +0xFFFC |
| +0x50000 | EP block | Same layout; the EP is held in reset during the boot animation |

**Reset words.** Bits 0 and 1 both set mean run. The kernel writes 0, then 1, then 3: held in reset, block on with the DSP held, then released. Releasing bootstraps the program from scratch (see below). Clearing either bit holds it again.

**Scratch and FIFO spaces** are the concatenated 4 KiB pages named by the two scatter-gather tables (8-byte entries, physical address first). The table-size registers hold the highest valid entry index, not a count.

**FIFO rings.** Each output or input FIFO has base, end and current registers in RAM space. The kernel's FIFO 0 ring is 8 KiB (base 0, end 0x2000). A current pointer below base starts at base; one at or past end refuses the write (the hardware hangs).

**Frame tick.** A 1500 Hz event on the timeline silences the mix buffer, runs one GP frame, then one EP frame.

**Interrupt summary.** Status bit 0 is derived: it is set while another enabled status bit is pending and bit 0 itself is enabled, and the PCI line follows it. The kernel's interrupt handler answers "not mine" unless bit 0 is set. This behaviour was read from the reference emulator (tier 4) and confirmed by the kernel's handler.

Tests: `ApuRegisters.*` and `ApuGp.*`.

## The voice side and the front-end trap

The voice processor's methods are written through the window at +0x20000. The setup engine decodes them into the voice structures in RAM at the base in register 0x202C.

| Method | Offset | Effect |
|---|---|---|
| SET_CURRENT_VOICE | 0x2F8 | Selects the voice structure the following writes address |
| VOICE_LOCK | 0x2FC | Brackets a group of field writes |
| SET_VOICE_CFG_* / TAR_* | 0x300-0x37C | Configuration and target fields |
| SET_VOICE_BUF_BASE / LBO / CBO / EBO | 0x3A0 / 0x3A4 / 0x3D8 / 0x3DC | Buffer base, loop begin, current offset, end offset |
| SET_ANTECEDENT_VOICE | 0x120 | Handle in bits 15:0, list in 17:16: inherit, 2D top, 3D top, multipass top |
| VOICE_ON | 0x124 | Starts the voice; envelope start states in the top byte |
| VOICE_OFF, VOICE_RELEASE | 0x128, 0x12C | Retire the voice at the next frame |
| VOICE_PAUSE | 0x140 | Action bit 18 pauses or unpauses |

Voice structure fields (public listing): configuration at +0x00..+0x1C, buffer start +0x20, loop sample +0x24, state +0x54 (paused bit 18, new bit 20, active bit 21), current offset +0x58, end offset +0x5C, and +0x7C holding the pitch in bits 31:16 and the next voice handle in bits 15:0 (0xFFFF ends a list).

**Each frame** every active, unpaused voice advances `32 x 2^(pitch/4096)` samples. A voice with the LOOP format bit (bit 25) wraps from the end offset to the loop begin; otherwise it ends. VOICE_OFF and VOICE_RELEASE retire the voice at the next frame. A retired voice is unlinked from its list.

**The trap.** When the "setup engine idle voice" force bit is set, a retired voice traps the front end to the host: FECTL method mode (bits 7:5) becomes "trapped", the trap reason (bits 11:8) is requested, FEDECMETH reads 0x8000, FEDECPARAM holds the voice handle, and status bit 4 is raised. Further reports queue until the host writes FECTL with another mode; the kernel writes halted, then free-running, and the next queued trap is delivered on the frame after.

No samples are synthesised yet: the mix buffer is silent.

Tests: `ApuVoices.VoiceOnLinksAtTheTopOfItsListAndTheEngineRetiresItAtTheBufferEndWithATrap` and `ApuVoices.ALoopingVoiceWrapsAndRetiresOnlyWhenTurnedOffAndQueuedTrapsWaitForTheFrontEnd`.

## The DSP56300 core

`src/apu/dsp` holds a DSP56300-family core written from the public NXP DSP56300 Family Manual (chapters 3, 4, 5, 12 and 13). It models the processor as the APU's two processors use it:

- 24-bit words; two 56-bit accumulators A and B; four 24-bit inputs X0, X1, Y0, Y1;
- eight triples of address (R), offset (N) and modifier (M) registers; a 16-deep system stack; the status, operating-mode and loop registers;
- fractional arithmetic with **convergent rounding** and **transfer limiting** (the accumulators saturate when read out through a 24-bit path);
- the address generation unit's linear, modulo, multiple wrap-around and reverse-carry modes;
- hardware DO and DOR loops and REP; jumps, subroutine calls, PC-relative branches, bit tests and bit-test branches; peripheral and control-register moves;
- X, Y and P memories (the GP has 6144, 2048 and 4096 words) with the peripheral space X:$FFFF80-$FFFFFF belonging to the owner, which adds its own registers there.

Instructions outside the implemented set stop the core with their name, so a missing instruction shows as a message, not silent misbehaviour. Cycle counts follow the manual's basic rule of **one cycle per instruction word** until the timing appendix's table is applied.

Tests: `DspCore.ImmediateMovesAndStoresWithPostIncrement`, `.FractionalMultiplyAccumulateAndRounding`, `.LimiterSaturatesAccumulatorReads`, `.HardwareLoopRepeatsAndRestoresState`, `.BranchesAreRelativeToTheInstruction`, `.PeripheralMovesAndBitBranches`, `.ModuloAddressingWraps`, `.UnknownInstructionStopsWithAMessage`.

### Lessons the core taught

- **A loop address names an instruction's last word.** The address operand of DO and DOR is the address of the *last word* of the final instruction in the loop, not its first. A two-word final instruction therefore puts the loop address on its extension word.
- **PC-relative displacements are from the instruction's own address.** A branch to itself is displacement zero.
- **Test encodings by hand carefully.** An immediate short move puts its data in bits 15-8.

## The decoder, generated from the manual

The opcode table is not typed in: it is **generated from the manual's own encoding pages**.

1. The manual is converted to text with the layout preserved.
2. A script scans chapter 13 and keeps every line whose trailing tokens are 24 single characters, each `0`, `1` or a field letter. Each such line is a mnemonic, an operand form and a 24-bit pattern. The extraction yields 190 encodings, written to a generated header.
3. A few rows come out wrong from the text conversion, and each is corrected by hand after checking against its neighbours:
   - the long form of the conditional branch is printed with the short form's pattern; the long form follows BScc, BSR and BRA with a different fixed prefix;
   - the register-to-memory MOVE(C) prints a letter O where bit 7 is a fixed 0; the same slip occurs in BCHG and BTST with an effective address;
   - the short-immediate form of SUB is lost from the text: it follows ADD and CMP with the immediate-size field set to a particular value;
   - three single-register rows (DEC, INC, REP) print a stray field letter in their bit pattern;
   - two spurious rows picked up from running text are dropped.
4. The decoder matches a word against the table with the most fixed bits first. Anything that does not match is a **parallel-move instruction**: bits 23-8 are a data-bus move (ten formats), bits 7-0 a Data ALU operation, decoded from the manual's tables 12-13 to 12-20.

Test: `DspDecode.KnownWordsFromTheManual` decodes words the manual prints; `DspDecode.EveryWordOfTheKernelsGpProgramDecodes` decodes every word of the firmware's audio program from a capture.

## The DMA engine

The processors move audio through a DMA engine driven by lists of **command blocks** in the DSP's memory, copying between DSP memory and a buffer in the APU's scratch space or one of the processor's FIFOs, with sample format conversion on the way.

### Command blocks

Seven words per block, at a 14-bit address in DSP memory:

| Word | Content |
|---|---|
| 0 | Next block address, with an end-of-list flag in bit 14 |
| 1 | Control: interleave (bit 0), direction (bit 1, to the buffer), write back the scratch offset (bit 4), buffer id (bits 5-8), sample format (bits 10-12), interleave step (bits 14-23) |
| 2 | Count: a sample count, or for interleaved transfers channels - 1 in the low four bits and the per-channel block count above |
| 3 | Offset in DSP memory |
| 4 | Offset in the scratch buffer |
| 5 | Scratch buffer base |
| 6 | Scratch buffer size minus one |

The DMA's view of DSP memory is X at 0, Y at 0x1800, P at 0x2800.

### Buffers

| Id | Buffer |
|---|---|
| 0-3 | Output FIFOs 0-3 (to the buffer) |
| 0-1 | Input FIFOs 0-1 (from the buffer) |
| 0xE | Circular scratch buffer: wraps at base + size and writes the offset back when asked |
| 0xF | Plain scratch buffer |

### Sample formats

| Id | Format | Notes |
|---|---|---|
| 0 | 8-bit | Rounded to 8 bits with the sign bit flipped (unsigned bytes), saturated |
| 1 | 16-bit | Little-endian |
| 2 | 24-bit, MSB-justified in 32 bits | |
| 3 | 32-bit | Two DSP words per sample |
| 6 | 24-bit, LSB-justified in 32 bits | |

A format outside this list makes the hardware skip the transfer; the model does the same and records it.

### Registers and timing

The processor exposes four DMA registers: next block, start block, control and configuration. A control write of 1 starts the list, 2 stops, 3 freezes, 4 unfreezes, 5 aborts; the status carries running, stopped and frozen bits. The list's data moves at START, but the engine reports **running** (and holds its end-of-list condition) until the **transfer time** has passed on the core's clock: one cycle per byte moved, and at least 16 cycles even for an empty list. This is the first timing model, not a measured one.

Tests: `DspDma.ScratchToXMemoryIn24BitLsbFormatAndBack`, `DspDma.CircularScratchWrapsAndWritesTheOffsetBack`.

## The processor wrapper

`Processor` combines a core, a DMA engine and the peripheral registers the console adds in the DSP's I/O space:

| Address | Register |
|---|---|
| X:$FFFFC4 | Halt: bit 0 stops the core until the next frame |
| X:$FFFFC5 | Interrupt status: bit 1 start of frame, bit 7 DMA end of list; a write clears the written bits |
| X:$FFFFD4-$FFFFD7 | DMA registers (next block, start block, control, configuration) |

**Reset and release.** Held in reset the core is stopped. On release the processor does the boot ROM's work: it loads program memory from the first 0x800 words of scratch (each a 32-bit word with the DSP word in its low 24 bits) and starts at P:0.

**A frame.** `run_frame` raises start-of-frame, clears the halt and runs the core until it halts itself or the cycle budget is spent, returning the cycles used.

## What running the firmware's audio program showed

Run offline against captured RAM, and then live against the device above, the observable behaviour at the boundary is:

- Reset release bootstraps program memory from scratch and the core starts; every word decodes.
- **Frame 0 clears its memories and halts.** Every later frame runs three DMA lists: 31 scratch-to-X reads of 128 bytes, 14 X-to-scratch writes of 128 bytes, then one 128-byte block (interleaved, 2 channels of 32, 16-bit) to output FIFO 0. That last block is one 32-sample stereo frame at 48 kHz, the AC'97 rate (see [[ACI AC97]]).
- That is 46 transfers and 5,888 bytes per frame, using 16,000 to 18,000 cycles of the 106,666-cycle budget.
- Each DMA request is: STOP, FREEZE, write the next-block pointer, UNFREEZE, START, wait for the running bit, wait for end-of-list, clear it. An engine that finished instantly could never be seen running, so the engine stays busy for at least 16 cycles.
- **The register form of MOVEP writes the peripheral when W is set**, as the immediate form does (manual page 13-135). The decoder had the direction reversed, so the program never loaded its DMA pointers and only the first list ever ran. The model was wrong and the firmware right. Test: `DspCore.RegisterFormPeripheralMovesWriteWithWSetAndReadWithWClear`.

`DspDma.TheKernelsGpProgramRunsFramesAgainstTheCapturedMemory` now expects three output frames and 138 transfers over four frames. Only these behaviours are recorded: the program's instructions, its listing and where in the firmware it lives are not reproduced here or in the repository.

## The kernel's audio handshake

The boot animation's audio wait was first mistaken for a missing interrupt bit. Probes that raised single status bits were treated as spurious, because the kernel's handler ignores any interrupt without summary bit 0. The real wait is a voice handshake, observed at the hardware boundary:

1. The kernel configures a looping 32-sample voice (unity pitch, 16-bit mono, loop, no persist) at the top of the 2D list and turns it on.
2. Some time later it turns the voice off, and waits on a flag of its own until the hardware reports that voice idle through the front-end trap.
3. Its handler for a trapped method 0x8000 clears the flag, and the kernel resumes the front end.

With the setup engine the trap fires on the next frame after the voice-off. The kernel then restarts its audio engine and starts more voices (12 on and 11 retired in ten seconds), and the GPU stream grows from about 159 thousand methods over 14 frames to about 285 thousand over 25. The earlier reading, that the GP's own DMA clears the wait, is superseded.

What is next on that path: the animation's visible draws use the fixed-function transform mode, which the renderer does not implement, so the frame buffer still renders black; and the kernel then waits in a swap throttle (two frames outstanding), the next wall. See [[NV2A GPU]].


## Open items

- **Sample synthesis.** The voice engine moves offsets and traps, but the mix buffer is silent: no voice reads its buffer yet, and there are no filters, envelopes or 3D positioning.
- **DSP timing** from the manual's timing appendix, replacing the one-cycle-per-word rule.
- **The EP.** It runs the same core with a different program and is held in reset during the boot animation.
- **Sound output** from the AC'97 sink to a host device.
- Documented, not yet confirmed by trace: the 160 MHz clock, and the meaning of several GP block control words near the top of its block.

Provenance for each fact above: see [[Clean-Room Receipts]].
